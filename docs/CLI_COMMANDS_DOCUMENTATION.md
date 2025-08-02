# CLI Commands and Console Utilities Documentation

## Table of Contents
- [Overview](#overview)
- [Installation Commands](#installation-commands)
- [Platform Management](#platform-management)
- [Database Commands](#database-commands)
- [Cache Management](#cache-management)
- [Asset Management](#asset-management)
- [Translation Commands](#translation-commands)
- [Message Queue Commands](#message-queue-commands)
- [Search Commands](#search-commands)
- [User Management](#user-management)
- [Email Commands](#email-commands)
- [Cron and Scheduled Tasks](#cron-and-scheduled-tasks)
- [Import/Export Commands](#import-export-commands)
- [Development Commands](#development-commands)
- [Maintenance Commands](#maintenance-commands)

## Overview

OroCRM provides a comprehensive set of console commands for installation, maintenance, development, and administration tasks. All commands are executed through the Symfony console application using the `bin/console` script.

### Command Structure

```bash
# Basic command structure
bin/console [command] [arguments] [options]

# Common options
--env=prod          # Set environment (prod, dev, test)
--no-debug          # Disable debug mode
--no-interaction    # Run in non-interactive mode
--quiet             # Suppress output
--verbose           # Increase verbosity
```

### Getting Help

```bash
# List all available commands
bin/console list

# Get help for a specific command
bin/console help [command]

# Get detailed help with examples
bin/console [command] --help
```

## Installation Commands

### Initial Installation

```bash
# Install OroCRM from scratch
bin/console oro:install
```

**Options:**
- `--application-url=URL`: Application URL
- `--organization-name=NAME`: Organization name
- `--user-name=NAME`: Admin username
- `--user-email=EMAIL`: Admin email
- `--user-firstname=NAME`: Admin first name
- `--user-lastname=NAME`: Admin last name
- `--user-password=PASSWORD`: Admin password
- `--sample-data=y|n`: Load sample data
- `--env=ENVIRONMENT`: Environment to use
- `--timeout=SECONDS`: Process timeout

**Example:**
```bash
bin/console oro:install \
    --application-url="https://crm.example.com" \
    --organization-name="Example Corp" \
    --user-name="admin" \
    --user-email="admin@example.com" \
    --user-firstname="John" \
    --user-lastname="Doe" \
    --user-password="admin123" \
    --sample-data=y \
    --env=prod \
    --timeout=3600
```

### Check Requirements

```bash
# Check system requirements
bin/console oro:check-requirements

# Check requirements for specific environment
bin/console oro:check-requirements --env=prod
```

## Platform Management

### Platform Update

```bash
# Update platform (dry run)
bin/console oro:platform:update --dry-run

# Update platform with force
bin/console oro:platform:update --force

# Update with specific timeout
bin/console oro:platform:update --timeout=3600

# Skip search reindexation
bin/console oro:platform:update --skip-search-reindexation
```

**Example Update Workflow:**
```bash
# 1. Check what will be updated
bin/console oro:platform:update --dry-run --env=prod

# 2. Put application in maintenance mode
bin/console oro:maintenance:lock --env=prod

# 3. Perform the update
bin/console oro:platform:update --force --env=prod

# 4. Clear cache
bin/console cache:clear --env=prod

# 5. Remove maintenance mode
bin/console oro:maintenance:unlock --env=prod
```

### Entity Management

```bash
# Update entity configuration
bin/console oro:entity-config:update

# Update entity extend configuration
bin/console oro:entity-extend:update

# Warm up entity extend cache
bin/console oro:entity-extend:cache:warmup

# Clear entity extend cache
bin/console oro:entity-extend:cache:clear
```

## Database Commands

### Schema Management

```bash
# Update database schema
bin/console doctrine:schema:update --force

# Check schema status
bin/console doctrine:schema:validate

# Generate schema diff
bin/console doctrine:schema:update --dump-sql
```

### Migrations

```bash
# List migrations
bin/console doctrine:migrations:status

# Execute migrations
bin/console doctrine:migrations:migrate

# Execute specific migration
bin/console doctrine:migrations:execute 20240101120000

# Generate migration
bin/console doctrine:migrations:generate

# Rollback migration
bin/console doctrine:migrations:execute 20240101120000 --down
```

### Data Fixtures

```bash
# Load data fixtures
bin/console oro:migration:data:load

# Load fixtures for specific bundle
bin/console oro:migration:data:load --bundles=OroContactBundle

# Exclude fixtures
bin/console oro:migration:data:load --exclude=demo_data
```

### Database Backup and Restore

```bash
# Create database backup
bin/console oro:backup:create

# List available backups
bin/console oro:backup:list

# Restore from backup
bin/console oro:backup:restore backup_name.sql
```

## Cache Management

### Cache Operations

```bash
# Clear cache
bin/console cache:clear

# Clear cache for specific environment
bin/console cache:clear --env=prod

# Warm up cache
bin/console cache:warmup

# Clear specific cache pools
bin/console cache:pool:clear cache.system
bin/console cache:pool:clear doctrine.result_cache_pool
```

### Application Cache

```bash
# Clear application cache
bin/console oro:cache:clear

# Clear translation cache
bin/console oro:translation:rebuild-cache

# Clear API cache
bin/console oro:api:cache:clear

# Clear API documentation cache
bin/console oro:api:doc:cache:clear
```

## Asset Management

### Asset Installation

```bash
# Install assets
bin/console oro:assets:install

# Install assets with symlinks
bin/console oro:assets:install --symlink

# Build assets
bin/console oro:assets:build

# Build assets for production
bin/console oro:assets:build --env=prod
```

### Webpack and Frontend

```bash
# Build frontend assets
npm run build

# Build for production
npm run build-prod

# Watch for changes
npm run watch

# Check webpack build
bin/console oro:assets:build --watch
```

## Translation Commands

### Translation Management

```bash
# Update translations
bin/console oro:translation:update

# Update for specific locales
bin/console oro:translation:update --locales=en,fr,de

# Load translations
bin/console oro:translation:load

# Dump translations
bin/console oro:translation:dump

# Pack translations
bin/console oro:translation:pack

# Rebuild translation cache
bin/console oro:translation:rebuild-cache
```

**Example Translation Workflow:**
```bash
# 1. Update translation files
bin/console oro:translation:update --all

# 2. Load translations into database
bin/console oro:translation:load

# 3. Dump translations for frontend
bin/console oro:translation:dump

# 4. Rebuild cache
bin/console oro:translation:rebuild-cache
```

## Message Queue Commands

### Queue Management

```bash
# Consume messages
bin/console oro:message-queue:consume

# Consume with specific memory limit
bin/console oro:message-queue:consume --memory-limit=512

# Consume for specific time
bin/console oro:message-queue:consume --time-limit=3600

# Consume specific queues
bin/console oro:message-queue:consume --queue=oro.default
```

### Queue Monitoring

```bash
# Show queue status
bin/console oro:message-queue:status

# List failed jobs
bin/console oro:message-queue:failed

# Requeue failed jobs
bin/console oro:message-queue:requeue

# Clear queue
bin/console oro:message-queue:clear
```

**Production Queue Setup:**
```bash
# Run multiple consumers
bin/console oro:message-queue:consume --env=prod --no-debug &
bin/console oro:message-queue:consume --env=prod --no-debug &
bin/console oro:message-queue:consume --env=prod --no-debug &
bin/console oro:message-queue:consume --env=prod --no-debug &
```

## Search Commands

### Search Index Management

```bash
# Reindex search
bin/console oro:search:reindex

# Reindex specific entity
bin/console oro:search:reindex --class="Oro\Bundle\ContactBundle\Entity\Contact"

# Index specific entity ID
bin/console oro:search:index --class="Oro\Bundle\ContactBundle\Entity\Contact" --identifiers=1,2,3
```

### Elasticsearch Commands

```bash
# Create search index
bin/console oro:elastic-search:create-index

# Update mapping
bin/console oro:elastic-search:update-mapping

# Check index status
bin/console oro:elastic-search:status

# Reset search index
bin/console oro:search:reindex --env=prod
```

## User Management

### User Operations

```bash
# Create user
bin/console oro:user:create

# Update user
bin/console oro:user:update username

# Delete user
bin/console oro:user:delete username

# Change user password
bin/console oro:user:password username
```

**Example User Creation:**
```bash
bin/console oro:user:create \
    --user-name="john.doe" \
    --user-email="john.doe@example.com" \
    --user-firstname="John" \
    --user-lastname="Doe" \
    --user-password="password123" \
    --user-role="ROLE_ADMINISTRATOR"
```

### Role Management

```bash
# List roles
bin/console oro:role:list

# Create role
bin/console oro:role:create "ROLE_SALES_MANAGER"

# Update role permissions
bin/console oro:role:update "ROLE_SALES_MANAGER"
```

## Email Commands

### Email Processing

```bash
# Process email queue
bin/console oro:email:process

# Sync emails from IMAP
bin/console oro:imap:sync

# Clear email cache
bin/console oro:email:cache:clear

# Update email associations
bin/console oro:email:update-associations
```

### Email Templates

```bash
# Compile email templates
bin/console oro:email:template:compile

# Render email template
bin/console oro:email:template:render template_name
```

## Cron and Scheduled Tasks

### Cron Management

```bash
# Run scheduled commands
bin/console oro:cron

# List scheduled commands
bin/console oro:cron:list

# Run specific command
bin/console oro:cron:run command_name

# Check cron status
bin/console oro:cron:status
```

### Background Jobs

```bash
# Process job queue
bin/console jms:job-queue:run

# Show job statistics
bin/console jms:job-queue:statistics

# Clean up job history
bin/console jms:job-queue:clean-up
```

**Cron Configuration:**
```bash
# /etc/cron.d/oro-crm
*/1 * * * * www-data /var/www/oro/bin/console oro:cron --env=prod > /dev/null
```

## Import/Export Commands

### Data Import

```bash
# Import data
bin/console oro:import:file import_file.csv --processor=contact_import

# Validate import file
bin/console oro:import:validate import_file.csv --processor=contact_import

# List available processors
bin/console oro:import:list-processors
```

### Data Export

```bash
# Export data
bin/console oro:export --processor=contact_export --output=contacts.csv

# Export with filters
bin/console oro:export --processor=contact_export --filter='{"email": "@example.com"}'
```

**Example Import Workflow:**
```bash
# 1. Validate import file
bin/console oro:import:validate contacts.csv --processor=contact_import

# 2. Import data
bin/console oro:import:file contacts.csv --processor=contact_import

# 3. Check import results
bin/console oro:import:status
```

## Development Commands

### Code Generation

```bash
# Generate bundle
bin/console oro:generate:bundle

# Generate entity
bin/console oro:generate:entity

# Generate CRUD
bin/console oro:generate:crud
```

### Debug Commands

```bash
# Debug routes
bin/console debug:router

# Debug specific route
bin/console debug:router oro_contact_view

# Debug services
bin/console debug:container

# Debug specific service
bin/console debug:container oro_contact.service.contact

# Debug events
bin/console debug:event-dispatcher

# Debug configuration
bin/console debug:config
```

### Testing Commands

```bash
# Run PHPUnit tests
bin/console phpunit

# Run Behat tests
bin/console behat

# Run specific test suite
bin/console phpunit --testsuite=unit

# Generate test fixtures
bin/console oro:test:schema:create
```

## Maintenance Commands

### Maintenance Mode

```bash
# Enable maintenance mode
bin/console oro:maintenance:lock

# Disable maintenance mode
bin/console oro:maintenance:unlock

# Check maintenance status
bin/console oro:maintenance:status

# Send maintenance notification
bin/console oro:maintenance-notification --message="Maintenance start"
```

### System Monitoring

```bash
# Check system health
bin/console monitor:health

# Check specific monitor
bin/console monitor:health doctrine_dbal
bin/console monitor:health elasticsearch
bin/console monitor:health redis_cache

# Run all health checks
bin/console monitor:health --all
```

### Cleanup Commands

```bash
# Clean up temporary files
bin/console oro:cleanup:temp-files

# Clean up old logs
bin/console oro:cleanup:logs --days=30

# Clean up email attachments
bin/console oro:cleanup:email-attachments

# Clean up tracking data
bin/console oro:cleanup:tracking-data
```

## Command Combinations and Workflows

### Complete Deployment Workflow

```bash
#!/bin/bash
# deployment-workflow.sh

# 1. Enable maintenance mode
bin/console oro:maintenance:lock --env=prod

# 2. Update platform
bin/console oro:platform:update --force --env=prod --timeout=3600

# 3. Clear and rebuild cache
bin/console cache:clear --env=prod
bin/console cache:warmup --env=prod

# 4. Update translations
bin/console oro:translation:load --env=prod

# 5. Rebuild search index
bin/console oro:search:reindex --env=prod

# 6. Process message queue
bin/console oro:message-queue:consume --time-limit=60 --env=prod

# 7. Disable maintenance mode
bin/console oro:maintenance:unlock --env=prod

echo "Deployment completed successfully"
```

### Daily Maintenance Script

```bash
#!/bin/bash
# daily-maintenance.sh

# Clean up temporary files
bin/console oro:cleanup:temp-files --env=prod

# Process email queue
bin/console oro:email:process --env=prod

# Update search index for recent changes
bin/console oro:search:reindex --scheduled --env=prod

# Generate reports
bin/console oro:report:generate --env=prod

# Clean up old audit logs
bin/console oro:cleanup:audit-logs --days=90 --env=prod

echo "Daily maintenance completed"
```

### Development Setup Script

```bash
#!/bin/bash
# dev-setup.sh

# Install with sample data
bin/console oro:install --sample-data=y --env=dev

# Load development fixtures
bin/console oro:migration:data:load --fixtures-type=demo --env=dev

# Build assets for development
bin/console oro:assets:build --env=dev

# Warm up cache
bin/console cache:warmup --env=dev

echo "Development environment ready"
```

## Error Handling and Troubleshooting

### Common Issues and Solutions

**Memory Issues:**
```bash
# Increase memory limit for specific commands
php -d memory_limit=2G bin/console oro:platform:update --env=prod
```

**Lock Issues:**
```bash
# Clear cache lock files
rm -rf var/cache/*/lock_*

# Reset maintenance mode
bin/console oro:maintenance:unlock --force
```

**Database Connection Issues:**
```bash
# Test database connection
bin/console doctrine:database:create --if-not-exists
bin/console doctrine:schema:validate
```

### Performance Monitoring

```bash
# Profile command execution
bin/console --profile oro:search:reindex

# Monitor memory usage
bin/console --memory-limit=1G oro:platform:update

# Verbose output for debugging
bin/console --verbose oro:platform:update
```

---

This CLI documentation provides comprehensive coverage of all available console commands in OroCRM. For the most up-to-date list of commands and options, always refer to `bin/console list` and `bin/console help [command]`.