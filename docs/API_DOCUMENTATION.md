# OroCRM API Documentation

## Table of Contents
- [Overview](#overview)
- [Authentication](#authentication)
- [Base URLs](#base-urls)
- [Common Headers](#common-headers)
- [Data Models](#data-models)
- [API Endpoints](#api-endpoints)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [Examples](#examples)
- [SDKs and Tools](#sdks-and-tools)

## Overview

OroCRM provides a comprehensive REST API that allows you to integrate with external systems, automate business processes, and build custom applications. The API follows REST principles and returns JSON responses.

### Key Features
- RESTful architecture
- JSON data format
- OAuth2 authentication
- Comprehensive CRUD operations
- Batch operations support
- Advanced filtering and sorting
- Real-time webhooks
- Rate limiting protection

## Authentication

OroCRM API uses OAuth2 for authentication. You need to obtain an access token before making API requests.

### OAuth2 Flow

1. **Register your application** in OroCRM admin panel
2. **Obtain authorization code** using the authorization endpoint
3. **Exchange code for access token** using the token endpoint
4. **Use access token** in subsequent API requests

### Endpoints

```
Authorization URL: /oauth/v2/auth
Token URL: /oauth/v2/token
```

### Getting an Access Token

```bash
# Step 1: Get authorization code (redirect user to this URL)
GET /oauth/v2/auth?response_type=code&client_id=YOUR_CLIENT_ID&redirect_uri=YOUR_REDIRECT_URI&scope=user_email

# Step 2: Exchange code for token
POST /oauth/v2/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET&
code=AUTHORIZATION_CODE&
redirect_uri=YOUR_REDIRECT_URI
```

### Using Access Token

Include the access token in the Authorization header:

```bash
Authorization: Bearer YOUR_ACCESS_TOKEN
```

## Base URLs

- **Production**: `https://your-oro-instance.com/api/rest/latest/`
- **Staging**: `https://staging.your-oro-instance.com/api/rest/latest/`
- **Development**: `http://localhost/api/rest/latest/`

## Common Headers

All API requests should include these headers:

```http
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

## Data Models

### Contact

```json
{
  "data": {
    "type": "contacts",
    "id": "1",
    "attributes": {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "phone": "+1-234-567-8900",
      "jobTitle": "Sales Manager",
      "description": "Key contact for enterprise sales",
      "birthDate": "1985-06-15",
      "gender": "male",
      "source": "website",
      "createdAt": "2024-01-15T10:30:00Z",
      "updatedAt": "2024-01-15T10:30:00Z"
    },
    "relationships": {
      "accounts": {
        "data": [
          {"type": "accounts", "id": "5"}
        ]
      },
      "opportunities": {
        "data": [
          {"type": "opportunities", "id": "12"}
        ]
      }
    }
  }
}
```

### Account

```json
{
  "data": {
    "type": "accounts",
    "id": "5",
    "attributes": {
      "name": "Acme Corporation",
      "description": "Leading software company",
      "website": "https://www.acme.com",
      "industry": "Technology",
      "employees": 500,
      "ownership": "Private",
      "revenue": 50000000,
      "billingAddress": {
        "street": "123 Main St",
        "city": "New York",
        "state": "NY",
        "country": "US",
        "postalCode": "10001"
      },
      "createdAt": "2024-01-10T08:00:00Z",
      "updatedAt": "2024-01-15T14:20:00Z"
    },
    "relationships": {
      "contacts": {
        "data": [
          {"type": "contacts", "id": "1"},
          {"type": "contacts", "id": "2"}
        ]
      },
      "opportunities": {
        "data": [
          {"type": "opportunities", "id": "12"}
        ]
      }
    }
  }
}
```

### Opportunity

```json
{
  "data": {
    "type": "opportunities",
    "id": "12",
    "attributes": {
      "name": "Q1 Software License Deal",
      "description": "Annual software license renewal",
      "budgetAmount": 100000,
      "budgetAmountCurrency": "USD",
      "probability": 75,
      "status": "in_progress",
      "closeDate": "2024-03-31T23:59:59Z",
      "closeReason": null,
      "createdAt": "2024-01-15T09:00:00Z",
      "updatedAt": "2024-01-20T16:45:00Z"
    },
    "relationships": {
      "account": {
        "data": {"type": "accounts", "id": "5"}
      },
      "contact": {
        "data": {"type": "contacts", "id": "1"}
      },
      "owner": {
        "data": {"type": "users", "id": "3"}
      }
    }
  }
}
```

### Lead

```json
{
  "data": {
    "type": "leads",
    "id": "8",
    "attributes": {
      "name": "Jane Smith",
      "firstName": "Jane",
      "lastName": "Smith",
      "email": "jane.smith@example.com",
      "phone": "+1-555-123-4567",
      "companyName": "Tech Innovations Inc",
      "jobTitle": "IT Director",
      "website": "https://www.techinnovations.com",
      "source": "webform",
      "status": "new",
      "notes": "Interested in enterprise solution",
      "createdAt": "2024-01-22T11:15:00Z",
      "updatedAt": "2024-01-22T11:15:00Z"
    },
    "relationships": {
      "owner": {
        "data": {"type": "users", "id": "4"}
      }
    }
  }
}
```

## API Endpoints

### Contacts

#### List Contacts
```http
GET /api/rest/latest/contacts
```

**Query Parameters:**
- `page[number]`: Page number (default: 1)
- `page[size]`: Items per page (default: 10, max: 100)
- `filter[firstName]`: Filter by first name
- `filter[email]`: Filter by email
- `sort`: Sort field (firstName, lastName, email, createdAt)

**Example Request:**
```bash
curl -X GET "https://your-oro-instance.com/api/rest/latest/contacts?page[number]=1&page[size]=20&filter[email]=@example.com&sort=lastName" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/vnd.api+json"
```

#### Get Contact
```http
GET /api/rest/latest/contacts/{id}
```

#### Create Contact
```http
POST /api/rest/latest/contacts
```

**Example Request:**
```bash
curl -X POST "https://your-oro-instance.com/api/rest/latest/contacts" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/vnd.api+json" \
  -d '{
    "data": {
      "type": "contacts",
      "attributes": {
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "phone": "+1-234-567-8900"
      }
    }
  }'
```

#### Update Contact
```http
PATCH /api/rest/latest/contacts/{id}
```

#### Delete Contact
```http
DELETE /api/rest/latest/contacts/{id}
```

### Accounts

#### List Accounts
```http
GET /api/rest/latest/accounts
```

#### Get Account
```http
GET /api/rest/latest/accounts/{id}
```

#### Create Account
```http
POST /api/rest/latest/accounts
```

#### Update Account
```http
PATCH /api/rest/latest/accounts/{id}
```

#### Delete Account
```http
DELETE /api/rest/latest/accounts/{id}
```

### Opportunities

#### List Opportunities
```http
GET /api/rest/latest/opportunities
```

#### Get Opportunity
```http
GET /api/rest/latest/opportunities/{id}
```

#### Create Opportunity
```http
POST /api/rest/latest/opportunities
```

#### Update Opportunity
```http
PATCH /api/rest/latest/opportunities/{id}
```

#### Delete Opportunity
```http
DELETE /api/rest/latest/opportunities/{id}
```

### Leads

#### List Leads
```http
GET /api/rest/latest/leads
```

#### Get Lead
```http
GET /api/rest/latest/leads/{id}
```

#### Create Lead
```http
POST /api/rest/latest/leads
```

#### Convert Lead
```http
POST /api/rest/latest/leads/{id}/convert
```

**Example Request:**
```bash
curl -X POST "https://your-oro-instance.com/api/rest/latest/leads/8/convert" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/vnd.api+json" \
  -d '{
    "data": {
      "attributes": {
        "account": {
          "name": "Tech Innovations Inc"
        },
        "opportunity": {
          "name": "Enterprise Solution Deal",
          "budgetAmount": 50000
        }
      }
    }
  }'
```

### Users

#### List Users
```http
GET /api/rest/latest/users
```

#### Get Current User
```http
GET /api/rest/latest/users/current
```

### Custom Fields

#### List Entity Fields
```http
GET /api/rest/latest/metadata/entities/{entityType}
```

## Error Handling

The API uses standard HTTP status codes and returns detailed error information in JSON format.

### Error Response Format

```json
{
  "errors": [
    {
      "status": "400",
      "code": "validation_error",
      "title": "Validation Error",
      "detail": "The email field is required",
      "source": {
        "pointer": "/data/attributes/email"
      }
    }
  ]
}
```

### Common HTTP Status Codes

- `200 OK`: Request successful
- `201 Created`: Resource created successfully
- `204 No Content`: Request successful, no content returned
- `400 Bad Request`: Invalid request data
- `401 Unauthorized`: Authentication required
- `403 Forbidden`: Access denied
- `404 Not Found`: Resource not found
- `422 Unprocessable Entity`: Validation errors
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Server error

## Rate Limiting

The API implements rate limiting to ensure fair usage:

- **Rate Limit**: 1000 requests per hour per access token
- **Burst Limit**: 100 requests per minute

Rate limit information is included in response headers:

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 875
X-RateLimit-Reset: 1640995200
```

## Examples

### Complete Lead-to-Opportunity Workflow

```javascript
// 1. Create a lead
const leadResponse = await fetch('/api/rest/latest/leads', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer ' + accessToken,
    'Content-Type': 'application/vnd.api+json'
  },
  body: JSON.stringify({
    data: {
      type: 'leads',
      attributes: {
        firstName: 'Sarah',
        lastName: 'Johnson',
        email: 'sarah.johnson@techcorp.com',
        companyName: 'TechCorp Solutions',
        source: 'website'
      }
    }
  })
});

const lead = await leadResponse.json();
const leadId = lead.data.id;

// 2. Qualify and convert the lead
const conversionResponse = await fetch(`/api/rest/latest/leads/${leadId}/convert`, {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer ' + accessToken,
    'Content-Type': 'application/vnd.api+json'
  },
  body: JSON.stringify({
    data: {
      attributes: {
        account: {
          name: 'TechCorp Solutions',
          website: 'https://www.techcorp.com'
        },
        opportunity: {
          name: 'TechCorp Enterprise Deal',
          budgetAmount: 75000,
          closeDate: '2024-06-30T23:59:59Z'
        }
      }
    }
  })
});

const conversion = await conversionResponse.json();
console.log('Lead converted successfully:', conversion);
```

### Bulk Operations

```javascript
// Create multiple contacts
const contactsData = [
  {
    type: 'contacts',
    attributes: {
      firstName: 'Alice',
      lastName: 'Brown',
      email: 'alice.brown@example.com'
    }
  },
  {
    type: 'contacts',
    attributes: {
      firstName: 'Bob',
      lastName: 'Wilson',
      email: 'bob.wilson@example.com'
    }
  }
];

const bulkResponse = await fetch('/api/rest/latest/contacts/batch', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer ' + accessToken,
    'Content-Type': 'application/vnd.api+json'
  },
  body: JSON.stringify({
    data: contactsData
  })
});
```

## SDKs and Tools

### Official SDKs
- **PHP SDK**: `composer require oro/api-client`
- **JavaScript SDK**: `npm install @oro/api-client`
- **Python SDK**: `pip install oro-api-client`

### Postman Collection
Download the official Postman collection: [OroCRM API Collection](https://your-oro-instance.com/api/docs/postman)

### OpenAPI Specification
Access the OpenAPI 3.0 specification: [API Schema](https://your-oro-instance.com/api/docs/openapi.json)

### API Explorer
Interactive API documentation: [API Explorer](https://your-oro-instance.com/api/docs/)

---

## Getting Started Checklist

1. ✅ Register your application in OroCRM
2. ✅ Obtain OAuth2 credentials
3. ✅ Implement authentication flow
4. ✅ Test basic CRUD operations
5. ✅ Implement error handling
6. ✅ Set up rate limiting monitoring
7. ✅ Configure webhooks (if needed)
8. ✅ Review security best practices

For additional support, contact our API support team at api-support@oro.com or visit our [Developer Portal](https://developer.oro.com).