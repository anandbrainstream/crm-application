# Configuration and Deployment Documentation

## Table of Contents
- [Overview](#overview)
- [Environment Configuration](#environment-configuration)
- [Application Configuration](#application-configuration)
- [Database Configuration](#database-configuration)
- [Security Configuration](#security-configuration)
- [Caching Configuration](#caching-configuration)
- [Queue and Message Configuration](#queue-and-message-configuration)
- [Search Configuration](#search-configuration)
- [Email Configuration](#email-configuration)
- [Assets and Frontend](#assets-and-frontend)
- [Deployment](#deployment)
- [Environment Variables Reference](#environment-variables-reference)

## Overview

OroCRM uses a flexible configuration system based on Symfony's configuration component. Configuration files are organized by environment and functionality, allowing for easy deployment across different environments while maintaining security and performance.

### Configuration Structure

```
config/
├── config.yml              # Main application configuration
├── config_dev.yml           # Development environment overrides
├── config_prod.yml          # Production environment overrides
├── config_test.yml          # Test environment overrides
├── parameters.yml           # Environment-specific parameters (git-ignored)
├── routing.yml              # Application routing
├── security.yml             # Security configuration
└── doctrine.yml             # Database configuration
```

## Environment Configuration

### Environment Files

OroCRM uses environment files to manage configuration across different deployment stages:

**.env-app** (Main environment file):
```bash
# Application Environment
ORO_ENV=prod
ORO_DEBUG=false
ORO_SECRET=YourSecretKeyHere

# Database Configuration
ORO_DB_DSN=postgresql://username:password@localhost:5432/oro_crm

# Mailer Configuration
ORO_MAILER_DSN=smtp://smtp.example.com:587?username=user&password=pass

# Search Engine
ORO_SEARCH_ENGINE_DSN=elasticsearch://localhost:9200?prefix=oro_search

# Redis Configuration
ORO_REDIS_URL=redis://localhost:6379
ORO_REDIS_CACHE_DSN=redis://localhost:6379/1
ORO_REDIS_DOCTRINE_DSN=redis://localhost:6379/2
ORO_REDIS_SESSION_DSN=redis://localhost:6379/0

# WebSocket Configuration
ORO_WEBSOCKET_SERVER_DSN=//0.0.0.0:8080
ORO_WEBSOCKET_FRONTEND_DSN=//*:8080/ws
ORO_WEBSOCKET_BACKEND_DSN=tcp://127.0.0.1:8080

# Message Queue
ORO_MQ_DSN=amqp://guest:guest@localhost:5672/%2f

# File Paths
ORO_MAINTENANCE_LOCK_FILE_PATH=/var/www/oro/var/maintenance/maintenance_lock
ORO_OAUTH_PUBLIC_KEY_PATH=/var/www/oro/var/oauth_public.key
ORO_OAUTH_PRIVATE_KEY_PATH=/var/www/oro/var/oauth_private.key
ORO_LOG_PATH=/var/www/oro/var/logs/prod.log

# Asset Processing
ORO_JPEGOPTIM_BINARY=/usr/bin/jpegoptim
ORO_PNGQUANT_BINARY=/usr/bin/pngquant

# Tracking
ORO_TRACKING_DATA_FOLDER=/var/www/oro/var/tracking
```

**.env-app.test** (Test environment overrides):
```bash
ORO_ENV=test
ORO_DEBUG=true
ORO_DB_DSN=postgresql://username:password@localhost:5432/oro_crm_test
ORO_MAILER_DSN=null://null
ORO_SEARCH_ENGINE_DSN=orm:
```

**.env-build** (Build environment):
```bash
ORO_ENV=prod
ORO_DEBUG=false
ORO_DB_DSN=postgresql://build:build@db:5432/oro_build
```

## Application Configuration

### Main Configuration (config.yml)

```yaml
imports:
    - { resource: parameters.yml, ignore_errors: not_found }
    - { resource: security.yml }
    - { resource: doctrine.yml }

parameters:
    # Core parameters
    web_backend_prefix: ''
    database_server_version: '13.7'
    secret: '%env(ORO_SECRET)%'
    
    # Service endpoints
    database_dsn: '%env(ORO_DB_DSN)%'
    mailer_dsn: '%env(ORO_MAILER_DSN)%'
    search_engine_dsn: '%env(ORO_SEARCH_ENGINE_DSN)%'
    session_handler_dsn: '%env(ORO_SESSION_DSN)%'
    message_queue_transport_dsn: '%env(ORO_MQ_DSN)%'
    
    # WebSocket configuration
    websocket_server_dsn: '%env(ORO_WEBSOCKET_SERVER_DSN)%'
    websocket_frontend_dsn: '%env(ORO_WEBSOCKET_FRONTEND_DSN)%'
    websocket_backend_dsn: '%env(ORO_WEBSOCKET_BACKEND_DSN)%'
    
    # File paths
    maintenance_lock_file_path: '%env(resolve:ORO_MAINTENANCE_LOCK_FILE_PATH)%'
    oauth2_public_key: '%env(resolve:ORO_OAUTH_PUBLIC_KEY_PATH)%'
    oauth2_private_key: '%env(resolve:ORO_OAUTH_PRIVATE_KEY_PATH)%'
    log_path: '%env(resolve:ORO_LOG_PATH)%'

framework:
    translator:
        paths:
            - '%kernel.project_dir%/translations'
        fallback: en
    secret: "%secret%"
    router:
        resource: "%kernel.project_dir%/config/routing.yml"
        strict_requirements: "%kernel.debug%"
    form:
        legacy_error_messages: false
    csrf_protection: true
    validation:
        enable_annotations: true
    assets:
        version_strategy: 'Oro\Bundle\AssetBundle\VersionStrategy\BuildVersionStrategy'
    default_locale: en
    session:
        name: CRMID
        handler_id: "%session_handler%"
        save_path: '%kernel.project_dir%/var/sessions/%kernel.environment%'
        gc_maxlifetime: 7200
        cookie_httponly: true
        cookie_secure: 'auto'
    fragments:
        enabled: false
        path: /_fragment
    serializer:
        enabled: true
    mailer:
        transports:
            main: 'oro://system-config?fallback=%mailer_dsn%'
            oro_user_email_origin: 'oro://user-email-origin'

# Twig Configuration
twig:
    debug: "%kernel.debug%"
    strict_variables: "%kernel.debug%"
    globals:
        bap:
            layout: base.html.twig

# Oro Bundle Configurations
oro_ui:
    settings:
        organization_name:
            value: "OroCRM"

oro_theme:
    active_theme: oro

oro_locale:
    formatting_code: en
    language: en

oro_attachment:
    upload_file_mime_types:
        - text/csv
        - text/plain
        - application/msword
        - application/vnd.openxmlformats-officedocument.wordprocessingml.document
        - application/vnd.ms-excel
        - application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
        - application/pdf
        - application/zip
        - image/gif
        - image/jpeg
        - image/png
        - image/webp
    upload_image_mime_types:
        - image/gif
        - image/jpeg
        - image/png
        - image/webp
```

### Production Configuration (config_prod.yml)

```yaml
imports:
    - { resource: config.yml }

framework:
    validation:
        cache: validator.mapping.cache.symfony
    serializer:
        cache: serializer.mapping.cache.symfony

monolog:
    handlers:
        main:
            type: fingers_crossed
            action_level: error
            handler: nested
        nested:
            type: rotating_file
            path: '%log_path%'
            level: info
            max_files: 10
        console:
            type: console
            process_psr_3_messages: false
            channels: ["!event", "!doctrine", "!console"]

doctrine:
    orm:
        metadata_cache_driver:
            type: pool
            pool: doctrine.system_cache_pool
        query_cache_driver:
            type: pool
            pool: doctrine.system_cache_pool
        result_cache_driver:
            type: pool
            pool: doctrine.result_cache_pool

framework:
    cache:
        pools:
            doctrine.result_cache_pool:
                adapter: cache.adapter.redis
                provider: 'redis://localhost:6379/1'
            doctrine.system_cache_pool:
                adapter: cache.adapter.redis
                provider: 'redis://localhost:6379/2'
```

### Development Configuration (config_dev.yml)

```yaml
imports:
    - { resource: config.yml }

framework:
    router:
        resource: "%kernel.project_dir%/config/routing_dev.yml"
        strict_requirements: true
    profiler:
        enabled: true
        only_exceptions: false

web_profiler:
    toolbar: true
    intercept_redirects: false

monolog:
    handlers:
        main:
            type: stream
            path: '%log_path%'
            level: debug
            channels: ["!event"]
        console:
            type: console
            process_psr_3_messages: false
            channels: ["!event", "!doctrine", "!console"]
        firephp:
            type: firephp
            level: info
            channels: ["!event"]

oro_assetic:
    debug: true
```

## Database Configuration

### Doctrine Configuration (doctrine.yml)

```yaml
doctrine:
    dbal:
        default_connection: default
        connections:
            default:
                driver: pdo_pgsql
                url: '%database_dsn%'
                server_version: '%database_server_version%'
                charset: UTF8
                default_table_options:
                    charset: utf8
                    collate: utf8_unicode_ci
                mapping_types:
                    enum: string
                    json: json
                types:
                    datetime: Oro\Bundle\LocaleBundle\DoctrineExtensions\DBAL\Types\UTCDateTimeType
                    datetimetz: Oro\Bundle\LocaleBundle\DoctrineExtensions\DBAL\Types\UTCDateTimeTzType
                    
    orm:
        auto_generate_proxy_classes: "%kernel.debug%"
        entity_managers:
            default:
                connection: default
                naming_strategy: doctrine.orm.naming_strategy.underscore
                auto_mapping: true
                dql:
                    datetime_functions:
                        date: Oro\Bundle\LocaleBundle\DoctrineExtensions\DBAL\Types\UTCDateTimeType
                        time: Oro\Bundle\LocaleBundle\DoctrineExtensions\DBAL\Types\UTCDateTimeType
                        timestamp: Oro\Bundle\LocaleBundle\DoctrineExtensions\DBAL\Types\UTCDateTimeType
                filters:
                    softdeleteable:
                        class: Gedmo\SoftDeleteable\Filter\SoftDeleteableFilter
                        enabled: true

# Example entity configuration
oro_entity:
    exclusions:
        - { entity: Oro\Bundle\UserBundle\Entity\User, field: salt }
        - { entity: Oro\Bundle\UserBundle\Entity\User, field: password }
    virtual_fields:
        Oro\Bundle\ContactBundle\Entity\Contact:
            fullName:
                query:
                    select:
                        expr: CONCAT(CONCAT(COALESCE(entity.firstName, ''), ' '), COALESCE(entity.lastName, ''))
                        return_type: string
```

### Database Migrations

```yaml
# Configuration for doctrine migrations
doctrine_migrations:
    migrations_paths:
        'Application\Migrations': '%kernel.project_dir%/src/Migrations'
    organize_migrations: false
    table_name: 'oro_migrations'
    column_name: 'version'
    column_length: 14
    executed_at_column_name: 'executed_at'
    name: 'OroCRM Migrations'
```

## Security Configuration

### Security Configuration (security.yml)

```yaml
security:
    providers:
        oro_user:
            id: oro_user.security.provider
        
    firewalls:
        dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false
            
        main:
            pattern: ^/
            provider: oro_user
            stateless: false
            anonymous: true
            logout:
                path: oro_user_security_logout
                target: oro_user_security_login
            form_login:
                check_path: oro_user_security_check
                login_path: oro_user_security_login
                default_target_path: oro_default
            remember_me:
                secret: '%secret%'
                name: CRMID_REMEMBER_ME
                lifetime: 1209600
                httponly: true
                
        api:
            pattern: ^/api/rest/.*
            provider: oro_user
            stateless: true
            oauth2: true

    access_control:
        - { path: ^/admin/login, roles: IS_AUTHENTICATED_ANONYMOUSLY }
        - { path: ^/admin/reset, roles: IS_AUTHENTICATED_ANONYMOUSLY }
        - { path: ^/api/rest/login, roles: IS_AUTHENTICATED_ANONYMOUSLY }
        - { path: ^/api/rest/ping, roles: IS_AUTHENTICATED_ANONYMOUSLY }
        - { path: ^/api/rest/.*, roles: ROLE_API }
        - { path: ^/, roles: ROLE_USER }

    role_hierarchy:
        ROLE_ADMIN: [ROLE_USER]
        ROLE_SUPER_ADMIN: [ROLE_ADMIN, ROLE_ALLOWED_TO_SWITCH]

# OAuth2 Configuration
oauth2:
    resource_server:
        resource_server: oro_oauth2_server.resource_server
    authorization_server:
        private_key: '%oauth2_private_key%'
        public_key: '%oauth2_public_key%'
        encryption_key: '%secret%'
        access_tokens_expire_in: PT1H
        refresh_tokens_expire_in: P1M
        auth_codes_expire_in: PT10M
```

## Caching Configuration

### Cache Configuration

```yaml
framework:
    cache:
        app: cache.adapter.filesystem
        system: cache.adapter.system
        directory: '%kernel.cache_dir%/pools'
        default_redis_provider: 'redis://localhost:6379'
        
        pools:
            # Doctrine caches
            doctrine.result_cache_pool:
                adapter: cache.adapter.redis
                provider: '%env(ORO_REDIS_DOCTRINE_DSN)%'
                
            doctrine.system_cache_pool:
                adapter: cache.adapter.redis
                provider: '%env(ORO_REDIS_CACHE_DSN)%'
                
            # Application specific caches
            oro.cache.abstract:
                abstract: true
                adapter: cache.adapter.redis
                provider: '%env(ORO_REDIS_CACHE_DSN)%'
                
            oro.cache.serializer:
                parent: oro.cache.abstract
                tags: oro.cache.serializer
                
            oro.cache.annotations:
                parent: oro.cache.abstract
                tags: oro.cache.annotations

# Redis Configuration
snc_redis:
    clients:
        default:
            type: predis
            alias: default
            dsn: '%env(ORO_REDIS_URL)%'
            options:
                prefix: oro_
        cache:
            type: predis
            alias: cache
            dsn: '%env(ORO_REDIS_CACHE_DSN)%'
        session:
            type: predis
            alias: session
            dsn: '%env(ORO_REDIS_SESSION_DSN)%'
```

## Queue and Message Configuration

### Message Queue Configuration

```yaml
oro_message_queue:
    transport:
        default: '%message_queue_transport_dsn%'
    client:
        router_processor: oro_message_queue.client.route_message_processor
        router_destination: default
        default_destination: default
        
# AMQP Configuration (if using RabbitMQ)
old_sound_rabbit_mq:
    connections:
        default:
            host: localhost
            port: 5672
            user: guest
            password: guest
            vhost: /
            lazy: false
            connection_timeout: 3
            read_write_timeout: 3
            heartbeat: 0

# Supervisor Configuration for Queue Processing
oro_cron:
    jms_jobs: true
    max_concurrent_jobs: 5
    max_runtime: 3600
```

### Queue Worker Configuration

```bash
# /etc/supervisor/conf.d/oro-message-queue.conf
[program:oro_message_consumer]
command=/var/www/oro/bin/console oro:message-queue:consume --env=prod --no-debug
process_name=%(program_name)s_%(process_num)02d
numprocs=4
autostart=true
autorestart=true
startsecs=0
user=www-data
directory=/var/www/oro
stdout_logfile=/var/log/supervisor/oro_message_consumer.log
stderr_logfile=/var/log/supervisor/oro_message_consumer_error.log
```

## Search Configuration

### Elasticsearch Configuration

```yaml
oro_search:
    engine: elastic_search
    engine_parameters:
        hosts: ['localhost:9200']
        index_prefix: oro_search
        
oro_elastic_search:
    servers:
        - host: localhost
          port: 9200
    index_prefix: 'oro_search_%oro_search.index_name%'
    
# Search index mapping
oro_website_search:
    engine: elastic_search
    engine_parameters:
        hosts: ['localhost:9200']
        index_prefix: oro_website_search
```

### Search Entity Configuration

```yaml
# Resources/config/oro/search.yml
oro_search:
    Oro\Bundle\ContactBundle\Entity\Contact:
        alias: contact
        title_fields: [firstName, lastName]
        route:
            name: oro_contact_view
            parameters:
                id: id
        search_template: 'OroContactBundle::Search/result.html.twig'
        fields:
            - name: firstName
              target_type: text
              target_fields: [firstName]
            - name: lastName
              target_type: text
              target_fields: [lastName]
            - name: email
              target_type: text
              target_fields: [email]
            - name: createdAt
              target_type: datetime
              target_fields: [createdAt]
```

## Email Configuration

### Email System Configuration

```yaml
oro_email:
    email_sync_exclusions:
        - 'noreply@'
        - 'no-reply@'
        - 'donotreply@'
    flash_notification:
        max_emails_display: 4
    attachment:
        max_size: 10485760 # 10MB

oro_imap:
    default_timeout: 30

oro_notification:
    email_notification_sender_email: '%env(ORO_NOTIFICATION_SENDER_EMAIL)%'
    email_notification_sender_name: '%env(ORO_NOTIFICATION_SENDER_NAME)%'

# Swiftmailer Configuration
swiftmailer:
    default_mailer: oro_user_mailer
    mailers:
        oro_user_mailer:
            transport: '%mailer_transport%'
            host: '%mailer_host%'
            port: '%mailer_port%'
            encryption: '%mailer_encryption%'
            username: '%mailer_user%'
            password: '%mailer_password%'
            delivery_addresses: ['%mailer_delivery_address%']
```

### Email Templates

```yaml
# Email template configuration
oro_email:
    email_templates:
        contact_created:
            subject: 'New Contact Created'
            template: '@OroContact/Email/contact_created.html.twig'
            entity_name: 'Oro\Bundle\ContactBundle\Entity\Contact'
        opportunity_closed:
            subject: 'Opportunity Closed'
            template: '@OroSales/Email/opportunity_closed.html.twig'
            entity_name: 'Oro\Bundle\SalesBundle\Entity\Opportunity'
```

## Assets and Frontend

### Asset Configuration

```yaml
oro_asset:
    build_timeout: 300
    npm_install_timeout: 900
    
oro_ui:
    application_name: "OroCRM"
    application_title: "OroCRM"
    
# Webpack Configuration
webpack_encore:
    output_path: '%kernel.project_dir%/public/build'
    entry:
        app:
            - './assets/js/app.js'
            - './assets/css/app.scss'
    shared_entry: false
    
# SCSS/CSS Configuration
assetic:
    debug: '%kernel.debug%'
    use_controller: false
    bundles: ['OroUIBundle']
    filters:
        cssrewrite: ~
        scssphp:
            formatter: 'Leafo\ScssPhp\Formatter\Compressed'
```

### Frontend Build Configuration

```javascript
// webpack.config.js
const OroConfig = require('@oro/webpack-config-builder');

module.exports = OroConfig.getWebpackConfig({
    entry: {
        'oro-app': './public/js/app/oro-app.js'
    },
    resolve: {
        modules: ['node_modules', 'public/bundles'],
        alias: {
            'oro': 'orobundle/js',
            'jquery': 'jquery/dist/jquery'
        }
    }
});
```

## Deployment

### Production Deployment Script

```bash
#!/bin/bash
# deploy.sh

# Set environment
export ORO_ENV=prod
export ORO_DEBUG=false

# Update code
git pull origin main

# Install dependencies
composer install --no-dev --optimize-autoloader
npm ci --production

# Clear and warm up cache
bin/console cache:clear --env=prod --no-debug
bin/console cache:warmup --env=prod --no-debug

# Update database
bin/console oro:platform:update --force --timeout=0

# Build assets
npm run build

# Set permissions
chown -R www-data:www-data var/
chmod -R 755 var/

# Restart services
sudo service php8.1-fpm restart
sudo service nginx restart
sudo supervisorctl restart oro_message_consumer:*

echo "Deployment completed successfully"
```

### Docker Configuration

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    environment:
      - ORO_ENV=prod
      - ORO_DEBUG=false
      - ORO_DB_DSN=postgresql://oro:oro@db:5432/oro_crm
      - ORO_REDIS_URL=redis://redis:6379
      - ORO_SEARCH_ENGINE_DSN=elasticsearch://elasticsearch:9200
    volumes:
      - ./var:/var/www/oro/var
      - ./public/media:/var/www/oro/public/media
    depends_on:
      - db
      - redis
      - elasticsearch

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: oro_crm
      POSTGRES_USER: oro
      POSTGRES_PASSWORD: oro
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:6-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

  elasticsearch:
    image: elasticsearch:7.17.0
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./docker/nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./public:/var/www/oro/public
    depends_on:
      - app

volumes:
  postgres_data:
  redis_data:
  elasticsearch_data:
```

### Kubernetes Configuration

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: oro-crm
spec:
  replicas: 3
  selector:
    matchLabels:
      app: oro-crm
  template:
    metadata:
      labels:
        app: oro-crm
    spec:
      containers:
      - name: oro-crm
        image: oro/crm:latest
        ports:
        - containerPort: 80
        env:
        - name: ORO_ENV
          value: "prod"
        - name: ORO_DB_DSN
          valueFrom:
            secretKeyRef:
              name: oro-secrets
              key: database-dsn
        - name: ORO_REDIS_URL
          value: "redis://redis-service:6379"
        volumeMounts:
        - name: oro-storage
          mountPath: /var/www/oro/var
      volumes:
      - name: oro-storage
        persistentVolumeClaim:
          claimName: oro-pvc
```

## Environment Variables Reference

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `ORO_ENV` | Application environment | `prod`, `dev`, `test` |
| `ORO_DEBUG` | Debug mode | `true`, `false` |
| `ORO_SECRET` | Application secret key | Random 32+ character string |
| `ORO_DB_DSN` | Database connection string | `postgresql://user:pass@host:5432/db` |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ORO_MAILER_DSN` | Mail server configuration | `native://default` |
| `ORO_REDIS_URL` | Redis server URL | `redis://127.0.0.1:6379` |
| `ORO_SEARCH_ENGINE_DSN` | Search engine configuration | `orm:` |
| `ORO_MQ_DSN` | Message queue configuration | `dbal:` |
| `ORO_WEBSOCKET_SERVER_DSN` | WebSocket server address | `//0.0.0.0:8080` |
| `ORO_MAINTENANCE_LOCK_FILE_PATH` | Maintenance mode lock file | `var/maintenance/maintenance_lock` |

### Performance Variables

| Variable | Description | Recommended |
|----------|-------------|-------------|
| `ORO_LOG_STACKTRACE_LEVEL` | Minimum level for stack traces | `error` |
| `ORO_JPEGOPTIM_BINARY` | JPEG optimization binary path | `/usr/bin/jpegoptim` |
| `ORO_PNGQUANT_BINARY` | PNG optimization binary path | `/usr/bin/pngquant` |

---

This configuration documentation provides comprehensive guidance for setting up, configuring, and deploying OroCRM across different environments. For environment-specific configurations, refer to the respective configuration files and adjust parameters according to your infrastructure requirements.