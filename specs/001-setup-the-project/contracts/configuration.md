# Configuration Endpoints

**Version:** v1  
**Base URL:** `/api/v1/configuration`

## Overview

Configuration endpoints allow runtime management of application settings without redeployment. Useful for feature flags, rate limits, and environment-specific settings.

---

## GET /api/v1/configuration

**Purpose:** Retrieve all configuration settings (non-sensitive only).

**Authentication:** None (MVP), Admin JWT (future)

**Response Time Target:** <100ms

### Request

```http
GET /api/v1/configuration HTTP/1.1
Host: localhost:5000
Accept: application/json
```

### Response (200 OK)

```json
{
  "data": [
    {
      "key": "api.rate_limit.requests_per_minute",
      "value": "60",
      "description": "API rate limit per client IP address",
      "updated_at": "2025-10-07T18:00:00Z"
    },
    {
      "key": "feature.profit_calculator.enabled",
      "value": "true",
      "description": "Enable/disable profit calculator feature",
      "updated_at": "2025-10-07T17:30:00Z"
    },
    {
      "key": "exchange.poll_interval_seconds",
      "value": "2",
      "description": "Interval for polling Galactic Tycoons Exchange API",
      "updated_at": "2025-10-07T16:00:00Z"
    }
  ],
  "metadata": {
    "timestamp": "2025-10-07T18:00:00Z",
    "version": "1.0.0",
    "total_count": 3
  }
}
```

**Notes:**
- Sensitive settings (passwords, API keys) are excluded
- Values are always returned as strings (consumers cast as needed)

---

## GET /api/v1/configuration/{key}

**Purpose:** Retrieve a single configuration setting by key.

**Authentication:** None (MVP), Admin JWT (future)

**Response Time Target:** <50ms

### Request

```http
GET /api/v1/configuration/api.rate_limit.requests_per_minute HTTP/1.1
Host: localhost:5000
```

### Response (200 OK)

```json
{
  "data": {
    "key": "api.rate_limit.requests_per_minute",
    "value": "60",
    "description": "API rate limit per client IP address",
    "created_at": "2025-10-01T10:00:00Z",
    "updated_at": "2025-10-07T18:00:00Z",
    "updated_by": "system"
  },
  "metadata": {
    "timestamp": "2025-10-07T18:00:00Z",
    "version": "1.0.0"
  }
}
```

### Response (404 Not Found)

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Configuration key 'invalid.key' not found"
  },
  "metadata": {
    "timestamp": "2025-10-07T18:00:00Z",
    "request_id": "abc-123-def"
  }
}
```

---

## PUT /api/v1/configuration/{key}

**Purpose:** Update an existing configuration setting.

**Authentication:** Admin JWT (future)

**Response Time Target:** <200ms

### Request

```http
PUT /api/v1/configuration/api.rate_limit.requests_per_minute HTTP/1.1
Host: localhost:5000
Content-Type: application/json

{
  "value": "120"
}
```

### Response (200 OK)

```json
{
  "data": {
    "key": "api.rate_limit.requests_per_minute",
    "value": "120",
    "description": "API rate limit per client IP address",
    "updated_at": "2025-10-07T18:05:00Z",
    "updated_by": "admin_user"
  },
  "metadata": {
    "timestamp": "2025-10-07T18:05:00Z",
    "version": "1.0.0"
  }
}
```

### Response (400 Bad Request) - Validation Error

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid value for configuration key",
    "details": {
      "key": "api.rate_limit.requests_per_minute",
      "value": "abc",
      "expected_type": "integer",
      "validation_error": "Value must be a positive integer"
    }
  },
  "metadata": {
    "timestamp": "2025-10-07T18:05:00Z",
    "request_id": "xyz-456-ghi"
  }
}
```

### Response (404 Not Found)

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Configuration key 'invalid.key' not found"
  }
}
```

---

## POST /api/v1/configuration

**Purpose:** Create a new configuration setting.

**Authentication:** Admin JWT (future)

**Response Time Target:** <200ms

### Request

```http
POST /api/v1/configuration HTTP/1.1
Host: localhost:5000
Content-Type: application/json

{
  "key": "feature.base_analyzer.enabled",
  "value": "false",
  "description": "Enable/disable base efficiency analyzer feature",
  "is_sensitive": false
}
```

### Response (201 Created)

```http
HTTP/1.1 201 Created
Location: /api/v1/configuration/feature.base_analyzer.enabled
Content-Type: application/json

