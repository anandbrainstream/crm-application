# Frontend Components and JavaScript Documentation

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [JavaScript Modules](#javascript-modules)
- [Backbone Views](#backbone-views)
- [Data Grids](#data-grids)
- [Forms and Validation](#forms-and-validation)
- [Widgets](#widgets)
- [Layout Manager](#layout-manager)
- [Event System](#event-system)
- [Asset Management](#asset-management)
- [Localization](#localization)
- [Development Guidelines](#development-guidelines)

## Overview

OroCRM's frontend is built using a modular JavaScript architecture based on Backbone.js, RequireJS, and custom Oro components. The frontend follows AMD (Asynchronous Module Definition) patterns for clean separation of concerns and maintainable code.

### Key Technologies
- **Backbone.js**: MV* framework for client-side applications
- **RequireJS**: AMD module loader
- **jQuery**: DOM manipulation and AJAX
- **Underscore.js**: Utility library
- **Bootstrap**: UI framework
- **TinyMCE**: Rich text editor
- **Select2**: Enhanced select boxes
- **Moment.js**: Date/time manipulation

## Architecture

### Module Structure

```
public/bundles/oro*/js/
├── app/                     # Application modules
│   ├── components/          # Reusable components
│   ├── models/              # Backbone models
│   ├── views/               # Backbone views
│   └── modules/             # Feature modules
├── tools/                   # Development tools
├── lib/                     # Third-party libraries
└── init/                    # Initialization scripts
```

### AMD Module Pattern

```javascript
define([
    'underscore',
    'backbone',
    'oroui/js/app/views/base/view'
], function(_, Backbone, BaseView) {
    'use strict';

    /**
     * Contact view component
     * 
     * Handles display and interaction for contact entities
     */
    const ContactView = BaseView.extend({
        // View implementation
    });

    return ContactView;
});
```

## JavaScript Modules

### BaseView

**Location**: `vendor/oro/platform/src/Oro/Bundle/UIBundle/Resources/public/js/app/views/base/view.js`

```javascript
define([
    'underscore',
    'backbone',
    'oroui/js/mediator',
    'oroui/js/tools/text-util'
], function(_, Backbone, mediator, textUtil) {
    'use strict';

    /**
     * Base view class for all OroCRM views
     * 
     * Provides common functionality like event handling, disposal,
     * and integration with the application mediator.
     */
    const BaseView = Backbone.View.extend({
        /**
         * Flag to track if view is disposed
         */
        disposed: false,

        /**
         * Auto render flag
         */
        autoRender: false,

        /**
         * Initialize view
         */
        initialize: function(options) {
            this.options = _.extend({}, this.options, options);
            
            if (this.autoRender) {
                this.render();
            }
            
            BaseView.__super__.initialize.call(this, options);
        },

        /**
         * Render view
         * 
         * @return {BaseView} Returns this for chaining
         */
        render: function() {
            if (this.disposed) {
                return this;
            }
            
            this.beforeRender();
            this.doRender();
            this.afterRender();
            
            return this;
        },

        /**
         * Before render hook
         */
        beforeRender: function() {
            // Override in subclasses
        },

        /**
         * Main render logic
         */
        doRender: function() {
            // Override in subclasses
        },

        /**
         * After render hook
         */
        afterRender: function() {
            // Override in subclasses
        },

        /**
         * Dispose view and clean up
         */
        dispose: function() {
            if (this.disposed) {
                return;
            }

            this.undelegateEvents();
            this.stopListening();
            this.$el.removeData().unbind();
            this.remove();
            
            this.disposed = true;
        }
    });

    return BaseView;
});
```

### ContactModel

```javascript
define([
    'backbone',
    'routing'
], function(Backbone, routing) {
    'use strict';

    /**
     * Contact model representing a CRM contact
     * 
     * Handles client-side contact data and API communication
     */
    const ContactModel = Backbone.Model.extend({
        /**
         * Default attributes
         */
        defaults: {
            firstName: '',
            lastName: '',
            email: '',
            phone: '',
            jobTitle: '',
            createdAt: null,
            updatedAt: null
        },

        /**
         * API endpoint URL
         */
        urlRoot: function() {
            return routing.generate('oro_api_get_contacts');
        },

        /**
         * Validation rules
         */
        validate: function(attrs) {
            const errors = {};

            if (!attrs.firstName && !attrs.lastName) {
                errors.name = 'Either first name or last name is required';
            }

            if (attrs.email && !this.isValidEmail(attrs.email)) {
                errors.email = 'Please enter a valid email address';
            }

            return _.isEmpty(errors) ? undefined : errors;
        },

        /**
         * Get full name
         * 
         * @return {string} Full name
         */
        getFullName: function() {
            return _.compact([
                this.get('firstName'),
                this.get('lastName')
            ]).join(' ');
        },

        /**
         * Check if contact has email
         * 
         * @return {boolean} True if has email
         */
        hasEmail: function() {
            return !_.isEmpty(this.get('email'));
        },

        /**
         * Validate email format
         * 
         * @param {string} email Email to validate
         * @return {boolean} True if valid
         */
        isValidEmail: function(email) {
            const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            return pattern.test(email);
        },

        /**
         * Parse API response
         */
        parse: function(response) {
            return response.data ? response.data.attributes : response;
        }
    });

    return ContactModel;
});
```

### ContactCollection

```javascript
define([
    'backbone',
    'orocontact/js/app/models/contact-model',
    'routing'
], function(Backbone, ContactModel, routing) {
    'use strict';

    /**
     * Collection of contacts
     * 
     * Handles fetching and managing multiple contact records
     */
    const ContactCollection = Backbone.Collection.extend({
        /**
         * Model class
         */
        model: ContactModel,

        /**
         * API endpoint URL
         */
        url: function() {
            return routing.generate('oro_api_get_contacts');
        },

        /**
         * Parse API response
         */
        parse: function(response) {
            this.state = response.meta || {};
            return response.data || response;
        },

        /**
         * Search contacts by query
         * 
         * @param {string} query Search query
         * @param {Object} options Fetch options
         */
        search: function(query, options) {
            options = options || {};
            options.data = _.extend(options.data || {}, {
                'filter[search]': query
            });
            
            return this.fetch(options);
        },

        /**
         * Filter contacts by email domain
         * 
         * @param {string} domain Email domain
         * @param {Object} options Fetch options
         */
        filterByDomain: function(domain, options) {
            options = options || {};
            options.data = _.extend(options.data || {}, {
                'filter[email]': '*@' + domain
            });
            
            return this.fetch(options);
        }
    });

    return ContactCollection;
});
```

## Backbone Views

### ContactView

```javascript
define([
    'underscore',
    'oroui/js/app/views/base/view',
    'orocontact/js/app/models/contact-model',
    'text!orocontact/templates/contact/contact-item.html'
], function(_, BaseView, ContactModel, contactTemplate) {
    'use strict';

    /**
     * Contact item view
     * 
     * Displays a single contact with interaction capabilities
     */
    const ContactView = BaseView.extend({
        /**
         * View template
         */
        template: _.template(contactTemplate),

        /**
         * Tag name for view element
         */
        tagName: 'div',

        /**
         * CSS classes
         */
        className: 'contact-item',

        /**
         * Event handlers
         */
        events: {
            'click .contact-edit': 'onEditClick',
            'click .contact-delete': 'onDeleteClick',
            'click .contact-email': 'onEmailClick'
        },

        /**
         * Listen to model events
         */
        listen: {
            'change model': 'render',
            'destroy model': 'dispose'
        },

        /**
         * Initialize view
         */
        initialize: function(options) {
            this.options = _.extend({}, this.options, options);
            ContactView.__super__.initialize.call(this, options);
        },

        /**
         * Render view
         */
        doRender: function() {
            const data = this.getTemplateData();
            this.$el.html(this.template(data));
            return this;
        },

        /**
         * Get template data
         * 
         * @return {Object} Template data
         */
        getTemplateData: function() {
            const contact = this.model.toJSON();
            
            return {
                contact: contact,
                fullName: this.model.getFullName(),
                hasEmail: this.model.hasEmail(),
                editUrl: this.options.editUrl,
                canEdit: this.options.canEdit || false,
                canDelete: this.options.canDelete || false
            };
        },

        /**
         * Handle edit button click
         */
        onEditClick: function(e) {
            e.preventDefault();
            
            this.trigger('contact:edit', this.model);
        },

        /**
         * Handle delete button click
         */
        onDeleteClick: function(e) {
            e.preventDefault();
            
            if (confirm('Are you sure you want to delete this contact?')) {
                this.trigger('contact:delete', this.model);
            }
        },

        /**
         * Handle email link click
         */
        onEmailClick: function(e) {
            e.preventDefault();
            
            const email = this.model.get('email');
            if (email) {
                window.location.href = 'mailto:' + email;
            }
        }
    });

    return ContactView;
});
```

### ContactListView

```javascript
define([
    'underscore',
    'oroui/js/app/views/base/collection-view',
    'orocontact/js/app/views/contact-view',
    'orocontact/js/app/collections/contact-collection'
], function(_, BaseCollectionView, ContactView, ContactCollection) {
    'use strict';

    /**
     * Contact list view
     * 
     * Displays a collection of contacts with search and filtering
     */
    const ContactListView = BaseCollectionView.extend({
        /**
         * Item view class
         */
        itemView: ContactView,

        /**
         * CSS classes
         */
        className: 'contact-list',

        /**
         * Event handlers
         */
        events: {
            'keyup .search-input': 'onSearchInputChange',
            'click .filter-domain': 'onDomainFilterClick'
        },

        /**
         * Listen to collection events
         */
        listen: {
            'reset collection': 'render',
            'add collection': 'addItem',
            'remove collection': 'removeItem'
        },

        /**
         * Initialize view
         */
        initialize: function(options) {
            this.options = _.extend({}, this.options, options);
            
            if (!this.collection) {
                this.collection = new ContactCollection();
            }
            
            ContactListView.__super__.initialize.call(this, options);
            
            this.listenTo(this.collection, 'contact:edit', this.onContactEdit);
            this.listenTo(this.collection, 'contact:delete', this.onContactDelete);
        },

        /**
         * Handle search input changes
         */
        onSearchInputChange: _.debounce(function(e) {
            const query = $(e.target).val();
            
            if (query.length >= 2) {
                this.collection.search(query);
            } else if (query.length === 0) {
                this.collection.fetch();
            }
        }, 300),

        /**
         * Handle domain filter click
         */
        onDomainFilterClick: function(e) {
            e.preventDefault();
            
            const domain = $(e.target).data('domain');
            this.collection.filterByDomain(domain);
        },

        /**
         * Handle contact edit
         */
        onContactEdit: function(model) {
            this.trigger('contact:edit', model);
        },

        /**
         * Handle contact delete
         */
        onContactDelete: function(model) {
            model.destroy({
                success: _.bind(function() {
                    this.showFlashMessage('Contact deleted successfully', 'success');
                }, this),
                error: _.bind(function() {
                    this.showFlashMessage('Error deleting contact', 'error');
                }, this)
            });
        },

        /**
         * Show flash message
         */
        showFlashMessage: function(message, type) {
            // Implementation depends on flash message system
            console.log(type + ': ' + message);
        }
    });

    return ContactListView;
});
```

## Data Grids

### ContactGrid Configuration

```yaml
# Resources/config/oro/datagrids.yml
datagrids:
    contacts-grid:
        extended_entity_name: Oro\Bundle\ContactBundle\Entity\Contact
        source:
            type: orm
            query:
                select:
                    - c.id
                    - c.firstName
                    - c.lastName
                    - c.email
                    - c.phone
                    - c.createdAt
                from:
                    - { table: OroContactBundle:Contact, alias: c }
        columns:
            firstName:
                label: oro.contact.first_name.label
                frontend_type: string
            lastName:
                label: oro.contact.last_name.label
                frontend_type: string
            email:
                label: oro.contact.email.label
                frontend_type: email
            phone:
                label: oro.contact.phone.label
                frontend_type: string
            createdAt:
                label: oro.ui.created_at
                frontend_type: datetime
        filters:
            columns:
                firstName:
                    type: string
                    data_name: c.firstName
                lastName:
                    type: string
                    data_name: c.lastName
                email:
                    type: string
                    data_name: c.email
                createdAt:
                    type: datetime
                    data_name: c.createdAt
        sorters:
            columns:
                firstName:
                    data_name: c.firstName
                lastName:
                    data_name: c.lastName
                email:
                    data_name: c.email
                createdAt:
                    data_name: c.createdAt
            default:
                lastName: ASC
        properties:
            id: ~
            view_link:
                type: url
                route: oro_contact_view
                params: [ id ]
            update_link:
                type: url
                route: oro_contact_update
                params: [ id ]
            delete_link:
                type: url
                route: oro_api_delete_contact
                params: [ id ]
        actions:
            view:
                type: navigate
                label: oro.grid.action.view
                link: view_link
                icon: eye
                acl_resource: oro_contact_view
            update:
                type: navigate
                label: oro.grid.action.update
                link: update_link
                icon: edit
                acl_resource: oro_contact_update
            delete:
                type: delete
                label: oro.grid.action.delete
                link: delete_link
                icon: trash
                acl_resource: oro_contact_delete
```

### Grid JavaScript Integration

```javascript
define([
    'underscore',
    'oroui/js/app/views/base/view',
    'orodatagrid/js/datagrid-builder',
    'orodatagrid/js/pageable-collection'
], function(_, BaseView, datagridBuilder, PageableCollection) {
    'use strict';

    /**
     * Contact grid view
     * 
     * Integrates with Oro DataGrid component for contact management
     */
    const ContactGridView = BaseView.extend({
        /**
         * Grid builder options
         */
        gridOptions: {
            gridName: 'contacts-grid',
            multiSelectRowEnabled: true,
            toolbarOptions: {
                hide: false,
                addResetAction: true,
                addRefreshAction: true
            }
        },

        /**
         * Initialize view
         */
        initialize: function(options) {
            this.options = _.extend({}, this.options, options);
            ContactGridView.__super__.initialize.call(this, options);
            
            this.buildGrid();
        },

        /**
         * Build data grid
         */
        buildGrid: function() {
            const gridOptions = _.extend({}, this.gridOptions, {
                el: this.$('.grid-container')
            });

            datagridBuilder(gridOptions)
                .then(_.bind(function(grid) {
                    this.grid = grid;
                    this.listenTo(this.grid, 'row:clicked', this.onRowClick);
                    this.listenTo(this.grid, 'action:executed', this.onActionExecuted);
                }, this));
        },

        /**
         * Handle row click
         */
        onRowClick: function(data) {
            if (data.model && data.model.get('id')) {
                this.trigger('contact:selected', data.model);
            }
        },

        /**
         * Handle action execution
         */
        onActionExecuted: function(actionName, options) {
            switch (actionName) {
                case 'delete':
                    this.onContactDeleted(options);
                    break;
                case 'update':
                    this.onContactUpdated(options);
                    break;
            }
        },

        /**
         * Handle contact deletion
         */
        onContactDeleted: function(options) {
            this.grid.collection.fetch();
            this.showFlashMessage('Contact deleted successfully', 'success');
        },

        /**
         * Handle contact update
         */
        onContactUpdated: function(options) {
            this.grid.collection.fetch();
        }
    });

    return ContactGridView;
});
```

## Forms and Validation

### ContactFormView

```javascript
define([
    'underscore',
    'jquery',
    'oroui/js/app/views/base/view',
    'oroform/js/validator',
    'orocontact/js/app/models/contact-model'
], function(_, $, BaseView, FormValidator, ContactModel) {
    'use strict';

    /**
     * Contact form view
     * 
     * Handles contact form rendering, validation, and submission
     */
    const ContactFormView = BaseView.extend({
        /**
         * Form events
         */
        events: {
            'submit form': 'onFormSubmit',
            'change input': 'onFieldChange',
            'blur input': 'onFieldBlur'
        },

        /**
         * Form validator instance
         */
        validator: null,

        /**
         * Initialize view
         */
        initialize: function(options) {
            this.options = _.extend({}, this.options, options);
            
            if (!this.model) {
                this.model = new ContactModel();
            }
            
            ContactFormView.__super__.initialize.call(this, options);
            
            this.initValidator();
        },

        /**
         * Initialize form validator
         */
        initValidator: function() {
            this.validator = new FormValidator({
                el: this.$('form'),
                rules: {
                    firstName: {
                        required: false,
                        maxlength: 255
                    },
                    lastName: {
                        required: false,
                        maxlength: 255
                    },
                    email: {
                        required: false,
                        email: true,
                        maxlength: 255
                    },
                    phone: {
                        required: false,
                        phone: true
                    }
                },
                messages: {
                    firstName: {
                        maxlength: 'First name cannot exceed 255 characters'
                    },
                    lastName: {
                        maxlength: 'Last name cannot exceed 255 characters'
                    },
                    email: {
                        email: 'Please enter a valid email address',
                        maxlength: 'Email cannot exceed 255 characters'
                    },
                    phone: {
                        phone: 'Please enter a valid phone number'
                    }
                }
            });
        },

        /**
         * Handle form submission
         */
        onFormSubmit: function(e) {
            e.preventDefault();
            
            if (!this.validator.form()) {
                return false;
            }
            
            const formData = this.getFormData();
            
            this.model.save(formData, {
                success: _.bind(this.onSaveSuccess, this),
                error: _.bind(this.onSaveError, this)
            });
        },

        /**
         * Get form data
         */
        getFormData: function() {
            const formData = {};
            
            this.$('form').serializeArray().forEach(function(field) {
                formData[field.name] = field.value;
            });
            
            return formData;
        },

        /**
         * Handle successful save
         */
        onSaveSuccess: function(model, response) {
            this.showFlashMessage('Contact saved successfully', 'success');
            this.trigger('contact:saved', model);
        },

        /**
         * Handle save error
         */
        onSaveError: function(model, response) {
            const errors = response.responseJSON && response.responseJSON.errors;
            
            if (errors) {
                this.displayValidationErrors(errors);
            } else {
                this.showFlashMessage('Error saving contact', 'error');
            }
        },

        /**
         * Display validation errors
         */
        displayValidationErrors: function(errors) {
            _.each(errors, function(error, field) {
                const $field = this.$('[name="' + field + '"]');
                const $group = $field.closest('.form-group');
                
                $group.addClass('has-error');
                $group.find('.help-block').remove();
                $group.append('<div class="help-block">' + error + '</div>');
            }, this);
        },

        /**
         * Handle field change
         */
        onFieldChange: function(e) {
            const $field = $(e.target);
            const fieldName = $field.attr('name');
            const value = $field.val();
            
            this.model.set(fieldName, value);
            this.clearFieldError($field);
        },

        /**
         * Handle field blur
         */
        onFieldBlur: function(e) {
            const $field = $(e.target);
            this.validator.element($field);
        },

        /**
         * Clear field error
         */
        clearFieldError: function($field) {
            const $group = $field.closest('.form-group');
            $group.removeClass('has-error');
            $group.find('.help-block').remove();
        }
    });

    return ContactFormView;
});
```

## Widgets

### ContactWidget

```javascript
define([
    'underscore',
    'oroui/js/widget-manager',
    'oroui/js/messenger',
    'orocontact/js/app/views/contact-view'
], function(_, widgetManager, messenger, ContactView) {
    'use strict';

    /**
     * Contact widget
     * 
     * Provides a reusable contact display widget
     */
    const ContactWidget = {
        /**
         * Widget configuration
         */
        defaults: {
            type: 'block',
            title: 'Contact Information',
            alias: 'contact-widget',
            template: 'OroContactBundle:Widget:contact.html.twig'
        },

        /**
         * Initialize widget
         */
        initialize: function(options) {
            const config = _.extend({}, this.defaults, options);
            
            return widgetManager.getWidgetInstance(config.alias, function() {
                return this.createWidget(config);
            }.bind(this));
        },

        /**
         * Create widget instance
         */
        createWidget: function(config) {
            const widget = {
                render: function() {
                    const view = new ContactView({
                        model: config.model,
                        el: config.el || '.contact-widget-container'
                    });
                    
                    view.render();
                    return view;
                },
                
                dispose: function() {
                    if (this.view) {
                        this.view.dispose();
                    }
                }
            };
            
            return widget;
        },

        /**
         * Show contact in widget
         */
        showContact: function(contact, options) {
            options = _.extend({}, options, {
                model: contact
            });
            
            return this.initialize(options);
        },

        /**
         * Show contact by ID
         */
        showContactById: function(contactId, options) {
            // Fetch contact and show in widget
            const contact = new ContactModel({ id: contactId });
            
            contact.fetch({
                success: function() {
                    this.showContact(contact, options);
                }.bind(this),
                error: function() {
                    messenger.notificationFlashMessage('error', 'Unable to load contact');
                }
            });
        }
    };

    return ContactWidget;
});
```

## Event System

### Mediator Pattern

```javascript
define([
    'oroui/js/mediator'
], function(mediator) {
    'use strict';

    /**
     * Contact events
     * 
     * Defines contact-related events for decoupled communication
     */
    const ContactEvents = {
        // Event names
        CONTACT_CREATED: 'contact:created',
        CONTACT_UPDATED: 'contact:updated',
        CONTACT_DELETED: 'contact:deleted',
        CONTACT_SELECTED: 'contact:selected',

        /**
         * Trigger contact created event
         */
        triggerContactCreated: function(contact) {
            mediator.trigger(this.CONTACT_CREATED, contact);
        },

        /**
         * Trigger contact updated event
         */
        triggerContactUpdated: function(contact) {
            mediator.trigger(this.CONTACT_UPDATED, contact);
        },

        /**
         * Trigger contact deleted event
         */
        triggerContactDeleted: function(contact) {
            mediator.trigger(this.CONTACT_DELETED, contact);
        },

        /**
         * Listen to contact events
         */
        onContactCreated: function(callback, context) {
            mediator.on(this.CONTACT_CREATED, callback, context);
        },

        onContactUpdated: function(callback, context) {
            mediator.on(this.CONTACT_UPDATED, callback, context);
        },

        onContactDeleted: function(callback, context) {
            mediator.on(this.CONTACT_DELETED, callback, context);
        }
    };

    return ContactEvents;
});
```

## Asset Management

### RequireJS Configuration

```javascript
// requirejs.config.js
require.config({
    paths: {
        // Oro bundles
        'oroui': 'bundles/oroui/js',
        'orocontact': 'bundles/orocontact/js',
        'orodatagrid': 'bundles/orodatagrid/js',
        'oroform': 'bundles/oroform/js',
        
        // Third-party libraries
        'jquery': 'lib/jquery',
        'underscore': 'lib/underscore',
        'backbone': 'lib/backbone',
        'bootstrap': 'lib/bootstrap',
        'moment': 'lib/moment',
        'select2': 'lib/select2',
        'tinymce': 'lib/tinymce'
    },
    
    shim: {
        'backbone': {
            deps: ['underscore', 'jquery'],
            exports: 'Backbone'
        },
        'bootstrap': {
            deps: ['jquery']
        },
        'select2': {
            deps: ['jquery']
        }
    }
});
```

### Build Configuration

```javascript
// webpack.config.js (simplified)
const path = require('path');

module.exports = {
    entry: {
        'contact-bundle': './src/Oro/Bundle/ContactBundle/Resources/public/js/app.js'
    },
    
    output: {
        path: path.resolve(__dirname, 'public/js'),
        filename: '[name].min.js'
    },
    
    module: {
        rules: [
            {
                test: /\.js$/,
                exclude: /node_modules/,
                use: {
                    loader: 'babel-loader',
                    options: {
                        presets: ['@babel/preset-env']
                    }
                }
            }
        ]
    },
    
    optimization: {
        minimize: true
    }
};
```

## Development Guidelines

### Coding Standards

1. **Use AMD modules** for all JavaScript code
2. **Follow naming conventions**: CamelCase for classes, camelCase for methods
3. **Document functions** with JSDoc comments
4. **Handle errors gracefully** with try-catch blocks
5. **Use event-driven architecture** for component communication

### Best Practices

```javascript
// Good: Proper module definition
define([
    'underscore',
    'backbone'
], function(_, Backbone) {
    'use strict';

    /**
     * Example view with proper documentation
     * 
     * @class ExampleView
     * @extends Backbone.View
     */
    const ExampleView = Backbone.View.extend({
        /**
         * Initialize view
         * 
         * @param {Object} options Configuration options
         */
        initialize: function(options) {
            this.options = _.extend({}, this.options, options);
        }
    });

    return ExampleView;
});

// Bad: Global variables and missing documentation
var MyView = Backbone.View.extend({
    initialize: function(options) {
        this.options = options;
    }
});
```

### Testing

```javascript
// contact-view.spec.js
define([
    'jasmine',
    'orocontact/js/app/views/contact-view',
    'orocontact/js/app/models/contact-model'
], function(jasmine, ContactView, ContactModel) {
    'use strict';

    describe('ContactView', function() {
        let view, model;

        beforeEach(function() {
            model = new ContactModel({
                firstName: 'John',
                lastName: 'Doe',
                email: 'john.doe@example.com'
            });
            
            view = new ContactView({ model: model });
        });

        afterEach(function() {
            view.dispose();
        });

        it('should render contact information', function() {
            view.render();
            
            expect(view.$el.text()).toContain('John Doe');
            expect(view.$el.text()).toContain('john.doe@example.com');
        });

        it('should trigger edit event when edit button clicked', function() {
            spyOn(view, 'trigger');
            view.render();
            
            view.$('.contact-edit').click();
            
            expect(view.trigger).toHaveBeenCalledWith('contact:edit', model);
        });
    });
});
```

---

This documentation provides a comprehensive overview of OroCRM's frontend architecture and JavaScript components. For more detailed implementation examples, refer to the actual bundle source code and the [OroCRM Frontend Documentation](https://doc.oroinc.com/frontend/).