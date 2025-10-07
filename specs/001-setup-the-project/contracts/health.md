# Health Check Endpoints

**Version:** v1  
**Base URL:** `/health`

## Overview

Health check endpoints provide service status information for monitoring and orchestration systems. These endpoints do NOT use the `/api/v1/` prefix as they are infrastructure-level endpoints.

---

## GET /health

**Purpose:** Basic liveness check - confirms the API is running.

**Authentication:** None required

**Response Time Target:** <50ms (P3 compliance)

### Request

```http
GET /health HTTP/1.1
Host: localhost:5000
```

### Response (200 OK) - Healthy

```json
{
  "status": "Healthy",
  "timestamp": "2025-10-07T18:00:00Z",
  "version": "1.0.0"
}
```

### Response (503 Service Unavailable) - Unhealthy

```json
{
  "status": "Unhealthy",
  "timestamp": "2025-10-07T18:00:00Z",
  "version": "1.0.0",
  "errors": [
    "Database connection failed"
  ]
}
```

### ASP.NET Core Implementation

```csharp
// Program.cs
builder.Services.AddHealthChecks();

app.MapHealthChecks("/health");
```

---

## GET /health/ready

**Purpose:** Readiness check - confirms the API can handle requests (database connected, dependencies available).

**Authentication:** None required

**Response Time Target:** <100ms

### Request

```http
GET /health/ready HTTP/1.1
Host: localhost:5000
```

### Response (200 OK) - Ready

```json
{
  "status": "Healthy",
  "timestamp": "2025-10-07T18:00:00Z",
  "version": "1.0.0",
  "checks": {
    "database": {
      "status": "Healthy",
      "duration_ms": 5,
      "description": "PostgreSQL connection successful"
    },
    "exchange_api": {
      "status": "Healthy",
      "duration_ms": 150,
      "description": "Galactic Tycoons Exchange API reachable"
    }
  },
  "total_duration_ms": 155
}
```

### Response (503 Service Unavailable) - Not Ready

```json
{
  "status": "Unhealthy",
  "timestamp": "2025-10-07T18:00:00Z",
  "version": "1.0.0",
  "checks": {
    "database": {
      "status": "Unhealthy",
      "duration_ms": 5000,
      "description": "PostgreSQL connection timeout",
      "error": "Npgsql.NpgsqlException: Connection timeout"
    },
    "exchange_api": {
      "status": "Degraded",
      "duration_ms": 2500,
      "description": "Galactic Tycoons Exchange API slow response"
    }
  },
  "total_duration_ms": 7500
}
```

### ASP.NET Core Implementation

```csharp
// Program.cs
builder.Services.AddHealthChecks()
    .AddNpgSql(
        connectionString: builder.Configuration.GetConnectionString("DefaultConnection")!,
        name: "database",
        timeout: TimeSpan.FromSeconds(5))
    .AddUrlGroup(
        new Uri("https://galactictycoons.com/api/exchange"),
        name: "exchange_api",
        timeout: TimeSpan.FromSeconds(3));

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    ResponseWriter = WriteHealthCheckResponse
});

static Task WriteHealthCheckResponse(HttpContext context, HealthReport report)
{
    context.Response.ContentType = "application/json";
    
    var result = new
    {
        status = report.Status.ToString(),
        timestamp = DateTime.UtcNow,
        version = Assembly.GetExecutingAssembly().GetName().Version?.ToString() ?? "unknown",
        checks = report.Entries.ToDictionary(
            e => e.Key,
            e => new
            {
                status = e.Value.Status.ToString(),
                duration_ms = (int)e.Value.Duration.TotalMilliseconds,
                description = e.Value.Description,
                error = e.Value.Exception?.Message
            }),
        total_duration_ms = (int)report.TotalDuration.TotalMilliseconds
    };

    return context.Response.WriteAsJsonAsync(result);
}
```

---

## GET /health/live

**Purpose:** Liveness check - confirms the API process is alive (not deadlocked).

**Authentication:** None required

**Response Time Target:** <50ms

**Use Case:** Kubernetes liveness probes

### Request

