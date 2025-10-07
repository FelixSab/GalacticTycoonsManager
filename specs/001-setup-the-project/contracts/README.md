# API Contracts - Infrastructure Setup

**Created:** 2025-10-07  
**Phase:** Phase 1 - Design & Contracts  
**Status:** Draft

## Overview

This directory contains API contract definitions for the Galactic Tycoons Manager application. These contracts define the REST API endpoints, request/response schemas, and error handling patterns.

---

## API Versioning

**Base URL Pattern:** `/api/v1/`

**Rationale:** Explicit versioning allows non-breaking API evolution (P5: Extensibility)

**Version Support Policy:**
- **v1:** Current version, will be maintained for entire application lifecycle
- **v2:** Future versions will be introduced as `/api/v2/` without breaking v1
- **Deprecation:** Minimum 6 months notice before deprecating any version

---

## Authentication & Authorization

**MVP:** No authentication required (public API)

**Future:** JWT-based authentication when user accounts are added

```http
Authorization: Bearer {token}
```

---

## Common Response Patterns

### Success Response (200 OK)

```json
{
  "data": { /* resource or list */ },
  "metadata": {
    "timestamp": "2025-10-07T18:00:00Z",
    "version": "1.0.0"
  }
}
```

### Error Response (4xx, 5xx)

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable error message",
    "details": {
      /* optional additional context */
    }
  },
  "metadata": {
    "timestamp": "2025-10-07T18:00:00Z",
    "request_id": "uuid-here"
  }
}
```

### Paginated Response

```json
{
  "data": [ /* items */ ],
  "pagination": {
    "page": 1,
    "page_size": 50,
    "total_items": 150,
    "total_pages": 3
  },
  "metadata": {
    "timestamp": "2025-10-07T18:00:00Z"
  }
}
```

---

## Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `VALIDATION_ERROR` | Request validation failed |
| 400 | `INVALID_PARAMETER` | Invalid query parameter or path variable |
| 404 | `RESOURCE_NOT_FOUND` | Requested resource doesn't exist |
| 429 | `RATE_LIMIT_EXCEEDED` | Too many requests |
| 500 | `INTERNAL_ERROR` | Unexpected server error |
| 503 | `SERVICE_UNAVAILABLE` | Service temporarily unavailable |

---

## Rate Limiting

**Default:** 60 requests per minute per IP address

**Headers:**
```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1633024800
```

**When Exceeded:**
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Please retry after 30 seconds."
  }
}
```

---

## CORS Configuration

**Development:**
```
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

**Production:**
```
Access-Control-Allow-Origin: https://galactictycoons.app
```

---

## Content Types

**Request/Response:** `application/json` (default)

**Alternative Formats (Future):**
- CSV export: `Accept: text/csv`
- Protobuf: `Accept: application/x-protobuf`

---

## API Endpoints

See individual endpoint specifications:
- [health.md](./health.md) - Health check endpoints
- [configuration.md](./configuration.md) - Configuration management
- [future-endpoints.md](./future-endpoints.md) - Planned endpoints for upcoming features

---

## OpenAPI Specification

Full OpenAPI 3.0 specification available at:
- **Development:** http://localhost:5000/swagger
- **Staging:** https://api-staging.galactictycoons.app/swagger
- **Production:** https://api.galactictycoons.app/swagger

Generated automatically from ASP.NET Core controllers using Swashbuckle.

---

## Example Integration

### JavaScript/TypeScript (React)

```typescript
// services/api.ts
const API_BASE_URL = import.meta.env.VITE_API_URL || '/api/v1';

interface ApiResponse<T> {
  data: T;
  metadata: {
    timestamp: string;
    version: string;
  };
}

interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
  };
  metadata: {
    timestamp: string;
    request_id: string;
  };
}

export class ApiClient {
  private async request<T>(
    endpoint: string,
    options: RequestInit = {}
  ): Promise<T> {
    const response = await fetch(`${API_BASE_URL}${endpoint}`, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...options.headers,
      },
    });

    if (!response.ok) {
      const error: ApiError = await response.json();
      throw new Error(error.error.message);
    }

    const result: ApiResponse<T> = await response.json();
    return result.data;
  }

  async get<T>(endpoint: string): Promise<T> {
    return this.request<T>(endpoint, { method: 'GET' });
  }

  async post<T>(endpoint: string, body: any): Promise<T> {
    return this.request<T>(endpoint, {
      method: 'POST',
      body: JSON.stringify(body),
    });
  }

  // ... put, delete methods
}

export const api = new ApiClient();
```

### C# (.NET Client)

```csharp
using System.Net.Http.Json;

public class ApiClient
{
    private readonly HttpClient _httpClient;
    private const string ApiVersion = "v1";

    public ApiClient(HttpClient httpClient)
    {
        _httpClient = httpClient;
        _httpClient.BaseAddress = new Uri("https://api.galactictycoons.app/api/");
    }

    public async Task<T> GetAsync<T>(string endpoint)
    {
        var response = await _httpClient.GetFromJsonAsync<ApiResponse<T>>(
            $"{ApiVersion}/{endpoint}");
        
        return response?.Data ?? throw new Exception("No data received");
    }

    public record ApiResponse<T>(T Data, Metadata Metadata);
    public record Metadata(DateTime Timestamp, string Version);
}
```

---

## Testing Endpoints

### Using curl

```bash
# Health check
curl http://localhost:5000/health

# Get configuration
curl http://localhost:5000/api/v1/configuration

# With headers
curl -H "Accept: application/json" \
     -H "X-Request-ID: test-123" \
     http://localhost:5000/api/v1/configuration
```

### Using HTTPie

```bash
# Health check
http http://localhost:5000/health

# Get configuration
http http://localhost:5000/api/v1/configuration

# Post data
http POST http://localhost:5000/api/v1/configuration \
     key=test.setting \
     value=test
```

---

*These API contracts follow the Galactic Tycoons Manager Constitution v1.0.0*  
*Designed for P3 (Performance), P4 (User-Centric), and P5 (Extensibility) compliance*

