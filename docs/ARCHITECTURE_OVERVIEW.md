# OroCRM Architecture Overview and Development Guide

## Table of Contents
- [System Architecture](#system-architecture)
- [Application Layers](#application-layers)
- [Design Patterns](#design-patterns)
- [Bundle Architecture](#bundle-architecture)
- [Data Flow](#data-flow)
- [Security Architecture](#security-architecture)
- [Performance Considerations](#performance-considerations)
- [Scalability](#scalability)
- [Development Guidelines](#development-guidelines)
- [Testing Strategy](#testing-strategy)
- [Integration Points](#integration-points)
- [Deployment Architecture](#deployment-architecture)

## System Architecture

OroCRM follows a modular, service-oriented architecture built on the Symfony framework. The system is designed for scalability, maintainability, and extensibility.

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Load Balancer                            │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                    Web Servers (Nginx)                         │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                Application Servers (PHP-FPM)                   │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐   │
│  │   Web Layer     │ │  API Layer      │ │  Worker Layer   │   │
│  │                 │ │                 │ │                 │   │
│  │ • Controllers   │ │ • REST API      │ │ • Queue Workers │   │
│  │ • Views         │ │ • GraphQL       │ │ • Cron Jobs     │   │
│  │ • Forms         │ │ • Authentication│ │ • Background    │   │
│  │ • JavaScript    │ │ • Serialization │ │   Tasks         │   │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘   │
│                                                                 │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐   │
│  │ Business Layer  │ │ Persistence     │ │ Infrastructure  │   │
│  │                 │ │ Layer           │ │ Layer           │   │
│  │ • Services      │ │ • Entities      │ │ • Cache         │   │
│  │ • Workflows     │ │ • Repositories  │ │ • Search        │   │
│  │ • Event System  │ │ • Migrations    │ │ • Message Queue │   │
│  │ • Business      │ │ • Data Access   │ │ • Email         │   │
│  │   Logic         │ │   Objects       │ │ • File Storage  │   │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                    External Services                           │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐   │
│  │    Database     │ │     Cache       │ │  Search Engine  │   │
│  │  (PostgreSQL)   │ │    (Redis)      │ │ (Elasticsearch) │   │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘   │
│                                                                 │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐   │
│  │ Message Queue   │ │  File Storage   │ │  Email Service  │   │
│  │  (RabbitMQ)     │ │     (S3)        │ │     (SMTP)      │   │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Core Components

1. **Symfony Framework**: Foundation providing dependency injection, routing, templating
2. **Doctrine ORM**: Object-relational mapping and database abstraction
3. **Twig Templates**: Template engine for rendering views
4. **Backbone.js**: Frontend MVC framework
5. **RequireJS**: JavaScript module loader
6. **Bootstrap**: UI framework and components

## Application Layers

### 1. Presentation Layer

**Responsibilities:**
- User interface rendering
- HTTP request/response handling
- Form processing
- JavaScript components
- REST API endpoints

**Components:**
```php
// Controllers
class ContactController extends Controller
{
    #[Route('/contact/{id}', name: 'oro_contact_view')]
    public function viewAction(Contact $contact): Response
    {
        return $this->render('@OroContact/Contact/view.html.twig', [
            'entity' => $contact
        ]);
    }
}

// API Controllers
class ContactApiController extends RestController
{
    #[Rest\Get('/api/rest/contacts/{id}')]
    public function getAction(int $id): Response
    {
        $contact = $this->getManager()->find($id);
        return $this->handleView($this->view($contact));
    }
}
```

### 2. Application Layer

**Responsibilities:**
- Business logic orchestration
- Service coordination
- Transaction management
- Event dispatching

**Components:**
```php
// Application Services
class ContactService
{
    public function createContact(CreateContactCommand $command): Contact
    {
        $this->eventDispatcher->dispatch(
            new ContactEvent($contact),
            ContactEvents::BEFORE_CREATE
        );
        
        $contact = $this->contactFactory->create($command);
        $this->entityManager->persist($contact);
        $this->entityManager->flush();
        
        $this->eventDispatcher->dispatch(
            new ContactEvent($contact),
            ContactEvents::AFTER_CREATE
        );
        
        return $contact;
    }
}
```

### 3. Domain Layer

**Responsibilities:**
- Core business logic
- Domain entities
- Business rules
- Domain events

**Components:**
```php
// Domain Entities
class Contact
{
    private ContactId $id;
    private Name $name;
    private Email $email;
    private ContactStatus $status;
    
    public function changeEmail(Email $newEmail): void
    {
        if ($this->email->equals($newEmail)) {
            return;
        }
        
        $this->email = $newEmail;
        $this->recordDomainEvent(
            new ContactEmailChanged($this->id, $newEmail)
        );
    }
}

// Value Objects
class Email
{
    private string $value;
    
    public function __construct(string $email)
    {
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidEmailException($email);
        }
        
        $this->value = $email;
    }
}
```

### 4. Infrastructure Layer

**Responsibilities:**
- External service integration
- Data persistence
- Message queuing
- Caching
- Search indexing

**Components:**
```php
// Repositories
class DoctrineContactRepository implements ContactRepositoryInterface
{
    public function findByEmail(Email $email): ?Contact
    {
        return $this->createQueryBuilder('c')
            ->where('c.email = :email')
            ->setParameter('email', $email->getValue())
            ->getQuery()
            ->getOneOrNullResult();
    }
}

// Message Handlers
class ContactCreatedHandler
{
    public function handle(ContactCreatedMessage $message): void
    {
        $this->searchIndexer->index($message->getContactId());
        $this->emailService->sendWelcomeEmail($message->getContactId());
    }
}
```

## Design Patterns

### 1. Repository Pattern

```php
interface ContactRepositoryInterface
{
    public function find(ContactId $id): ?Contact;
    public function save(Contact $contact): void;
    public function findByEmail(Email $email): ?Contact;
}

class DoctrineContactRepository implements ContactRepositoryInterface
{
    // Implementation using Doctrine ORM
}
```

### 2. Factory Pattern

```php
class ContactFactory
{
    public function create(CreateContactCommand $command): Contact
    {
        return new Contact(
            ContactId::generate(),
            new Name($command->getFirstName(), $command->getLastName()),
            new Email($command->getEmail())
        );
    }
}
```

### 3. Command Pattern

```php
class CreateContactCommand
{
    private string $firstName;
    private string $lastName;
    private string $email;
    
    // Constructor and getters
}

class CreateContactHandler
{
    public function handle(CreateContactCommand $command): Contact
    {
        // Business logic implementation
    }
}
```

### 4. Event-Driven Architecture

```php
class ContactEvents
{
    const BEFORE_CREATE = 'oro_contact.before_create';
    const AFTER_CREATE = 'oro_contact.after_create';
    const BEFORE_UPDATE = 'oro_contact.before_update';
    const AFTER_UPDATE = 'oro_contact.after_update';
}

class ContactEventListener
{
    public function onContactCreated(ContactEvent $event): void
    {
        $this->auditLogger->log('contact_created', $event->getContact());
    }
}
```

### 5. Strategy Pattern

```php
interface ImportStrategyInterface
{
    public function import(array $data): ImportResult;
    public function supports(string $format): bool;
}

class CsvImportStrategy implements ImportStrategyInterface
{
    public function import(array $data): ImportResult
    {
        // CSV import implementation
    }
    
    public function supports(string $format): bool
    {
        return $format === 'csv';
    }
}
```

## Bundle Architecture

OroCRM uses a bundle-based architecture where functionality is organized into cohesive modules.

### Bundle Structure

```
src/Oro/Bundle/ContactBundle/
├── Command/                    # Console commands
├── Controller/                 # Web and API controllers
├── DependencyInjection/        # Service configuration
├── Entity/                     # Doctrine entities
├── Event/                      # Domain events
├── EventListener/              # Event listeners
├── Form/                       # Form types
├── ImportExport/               # Import/export processors
├── Migrations/                 # Database migrations
├── Repository/                 # Entity repositories
├── Resources/
│   ├── config/                 # Configuration files
│   ├── public/                 # JavaScript and CSS
│   ├── translations/           # Translation files
│   └── views/                  # Twig templates
├── Security/                   # Security voters and providers
├── Service/                    # Business services
├── Tests/                      # Unit and functional tests
├── Workflow/                   # Workflow definitions
└── OroContactBundle.php        # Bundle class
```

### Bundle Dependencies

```php
// OroContactBundle.php
class OroContactBundle extends Bundle
{
    public function build(ContainerBuilder $container): void
    {
        parent::build($container);
        
        $container->addCompilerPass(new ContactImportCompilerPass());
    }
    
    public function getDependencies(): array
    {
        return [
            'OroUIBundle',
            'OroEntityBundle',
            'OroSecurityBundle',
            'OroDataGridBundle'
        ];
    }
}
```

## Data Flow

### Request Flow

```
HTTP Request
     │
     ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Routing   │───▶│ Controller  │───▶│   Service   │
└─────────────┘    └─────────────┘    └─────────────┘
                           │                   │
                           ▼                   ▼
                   ┌─────────────┐    ┌─────────────┐
                   │  Template   │    │ Repository  │
                   └─────────────┘    └─────────────┘
                           │                   │
                           ▼                   ▼
                   ┌─────────────┐    ┌─────────────┐
                   │  Response   │    │  Database   │
                   └─────────────┘    └─────────────┘
```

### Event Flow

```
Domain Event
     │
     ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│Event        │───▶│Event        │───▶│Message      │
│Dispatcher   │    │Listener     │    │Queue        │
└─────────────┘    └─────────────┘    └─────────────┘
                                              │
                                              ▼
                                      ┌─────────────┐
                                      │Background   │
                                      │Processor    │
                                      └─────────────┘
```

### API Request Flow

```
API Request
     │
     ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│OAuth2       │───▶│API          │───▶│Serializer   │
│Authenticator│    │Controller   │    │             │
└─────────────┘    └─────────────┘    └─────────────┘
                           │                   │
                           ▼                   ▼
                   ┌─────────────┐    ┌─────────────┐
                   │JSON         │    │Entity       │
                   │Response     │    │Manager      │
                   └─────────────┘    └─────────────┘
```

## Security Architecture

### Authentication Flow

```php
// Security configuration
security:
    providers:
        oro_user:
            id: oro_user.security.provider
    
    firewalls:
        api:
            pattern: ^/api/rest/.*
            stateless: true
            oauth2: true
        
        main:
            pattern: ^/
            form_login:
                login_path: oro_user_security_login
                check_path: oro_user_security_check
```

### Authorization

```php
// ACL Voter
class ContactVoter extends Voter
{
    protected function supports(string $attribute, $subject): bool
    {
        return in_array($attribute, ['VIEW', 'EDIT', 'DELETE'])
            && $subject instanceof Contact;
    }
    
    protected function voteOnAttribute(string $attribute, $subject, TokenInterface $token): bool
    {
        $user = $token->getUser();
        
        switch ($attribute) {
            case 'VIEW':
                return $this->canView($subject, $user);
            case 'EDIT':
                return $this->canEdit($subject, $user);
            case 'DELETE':
                return $this->canDelete($subject, $user);
        }
        
        return false;
    }
}
```

### Data Security

1. **Input Validation**: Form types with constraints
2. **Output Escaping**: Twig auto-escaping
3. **SQL Injection Protection**: Doctrine ORM parameterized queries
4. **CSRF Protection**: Form tokens
5. **XSS Protection**: Content Security Policy

## Performance Considerations

### Caching Strategy

```yaml
# Cache configuration
framework:
    cache:
        pools:
            app.cache:
                adapter: cache.adapter.redis
                provider: redis://localhost:6379/1
            
            doctrine.result_cache:
                adapter: cache.adapter.redis
                provider: redis://localhost:6379/2
```

### Database Optimization

```php
// Query optimization
class ContactRepository extends ServiceEntityRepository
{
    public function findContactsWithAccounts(): array
    {
        return $this->createQueryBuilder('c')
            ->leftJoin('c.accounts', 'a')
            ->addSelect('a')
            ->getQuery()
            ->useResultCache(true, 3600)
            ->getResult();
    }
}
```

### Asset Optimization

```javascript
// Webpack configuration
module.exports = {
    optimization: {
        splitChunks: {
            chunks: 'all',
            cacheGroups: {
                vendor: {
                    test: /[\\/]node_modules[\\/]/,
                    name: 'vendors',
                    chunks: 'all'
                }
            }
        }
    }
};
```

## Scalability

### Horizontal Scaling

1. **Load Balancing**: Multiple application servers
2. **Database Scaling**: Read replicas, sharding
3. **Cache Distribution**: Redis cluster
4. **CDN**: Static asset distribution

### Vertical Scaling

1. **Memory Optimization**: PHP OPcache, APCu
2. **CPU Optimization**: Async processing
3. **I/O Optimization**: SSD storage, connection pooling

### Microservices Considerations

```php
// Service boundaries
interface ContactServiceInterface
{
    public function createContact(CreateContactCommand $command): Contact;
    public function updateContact(UpdateContactCommand $command): Contact;
    public function deleteContact(DeleteContactCommand $command): void;
}

// Event-driven communication
class ContactCreatedEvent
{
    private ContactId $contactId;
    private DateTime $occurredOn;
    
    public function __construct(ContactId $contactId)
    {
        $this->contactId = $contactId;
        $this->occurredOn = new DateTime();
    }
}
```

## Development Guidelines

### Code Standards

1. **PSR-12**: PHP coding standard
2. **Symfony Best Practices**: Framework conventions
3. **SOLID Principles**: Object-oriented design
4. **DRY**: Don't repeat yourself
5. **KISS**: Keep it simple, stupid

### File Organization

```php
<?php

namespace Oro\Bundle\ContactBundle\Service;

use Oro\Bundle\ContactBundle\Entity\Contact;
use Oro\Bundle\ContactBundle\Repository\ContactRepositoryInterface;
use Oro\Bundle\ContactBundle\Event\ContactEvent;
use Oro\Bundle\ContactBundle\Event\ContactEvents;
use Symfony\Component\EventDispatcher\EventDispatcherInterface;

/**
 * Service for managing contact operations
 * 
 * This service handles the business logic for contact creation,
 * updates, and deletion. It coordinates with repositories,
 * dispatches events, and maintains data consistency.
 */
class ContactService
{
    private ContactRepositoryInterface $contactRepository;
    private EventDispatcherInterface $eventDispatcher;
    
    public function __construct(
        ContactRepositoryInterface $contactRepository,
        EventDispatcherInterface $eventDispatcher
    ) {
        $this->contactRepository = $contactRepository;
        $this->eventDispatcher = $eventDispatcher;
    }
    
    /**
     * Creates a new contact
     * 
     * @param CreateContactCommand $command Contact creation data
     * @return Contact The created contact
     * @throws ContactCreationException If creation fails
     */
    public function createContact(CreateContactCommand $command): Contact
    {
        // Implementation
    }
}
```

### Testing Strategy

```php
// Unit Tests
class ContactServiceTest extends TestCase
{
    private ContactService $contactService;
    private ContactRepositoryInterface $contactRepository;
    private EventDispatcherInterface $eventDispatcher;
    
    protected function setUp(): void
    {
        $this->contactRepository = $this->createMock(ContactRepositoryInterface::class);
        $this->eventDispatcher = $this->createMock(EventDispatcherInterface::class);
        
        $this->contactService = new ContactService(
            $this->contactRepository,
            $this->eventDispatcher
        );
    }
    
    public function testCreateContactSuccess(): void
    {
        $command = new CreateContactCommand('John', 'Doe', 'john@example.com');
        
        $this->contactRepository
            ->expects($this->once())
            ->method('save')
            ->with($this->isInstanceOf(Contact::class));
            
        $contact = $this->contactService->createContact($command);
        
        $this->assertInstanceOf(Contact::class, $contact);
        $this->assertEquals('John', $contact->getFirstName());
    }
}

// Functional Tests
class ContactControllerTest extends WebTestCase
{
    public function testCreateContactForm(): void
    {
        $client = static::createClient();
        
        $crawler = $client->request('GET', '/contact/create');
        
        $form = $crawler->selectButton('Save')->form();
        $form['oro_contact[firstName]'] = 'John';
        $form['oro_contact[lastName]'] = 'Doe';
        $form['oro_contact[email]'] = 'john@example.com';
        
        $client->submit($form);
        
        $this->assertResponseRedirects();
        $this->assertTrue($client->getResponse()->isRedirect());
    }
}
```

## Integration Points

### External APIs

```php
// API Client
class ExternalCrmClient
{
    private HttpClientInterface $httpClient;
    
    public function syncContact(Contact $contact): void
    {
        $response = $this->httpClient->request('POST', '/api/contacts', [
            'json' => [
                'first_name' => $contact->getFirstName(),
                'last_name' => $contact->getLastName(),
                'email' => $contact->getEmail()
            ]
        ]);
        
        if ($response->getStatusCode() !== 201) {
            throw new ExternalApiException('Failed to sync contact');
        }
    }
}
```

### Message Queue Integration

```php
// Message Producer
class ContactEventProducer
{
    private MessageProducerInterface $producer;
    
    public function publishContactCreated(Contact $contact): void
    {
        $message = new ContactCreatedMessage(
            $contact->getId(),
            $contact->getEmail(),
            new DateTime()
        );
        
        $this->producer->send('contact.created', $message);
    }
}

// Message Consumer
class ContactCreatedConsumer
{
    public function process(ContactCreatedMessage $message): string
    {
        // Process the message
        $this->emailService->sendWelcomeEmail($message->getContactId());
        $this->analyticsService->trackContactCreation($message);
        
        return self::ACK;
    }
}
```

## Deployment Architecture

### Environment Strategy

```yaml
# Production Environment
environments:
  production:
    servers:
      - web-01.example.com
      - web-02.example.com
      - worker-01.example.com
    
    services:
      database:
        host: db-master.example.com
        replicas:
          - db-replica-01.example.com
          - db-replica-02.example.com
      
      cache:
        cluster:
          - redis-01.example.com:6379
          - redis-02.example.com:6379
          - redis-03.example.com:6379
      
      search:
        cluster:
          - elastic-01.example.com:9200
          - elastic-02.example.com:9200
          - elastic-03.example.com:9200
```

### CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: 8.1
      - name: Install dependencies
        run: composer install
      - name: Run tests
        run: bin/phpunit
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to servers
        run: |
          ansible-playbook deploy.yml \
            -i production \
            --extra-vars "version=${{ github.sha }}"
```

### Monitoring and Observability

```php
// Health Check Endpoint
class HealthController extends AbstractController
{
    #[Route('/health', name: 'health_check')]
    public function check(): JsonResponse
    {
        $health = [
            'status' => 'OK',
            'timestamp' => time(),
            'checks' => [
                'database' => $this->checkDatabase(),
                'cache' => $this->checkCache(),
                'search' => $this->checkSearch(),
                'queue' => $this->checkQueue()
            ]
        ];
        
        $status = array_reduce($health['checks'], function($carry, $check) {
            return $carry && $check['status'] === 'OK';
        }, true) ? 200 : 503;
        
        return new JsonResponse($health, $status);
    }
}
```

---

This architectural overview provides a comprehensive guide to understanding and developing within the OroCRM system. The architecture emphasizes modularity, scalability, and maintainability while following industry best practices and design patterns.