```http
GET /health/live HTTP/1.1
Host: localhost:5000
```

### Response (200 OK)

```json
{
  "status": "Healthy",
  "timestamp": "2025-10-07T18:00:00Z"
}
```

### Response (503 Service Unavailable)

Only if the process is completely unresponsive (no response returned).

### ASP.NET Core Implementation

```csharp
// Program.cs
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = _ => false  // No health checks, just confirms process is alive
});
```

---

## Monitoring Integration

### Kubernetes Probes

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: api
    image: galactictycoons-api:latest
    livenessProbe:
      httpGet:
        path: /health/live
        port: 5000
      initialDelaySeconds: 10
      periodSeconds: 30
      timeoutSeconds: 5
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 5000
      initialDelaySeconds: 15
      periodSeconds: 10
      timeoutSeconds: 10
```

### Docker Healthcheck

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:5000/health || exit 1
```

### Uptime Monitoring (UptimeRobot, Pingdom, etc.)

Configure HTTP(S) monitor:
- **URL:** https://api.galactictycoons.app/health
- **Interval:** 5 minutes
- **Expected Status:** 200
- **Expected Content:** `"status":"Healthy"`

---

## Health Check Testing

### Unit Tests

```csharp
[Fact]
public async Task HealthEndpoint_ReturnsHealthy()
{
    // Arrange
    var client = _factory.CreateClient();

    // Act
    var response = await client.GetAsync("/health");

    // Assert
    response.StatusCode.Should().Be(HttpStatusCode.OK);
    var content = await response.Content.ReadAsStringAsync();
    content.Should().Contain("Healthy");
}
```

### Integration Tests

```csharp
[Fact]
public async Task ReadyEndpoint_WithDatabaseAvailable_ReturnsHealthy()
{
    // Arrange
    var client = _factory.CreateClient();

    // Act
    var response = await client.GetAsync("/health/ready");

    // Assert
    response.StatusCode.Should().Be(HttpStatusCode.OK);
    var result = await response.Content.ReadFromJsonAsync<HealthCheckResponse>();
    result.Status.Should().Be("Healthy");
    result.Checks["database"].Status.Should().Be("Healthy");
}

[Fact]
public async Task ReadyEndpoint_WithDatabaseUnavailable_ReturnsUnhealthy()
{
    // Arrange: Stop database container
    await _databaseContainer.StopAsync();
    var client = _factory.CreateClient();

    // Act
    var response = await client.GetAsync("/health/ready");

    // Assert
    response.StatusCode.Should().Be(HttpStatusCode.ServiceUnavailable);
    var result = await response.Content.ReadFromJsonAsync<HealthCheckResponse>();
    result.Status.Should().Be("Unhealthy");
}
```

---

## Performance Targets

| Endpoint | Target Response Time | Timeout |
|----------|---------------------|---------|
| `/health` | <50ms | 1s |
| `/health/live` | <50ms | 1s |
| `/health/ready` | <100ms | 10s |

---

## Error Scenarios

### Scenario 1: Database Connection Timeout

**Cause:** Database is unreachable or overloaded

**Response:**
```json
{
  "status": "Unhealthy",
  "checks": {
    "database": {
      "status": "Unhealthy",
      "duration_ms": 5000,
      "error": "Connection timeout"
    }
  }
}
```

**Action:** Alert operations team, check database status

### Scenario 2: External API Slow Response

**Cause:** Galactic Tycoons Exchange API is slow

**Response:**
```json
{
  "status": "Degraded",
  "checks": {
    "exchange_api": {
      "status": "Degraded",
      "duration_ms": 2500,
      "description": "Slow response from external API"
    }
  }
}
```

**Action:** Log warning, continue serving cached data if available

### Scenario 3: Out of Memory

**Cause:** Application memory leak or insufficient resources

**Response:** No response (process killed by OS)

**Action:** Liveness probe failure triggers container restart

---

*This API contract follows the Galactic Tycoons Manager Constitution v1.0.0*  
*Health checks enable P3 (Real-Time Responsiveness) monitoring and P5 (Extensibility) deployment automation*

