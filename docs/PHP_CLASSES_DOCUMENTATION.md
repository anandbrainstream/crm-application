# PHP Classes and Components Documentation

## Table of Contents
- [Overview](#overview)
- [Application Kernel](#application-kernel)
- [Entity Classes](#entity-classes)
- [Service Classes](#service-classes)
- [Controllers](#controllers)
- [Event Listeners](#event-listeners)
- [Data Transformers](#data-transformers)
- [Repositories](#repositories)
- [Forms](#forms)
- [Security](#security)
- [Configuration](#configuration)

## Overview

OroCRM is built on the Symfony framework and follows standard PHP design patterns. This documentation covers the main PHP classes and components that make up the application.

## Application Kernel

### AppKernel

**Location**: `src/AppKernel.php`

```php
<?php

use Oro\Bundle\DistributionBundle\OroKernel;
use Symfony\Component\Config\Loader\LoaderInterface;
use Symfony\Component\DependencyInjection\ContainerBuilder;

/**
 * Main application kernel that bootstraps the OroCRM application
 * 
 * Extends OroKernel which provides the core OroPlatform functionality
 * including bundle registration, container configuration, and environment setup.
 */
class AppKernel extends OroKernel
{
    /**
     * Registers application bundles
     * 
     * @return iterable Array of bundle instances
     */
    #[\Override]
    public function registerBundles(): iterable
    
    /**
     * Loads container configuration
     * 
     * @param LoaderInterface $loader Configuration loader
     */
    #[\Override]
    public function registerContainerConfiguration(LoaderInterface $loader)
    
    /**
     * Gets cache directory path
     * 
     * @return string Cache directory path
     */
    #[\Override]
    public function getCacheDir(): string
    
    /**
     * Gets log directory path
     * 
     * @return string Log directory path
     */
    #[\Override]
    public function getLogDir(): string
}
```

**Usage Example**:
```php
// Bootstrap the application kernel
$kernel = new AppKernel('prod', false);
$kernel->boot();

// Get container for dependency injection
$container = $kernel->getContainer();

// Get a service from container
$entityManager = $container->get('doctrine.orm.entity_manager');
```

## Entity Classes

Entity classes represent the data models in OroCRM. They are typically located in `src/Entity/` directories within bundles.

### Contact Entity

```php
<?php

namespace Oro\Bundle\ContactBundle\Entity;

use Doctrine\ORM\Mapping as ORM;
use Oro\Bundle\EntityConfigBundle\Metadata\Attribute as Oro;

/**
 * Contact entity representing a person in the CRM system
 * 
 * @ORM\Entity(repositoryClass="Oro\Bundle\ContactBundle\Repository\ContactRepository")
 * @ORM\Table(name="orocrm_contact")
 * @Oro\Config(
 *     routeName="oro_contact_index",
 *     routeView="oro_contact_view",
 *     routeCreate="oro_contact_create",
 *     defaultValues={
 *         "entity"={"icon"="fa-user"},
 *         "ownership"={
 *             "owner_type"="USER",
 *             "owner_field_name"="owner",
 *             "owner_column_name"="owner_id"
 *         },
 *         "security"={
 *             "type"="ACL",
 *             "group_name"=""
 *         },
 *         "grid"={
 *             "default"="contacts-grid"
 *         }
 *     }
 * )
 */
class Contact
{
    /**
     * @ORM\Id
     * @ORM\Column(type="integer")
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    protected ?int $id = null;
    
    /**
     * @ORM\Column(name="first_name", type="string", length=255, nullable=true)
     * @Oro\ConfigField(
     *     defaultValues={
     *         "merge"={"display"=true},
     *         "dataaudit"={"auditable"=true}
     *     }
     * )
     */
    protected ?string $firstName = null;
    
    /**
     * @ORM\Column(name="last_name", type="string", length=255, nullable=true)
     */
    protected ?string $lastName = null;
    
    /**
     * @ORM\Column(name="email", type="string", length=255, nullable=true)
     */
    protected ?string $email = null;
    
    /**
     * @ORM\ManyToOne(targetEntity="Oro\Bundle\UserBundle\Entity\User")
     * @ORM\JoinColumn(name="owner_id", referencedColumnName="id", onDelete="SET NULL")
     */
    protected ?User $owner = null;
    
    /**
     * @ORM\ManyToMany(targetEntity="Oro\Bundle\AccountBundle\Entity\Account", mappedBy="contacts")
     */
    protected Collection $accounts;
    
    public function __construct()
    {
        $this->accounts = new ArrayCollection();
    }
    
    // Getters and setters...
    
    /**
     * Get contact ID
     */
    public function getId(): ?int
    {
        return $this->id;
    }
    
    /**
     * Set first name
     */
    public function setFirstName(?string $firstName): self
    {
        $this->firstName = $firstName;
        return $this;
    }
    
    /**
     * Get first name
     */
    public function getFirstName(): ?string
    {
        return $this->firstName;
    }
    
    /**
     * Get full name combining first and last name
     */
    public function getFullName(): string
    {
        return trim($this->firstName . ' ' . $this->lastName);
    }
    
    /**
     * String representation of contact
     */
    public function __toString(): string
    {
        return $this->getFullName() ?: 'N/A';
    }
}
```

### Account Entity

```php
<?php

namespace Oro\Bundle\AccountBundle\Entity;

/**
 * Account entity representing a company or organization
 * 
 * @ORM\Entity(repositoryClass="Oro\Bundle\AccountBundle\Repository\AccountRepository")
 * @ORM\Table(name="orocrm_account")
 */
class Account
{
    /**
     * @ORM\Id
     * @ORM\Column(type="integer")
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    protected ?int $id = null;
    
    /**
     * @ORM\Column(name="name", type="string", length=255)
     */
    protected string $name;
    
    /**
     * @ORM\OneToMany(targetEntity="Contact", mappedBy="account", cascade={"persist"})
     */
    protected Collection $contacts;
    
    /**
     * @ORM\OneToMany(targetEntity="Opportunity", mappedBy="account")
     */
    protected Collection $opportunities;
    
    // Implementation details...
}
```

## Service Classes

Service classes contain business logic and are registered in the dependency injection container.

### ContactService

```php
<?php

namespace Oro\Bundle\ContactBundle\Service;

use Doctrine\ORM\EntityManagerInterface;
use Oro\Bundle\ContactBundle\Entity\Contact;
use Oro\Bundle\ContactBundle\Repository\ContactRepository;
use Symfony\Component\EventDispatcher\EventDispatcherInterface;

/**
 * Service for managing contact operations
 * 
 * Handles business logic for contact creation, updates, and validation.
 * Dispatches events for contact lifecycle operations.
 */
class ContactService
{
    private EntityManagerInterface $entityManager;
    private ContactRepository $contactRepository;
    private EventDispatcherInterface $eventDispatcher;
    
    public function __construct(
        EntityManagerInterface $entityManager,
        ContactRepository $contactRepository,
        EventDispatcherInterface $eventDispatcher
    ) {
        $this->entityManager = $entityManager;
        $this->contactRepository = $contactRepository;
        $this->eventDispatcher = $eventDispatcher;
    }
    
    /**
     * Creates a new contact
     * 
     * @param array $contactData Contact data array
     * @return Contact Created contact entity
     * @throws \InvalidArgumentException If required data is missing
     */
    public function createContact(array $contactData): Contact
    {
        $this->validateContactData($contactData);
        
        $contact = new Contact();
        $contact->setFirstName($contactData['firstName'] ?? null);
        $contact->setLastName($contactData['lastName'] ?? null);
        $contact->setEmail($contactData['email'] ?? null);
        
        // Dispatch pre-create event
        $event = new ContactEvent($contact);
        $this->eventDispatcher->dispatch($event, ContactEvents::PRE_CREATE);
        
        $this->entityManager->persist($contact);
        $this->entityManager->flush();
        
        // Dispatch post-create event
        $this->eventDispatcher->dispatch($event, ContactEvents::POST_CREATE);
        
        return $contact;
    }
    
    /**
     * Updates an existing contact
     * 
     * @param Contact $contact Contact to update
     * @param array $updateData Data to update
     * @return Contact Updated contact
     */
    public function updateContact(Contact $contact, array $updateData): Contact
    {
        if (isset($updateData['firstName'])) {
            $contact->setFirstName($updateData['firstName']);
        }
        
        if (isset($updateData['lastName'])) {
            $contact->setLastName($updateData['lastName']);
        }
        
        if (isset($updateData['email'])) {
            $contact->setEmail($updateData['email']);
        }
        
        $this->entityManager->flush();
        
        return $contact;
    }
    
    /**
     * Finds contacts by email
     * 
     * @param string $email Email to search for
     * @return Contact[] Array of matching contacts
     */
    public function findContactsByEmail(string $email): array
    {
        return $this->contactRepository->findByEmail($email);
    }
    
    /**
     * Validates contact data
     * 
     * @param array $data Contact data to validate
     * @throws \InvalidArgumentException If validation fails
     */
    private function validateContactData(array $data): void
    {
        if (empty($data['firstName']) && empty($data['lastName'])) {
            throw new \InvalidArgumentException('Either first name or last name is required');
        }
        
        if (!empty($data['email']) && !filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
            throw new \InvalidArgumentException('Invalid email format');
        }
    }
}
```

### Configuration

```yaml
# config/services.yml
services:
    oro_contact.service.contact:
        class: Oro\Bundle\ContactBundle\Service\ContactService
        arguments:
            - '@doctrine.orm.entity_manager'
            - '@oro_contact.repository.contact'
            - '@event_dispatcher'
        public: true
```

## Controllers

Controllers handle HTTP requests and responses.

### ContactController

```php
<?php

namespace Oro\Bundle\ContactBundle\Controller;

use Oro\Bundle\SecurityBundle\Attribute\Acl;
use Oro\Bundle\SecurityBundle\Attribute\AclAncestor;
use Sensio\Bundle\FrameworkExtraBundle\Configuration\Template;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

/**
 * Contact controller handling web interface for contact management
 * 
 * @Route("/contact")
 */
class ContactController extends AbstractController
{
    /**
     * Lists all contacts
     * 
     * @Route("/", name="oro_contact_index")
     * @Template
     * @Acl(
     *     id="oro_contact_view",
     *     type="entity",
     *     class="OroContactBundle:Contact",
     *     permission="VIEW"
     * )
     */
    public function indexAction(): array
    {
        return [
            'entity_class' => Contact::class
        ];
    }
    
    /**
     * Shows contact details
     * 
     * @Route("/view/{id}", name="oro_contact_view", requirements={"id"="\d+"})
     * @Template
     * @Acl(
     *     id="oro_contact_view",
     *     type="entity",
     *     class="OroContactBundle:Contact",
     *     permission="VIEW"
     * )
     */
    public function viewAction(Contact $contact): array
    {
        return [
            'entity' => $contact
        ];
    }
    
    /**
     * Creates new contact
     * 
     * @Route("/create", name="oro_contact_create")
     * @Template("@OroContact/Contact/update.html.twig")
     * @Acl(
     *     id="oro_contact_create",
     *     type="entity",
     *     class="OroContactBundle:Contact",
     *     permission="CREATE"
     * )
     */
    public function createAction(Request $request): array|Response
    {
        $contact = new Contact();
        $form = $this->createForm(ContactType::class, $contact);
        
        if ($this->get('oro_form.handler.contact')->process($contact, $form, $request)) {
            $this->addFlash('success', 'Contact created successfully');
            
            return $this->redirectToRoute('oro_contact_view', ['id' => $contact->getId()]);
        }
        
        return [
            'entity' => $contact,
            'form' => $form->createView()
        ];
    }
    
    /**
     * Edits existing contact
     * 
     * @Route("/update/{id}", name="oro_contact_update", requirements={"id"="\d+"})
     * @Template
     * @Acl(
     *     id="oro_contact_update",
     *     type="entity",
     *     class="OroContactBundle:Contact",
     *     permission="EDIT"
     * )
     */
    public function updateAction(Contact $contact, Request $request): array|Response
    {
        $form = $this->createForm(ContactType::class, $contact);
        
        if ($this->get('oro_form.handler.contact')->process($contact, $form, $request)) {
            $this->addFlash('success', 'Contact updated successfully');
            
            return $this->redirectToRoute('oro_contact_view', ['id' => $contact->getId()]);
        }
        
        return [
            'entity' => $contact,
            'form' => $form->createView()
        ];
    }
    
    /**
     * Deletes contact
     * 
     * @Route("/delete/{id}", name="oro_contact_delete", requirements={"id"="\d+"}, methods={"DELETE"})
     * @Acl(
     *     id="oro_contact_delete",
     *     type="entity",
     *     class="OroContactBundle:Contact",
     *     permission="DELETE"
     * )
     */
    public function deleteAction(Contact $contact): JsonResponse
    {
        $entityManager = $this->getDoctrine()->getManager();
        $entityManager->remove($contact);
        $entityManager->flush();
        
        return new JsonResponse(['success' => true]);
    }
}
```

## Event Listeners

Event listeners respond to application events.

### ContactEventListener

```php
<?php

namespace Oro\Bundle\ContactBundle\EventListener;

use Oro\Bundle\ContactBundle\Event\ContactEvent;
use Oro\Bundle\ContactBundle\Events\ContactEvents;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

/**
 * Listens to contact-related events
 * 
 * Handles operations that should occur when contacts are created, updated, or deleted.
 */
class ContactEventListener implements EventSubscriberInterface
{
    /**
     * {@inheritdoc}
     */
    public static function getSubscribedEvents(): array
    {
        return [
            ContactEvents::POST_CREATE => 'onContactCreated',
            ContactEvents::POST_UPDATE => 'onContactUpdated',
            ContactEvents::PRE_DELETE => 'onContactDeleted'
        ];
    }
    
    /**
     * Handles contact creation
     * 
     * @param ContactEvent $event Contact creation event
     */
    public function onContactCreated(ContactEvent $event): void
    {
        $contact = $event->getContact();
        
        // Send welcome email
        $this->sendWelcomeEmail($contact);
        
        // Log activity
        $this->logActivity('contact.created', $contact);
        
        // Update statistics
        $this->updateContactStatistics();
    }
    
    /**
     * Handles contact updates
     * 
     * @param ContactEvent $event Contact update event
     */
    public function onContactUpdated(ContactEvent $event): void
    {
        $contact = $event->getContact();
        
        // Log activity
        $this->logActivity('contact.updated', $contact);
        
        // Check for email changes
        if ($event->hasFieldChanged('email')) {
            $this->handleEmailChange($contact);
        }
    }
    
    /**
     * Handles contact deletion
     * 
     * @param ContactEvent $event Contact deletion event
     */
    public function onContactDeleted(ContactEvent $event): void
    {
        $contact = $event->getContact();
        
        // Clean up related data
        $this->cleanupContactData($contact);
        
        // Log activity
        $this->logActivity('contact.deleted', $contact);
    }
    
    private function sendWelcomeEmail(Contact $contact): void
    {
        // Implementation for sending welcome email
    }
    
    private function logActivity(string $action, Contact $contact): void
    {
        // Implementation for logging activity
    }
    
    private function updateContactStatistics(): void
    {
        // Implementation for updating statistics
    }
    
    private function handleEmailChange(Contact $contact): void
    {
        // Implementation for handling email changes
    }
    
    private function cleanupContactData(Contact $contact): void
    {
        // Implementation for cleaning up related data
    }
}
```

## Repositories

Repository classes handle database queries.

### ContactRepository

```php
<?php

namespace Oro\Bundle\ContactBundle\Repository;

use Doctrine\ORM\EntityRepository;
use Doctrine\ORM\QueryBuilder;
use Oro\Bundle\ContactBundle\Entity\Contact;

/**
 * Repository for Contact entities
 * 
 * Provides custom query methods for retrieving contacts with various criteria.
 */
class ContactRepository extends EntityRepository
{
    /**
     * Finds contacts by email
     * 
     * @param string $email Email to search for
     * @return Contact[] Array of contacts
     */
    public function findByEmail(string $email): array
    {
        return $this->createQueryBuilder('c')
            ->where('c.email = :email')
            ->setParameter('email', $email)
            ->getQuery()
            ->getResult();
    }
    
    /**
     * Finds contacts by name (first or last)
     * 
     * @param string $name Name to search for
     * @return Contact[] Array of contacts
     */
    public function findByName(string $name): array
    {
        return $this->createQueryBuilder('c')
            ->where('c.firstName LIKE :name OR c.lastName LIKE :name')
            ->setParameter('name', '%' . $name . '%')
            ->getQuery()
            ->getResult();
    }
    
    /**
     * Gets contacts for a specific account
     * 
     * @param int $accountId Account ID
     * @return QueryBuilder Query builder for chaining
     */
    public function getContactsForAccountQB(int $accountId): QueryBuilder
    {
        return $this->createQueryBuilder('c')
            ->join('c.accounts', 'a')
            ->where('a.id = :accountId')
            ->setParameter('accountId', $accountId);
    }
    
    /**
     * Gets recently created contacts
     * 
     * @param int $limit Number of contacts to return
     * @return Contact[] Array of recent contacts
     */
    public function getRecentContacts(int $limit = 10): array
    {
        return $this->createQueryBuilder('c')
            ->orderBy('c.createdAt', 'DESC')
            ->setMaxResults($limit)
            ->getQuery()
            ->getResult();
    }
    
    /**
     * Counts total contacts
     * 
     * @return int Total number of contacts
     */
    public function countContacts(): int
    {
        return (int) $this->createQueryBuilder('c')
            ->select('COUNT(c.id)')
            ->getQuery()
            ->getSingleScalarResult();
    }
}
```

## Forms

Form types define the structure and validation of forms.

### ContactType

```php
<?php

namespace Oro\Bundle\ContactBundle\Form\Type;

use Oro\Bundle\ContactBundle\Entity\Contact;
use Symfony\Component\Form\AbstractType;
use Symfony\Component\Form\Extension\Core\Type\EmailType;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\FormBuilderInterface;
use Symfony\Component\OptionsResolver\OptionsResolver;
use Symfony\Component\Validator\Constraints as Assert;

/**
 * Form type for Contact entity
 * 
 * Defines form structure, validation rules, and rendering options for contact forms.
 */
class ContactType extends AbstractType
{
    /**
     * {@inheritdoc}
     */
    public function buildForm(FormBuilderInterface $builder, array $options): void
    {
        $builder
            ->add('firstName', TextType::class, [
                'label' => 'oro.contact.first_name.label',
                'required' => false,
                'constraints' => [
                    new Assert\Length(['max' => 255])
                ]
            ])
            ->add('lastName', TextType::class, [
                'label' => 'oro.contact.last_name.label',
                'required' => false,
                'constraints' => [
                    new Assert\Length(['max' => 255])
                ]
            ])
            ->add('email', EmailType::class, [
                'label' => 'oro.contact.email.label',
                'required' => false,
                'constraints' => [
                    new Assert\Email(),
                    new Assert\Length(['max' => 255])
                ]
            ])
            ->add('phone', TextType::class, [
                'label' => 'oro.contact.phone.label',
                'required' => false
            ])
            ->add('jobTitle', TextType::class, [
                'label' => 'oro.contact.job_title.label',
                'required' => false
            ]);
    }
    
    /**
     * {@inheritdoc}
     */
    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver->setDefaults([
            'data_class' => Contact::class,
            'csrf_protection' => true,
            'csrf_field_name' => '_token',
            'csrf_token_id' => 'contact'
        ]);
    }
    
    /**
     * {@inheritdoc}
     */
    public function getBlockPrefix(): string
    {
        return 'oro_contact';
    }
}
```

## Security

Security classes handle authentication and authorization.

### ContactVoter

```php
<?php

namespace Oro\Bundle\ContactBundle\Security;

use Oro\Bundle\ContactBundle\Entity\Contact;
use Oro\Bundle\UserBundle\Entity\User;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
use Symfony\Component\Security\Core\Authorization\Voter\Voter;

/**
 * Security voter for Contact entities
 * 
 * Determines whether a user has permission to perform actions on contacts.
 */
class ContactVoter extends Voter
{
    const VIEW = 'view';
    const EDIT = 'edit';
    const DELETE = 'delete';
    
    /**
     * {@inheritdoc}
     */
    protected function supports(string $attribute, $subject): bool
    {
        return in_array($attribute, [self::VIEW, self::EDIT, self::DELETE])
            && $subject instanceof Contact;
    }
    
    /**
     * {@inheritdoc}
     */
    protected function voteOnAttribute(string $attribute, $subject, TokenInterface $token): bool
    {
        $user = $token->getUser();
        
        if (!$user instanceof User) {
            return false;
        }
        
        /** @var Contact $contact */
        $contact = $subject;
        
        switch ($attribute) {
            case self::VIEW:
                return $this->canView($contact, $user);
            case self::EDIT:
                return $this->canEdit($contact, $user);
            case self::DELETE:
                return $this->canDelete($contact, $user);
        }
        
        return false;
    }
    
    private function canView(Contact $contact, User $user): bool
    {
        // Users can view contacts they own or if they have VIEW permission
        return $contact->getOwner() === $user || $user->hasRole('ROLE_CONTACT_VIEW');
    }
    
    private function canEdit(Contact $contact, User $user): bool
    {
        // Users can edit contacts they own or if they have EDIT permission
        return $contact->getOwner() === $user || $user->hasRole('ROLE_CONTACT_EDIT');
    }
    
    private function canDelete(Contact $contact, User $user): bool
    {
        // Only contact owners or admins can delete contacts
        return $contact->getOwner() === $user || $user->hasRole('ROLE_ADMIN');
    }
}
```

## Usage Examples

### Creating a Contact Programmatically

```php
// Get the contact service
$contactService = $container->get('oro_contact.service.contact');

// Create contact data
$contactData = [
    'firstName' => 'John',
    'lastName' => 'Doe',
    'email' => 'john.doe@example.com',
    'phone' => '+1-234-567-8900'
];

// Create the contact
try {
    $contact = $contactService->createContact($contactData);
    echo "Contact created with ID: " . $contact->getId();
} catch (\InvalidArgumentException $e) {
    echo "Error creating contact: " . $e->getMessage();
}
```

### Querying Contacts

```php
// Get entity manager
$entityManager = $container->get('doctrine.orm.entity_manager');
$contactRepository = $entityManager->getRepository(Contact::class);

// Find contacts by email
$contacts = $contactRepository->findByEmail('john.doe@example.com');

// Get recent contacts
$recentContacts = $contactRepository->getRecentContacts(5);

// Count total contacts
$totalContacts = $contactRepository->countContacts();
```

### Handling Forms

```php
// In a controller
public function createAction(Request $request): Response
{
    $contact = new Contact();
    $form = $this->createForm(ContactType::class, $contact);
    
    $form->handleRequest($request);
    
    if ($form->isSubmitted() && $form->isValid()) {
        $entityManager = $this->getDoctrine()->getManager();
        $entityManager->persist($contact);
        $entityManager->flush();
        
        return $this->redirectToRoute('oro_contact_view', ['id' => $contact->getId()]);
    }
    
    return $this->render('@OroContact/Contact/create.html.twig', [
        'form' => $form->createView()
    ]);
}
```

---

This documentation provides a comprehensive overview of the PHP classes and components in OroCRM. For more specific implementation details, refer to the actual source code and the [OroCRM documentation](https://doc.oroinc.com).