{
  "data": {
    "key": "feature.base_analyzer.enabled",
    "value": "false",
    "description": "Enable/disable base efficiency analyzer feature",
    "is_sensitive": false,
    "created_at": "2025-10-07T18:10:00Z",
    "updated_at": "2025-10-07T18:10:00Z",
    "updated_by": "admin_user"
  },
  "metadata": {
    "timestamp": "2025-10-07T18:10:00Z",
    "version": "1.0.0"
  }
}
```

### Response (409 Conflict)

```json
{
  "error": {
    "code": "RESOURCE_CONFLICT",
    "message": "Configuration key 'feature.base_analyzer.enabled' already exists",
    "details": {
      "suggestion": "Use PUT /api/v1/configuration/{key} to update existing configuration"
    }
  }
}
```

---

## DELETE /api/v1/configuration/{key}

**Purpose:** Delete a configuration setting.

**Authentication:** Admin JWT (future)

**Response Time Target:** <100ms

**Warning:** Deleting configuration may cause application instability if code depends on it.

### Request

```http
DELETE /api/v1/configuration/feature.base_analyzer.enabled HTTP/1.1
Host: localhost:5000
```

### Response (204 No Content)

```http
HTTP/1.1 204 No Content
```

### Response (404 Not Found)

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Configuration key 'invalid.key' not found"
  }
}
```

---

## Configuration Types & Validation

Configuration values are stored as strings but have implicit types:

| Type | Example Key | Example Value | Validation |
|------|-------------|---------------|------------|
| Boolean | `feature.*.enabled` | `"true"` or `"false"` | Must be valid boolean |
| Integer | `*.limit.*` | `"60"` | Must be parseable as integer |
| Float | `*.threshold.*` | `"0.95"` | Must be parseable as float |
| Duration | `*.interval_seconds` | `"2"` | Must be positive integer |
| URL | `*.endpoint` | `"https://api.example.com"` | Must be valid URL |
| JSON | `*.config` | `"{\"key\":\"value\"}"` | Must be valid JSON |

---

## ASP.NET Core Implementation

### Controller

```csharp
[ApiController]
[Route("api/v1/configuration")]
public class ConfigurationController : ControllerBase
{
    private readonly ApplicationDbContext _context;

    public ConfigurationController(ApplicationDbContext context)
    {
        _context = context;
    }

    [HttpGet]
    public async Task<ActionResult<ApiResponse<List<ConfigurationDto>>>> GetAll()
    {
        var configurations = await _context.Configurations
            .Where(c => !c.IsSensitive)
            .OrderBy(c => c.Key)
            .ToListAsync();

        return Ok(new ApiResponse<List<ConfigurationDto>>
        {
            Data = configurations.Select(MapToDto).ToList(),
            Metadata = new Metadata
            {
                Timestamp = DateTimeOffset.UtcNow,
                Version = "1.0.0"
            }
        });
    }

    [HttpGet("{key}")]
    public async Task<ActionResult<ApiResponse<ConfigurationDto>>> Get(string key)
    {
        var config = await _context.Configurations
            .FirstOrDefaultAsync(c => c.Key == key && !c.IsSensitive);

        if (config == null)
            return NotFound(new ErrorResponse
            {
                Error = new ErrorDetail
                {
                    Code = "RESOURCE_NOT_FOUND",
                    Message = $"Configuration key '{key}' not found"
                }
            });

        return Ok(new ApiResponse<ConfigurationDto>
        {
            Data = MapToDto(config),
            Metadata = new Metadata { Timestamp = DateTimeOffset.UtcNow }
        });
    }

    [HttpPut("{key}")]
    public async Task<ActionResult<ApiResponse<ConfigurationDto>>> Update(
        string key,
        [FromBody] UpdateConfigurationRequest request)
    {
        var config = await _context.Configurations.FindAsync(key);
        if (config == null)
            return NotFound();

        // Validate value based on key pattern
        if (!ValidateValue(key, request.Value, out var error))
            return BadRequest(new ErrorResponse { Error = error });

        config.Value = request.Value;
        config.UpdatedAt = DateTimeOffset.UtcNow;
        config.UpdatedBy = User.Identity?.Name ?? "system";

        await _context.SaveChangesAsync();

        return Ok(new ApiResponse<ConfigurationDto>
        {
            Data = MapToDto(config)
        });
    }

    private static bool ValidateValue(string key, string value, out ErrorDetail? error)
    {
        error = null;

        // Boolean feature flags
        if (key.Contains(".enabled") || key.Contains(".disabled"))
        {
            if (value != "true" && value != "false")
            {
                error = new ErrorDetail
                {
                    Code = "VALIDATION_ERROR",
                    Message = "Boolean configuration must be 'true' or 'false'"
                };
                return false;
            }
        }

        // Integer limits/intervals
        if (key.Contains(".limit") || key.Contains("_seconds"))
        {
            if (!int.TryParse(value, out int intValue) || intValue < 0)
            {
                error = new ErrorDetail
                {
                    Code = "VALIDATION_ERROR",
                    Message = "Value must be a non-negative integer"
                };
                return false;
            }
        }

        return true;
    }

    private static ConfigurationDto MapToDto(Configuration config) => new()
    {
        Key = config.Key,
        Value = config.Value,
        Description = config.Description,
        UpdatedAt = config.UpdatedAt
    };
}
```

### DTOs

```csharp
public record ConfigurationDto
{
    public string Key { get; init; } = string.Empty;
    public string Value { get; init; } = string.Empty;
    public string? Description { get; init; }
    public DateTimeOffset UpdatedAt { get; init; }
}

public record UpdateConfigurationRequest
{
    public string Value { get; init; } = string.Empty;
}

public record ApiResponse<T>
{
    public T Data { get; init; } = default!;
    public Metadata Metadata { get; init; } = new();
}

public record Metadata
{
    public DateTimeOffset Timestamp { get; init; }
    public string Version { get; init; } = "1.0.0";
}

public record ErrorResponse
{
    public ErrorDetail Error { get; init; } = new();
    public Metadata Metadata { get; init; } = new();
}

public record ErrorDetail
{
    public string Code { get; init; } = string.Empty;
    public string Message { get; init; } = string.Empty;
    public object? Details { get; init; }
}
```

---

## Usage Examples

### React (TypeScript)

```typescript
// hooks/useConfiguration.ts
import { useState, useEffect } from 'react';
import { api } from '../services/api';

interface Configuration {
  key: string;
  value: string;
  description?: string;
  updated_at: string;
}

export function useConfiguration(key: string) {
  const [config, setConfig] = useState<Configuration | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    api.get<Configuration>(`/configuration/${key}`)
      .then(setConfig)
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, [key]);

  return { config, loading, error };
}

// Usage in component
function ProfitCalculator() {
  const { config } = useConfiguration('feature.profit_calculator.enabled');

  if (config?.value !== 'true') {
    return <div>Feature disabled</div>;
  }

  return <div>{/* Profit calculator UI */}</div>;
}
```

### C# Service

```csharp
public class ConfigurationService
{
    private readonly ApplicationDbContext _context;
    private readonly IMemoryCache _cache;

    public ConfigurationService(ApplicationDbContext context, IMemoryCache cache)
    {
        _context = context;
        _cache = cache;
    }

    public async Task<T> GetValueAsync<T>(string key, T defaultValue)
    {
        var cacheKey = $"config:{key}";

        if (_cache.TryGetValue(cacheKey, out T? cachedValue) && cachedValue != null)
            return cachedValue;

        var config = await _context.Configurations
            .FirstOrDefaultAsync(c => c.Key == key);

        if (config == null)
            return defaultValue;

        var value = (T)Convert.ChangeType(config.Value, typeof(T));

        _cache.Set(cacheKey, value, TimeSpan.FromMinutes(5));

        return value;
    }

    public async Task<bool> IsFeatureEnabledAsync(string featureName)
    {
        return await GetValueAsync($"feature.{featureName}.enabled", false);
    }
}

// Usage
var isEnabled = await _configService.IsFeatureEnabledAsync("profit_calculator");
if (!isEnabled)
    return Forbid("Feature is disabled");
```

---

## Caching Strategy

**Problem:** Fetching configuration from database on every request adds latency.

**Solution:** In-memory caching with short TTL.

```csharp
// Program.cs
builder.Services.AddMemoryCache();
builder.Services.AddSingleton<ConfigurationService>();

// Caching configuration
var config = await _cache.GetOrCreateAsync(
    $"config:{key}",
    async entry =>
    {
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
        return await _context.Configurations.FindAsync(key);
    });
```

**Cache Invalidation:**
- Automatic: TTL expires after 5 minutes
- Manual: Clear cache when configuration is updated (PUT/POST/DELETE)

---

*This API contract follows the Galactic Tycoons Manager Constitution v1.0.0*  
*Configuration management enables P1 (Speed to Market) through runtime feature flags and P5 (Extensibility) through dynamic settings*

