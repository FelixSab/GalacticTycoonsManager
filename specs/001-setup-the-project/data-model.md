# Data Model - Infrastructure Setup

**Created:** 2025-10-07  
**Phase:** Phase 1 - Design & Contracts  
**Status:** Draft

## Overview

This document defines the initial database schema for the Galactic Tycoons Manager application infrastructure. Since this is the infrastructure setup phase, the schema focuses on foundational tables needed for application health, configuration, and future feature support.

---

## Schema Diagram

```
┌─────────────────────────────────┐
│        Configuration            │
│  (App settings, feature flags)  │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│        AuditLog                 │
│  (System events, changes)       │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│        HealthCheck              │
│  (Service health monitoring)    │
└─────────────────────────────────┘
```

---

## Entities

### 1. Configuration

**Purpose:** Store application configuration settings that can be changed without redeploying.

**Table Name:** `configuration`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `uuid` | PRIMARY KEY, DEFAULT gen_random_uuid() | Unique identifier |
| `key` | `varchar(255)` | NOT NULL, UNIQUE | Configuration key (e.g., "feature.realtime.enabled") |
| `value` | `text` | NOT NULL | Configuration value (JSON for complex values) |
| `description` | `text` | NULL | Human-readable description of setting |
| `is_sensitive` | `boolean` | DEFAULT false | Whether value contains sensitive data |
| `created_at` | `timestamptz` | DEFAULT now() | When setting was created |
| `updated_at` | `timestamptz` | DEFAULT now() | When setting was last updated |
| `updated_by` | `varchar(255)` | NULL | Who/what updated the setting |

**Indexes:**
```sql
CREATE INDEX idx_configuration_key ON configuration(key);
CREATE INDEX idx_configuration_updated_at ON configuration(updated_at DESC);
```

**Example Data:**
```sql
INSERT INTO configuration (key, value, description) VALUES
('api.rate_limit.requests_per_minute', '60', 'API rate limit per client'),
('feature.profit_calculator.enabled', 'true', 'Enable profit calculator feature'),
('exchange.poll_interval_seconds', '2', 'Interval for polling Exchange API');
```

**Entity Framework Core Model:**
```csharp
public class Configuration
{
    public Guid Id { get; set; }
    public string Key { get; set; } = string.Empty;
    public string Value { get; set; } = string.Empty;
    public string? Description { get; set; }
    public bool IsSensitive { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public DateTimeOffset UpdatedAt { get; set; }
    public string? UpdatedBy { get; set; }
}
```

---

### 2. AuditLog

**Purpose:** Track system events, configuration changes, and critical operations for debugging and compliance.

**Table Name:** `audit_log`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `bigserial` | PRIMARY KEY | Unique identifier (sequential for chronological order) |
| `event_type` | `varchar(100)` | NOT NULL | Event category (e.g., "configuration.changed", "api.error") |
| `event_data` | `jsonb` | NOT NULL | Event details as JSON |
| `severity` | `varchar(20)` | NOT NULL | Log level (INFO, WARNING, ERROR, CRITICAL) |
| `source` | `varchar(255)` | NOT NULL | Source of event (API, BackgroundJob, User, etc.) |
| `user_identifier` | `varchar(255)` | NULL | User/system that triggered event |
| `ip_address` | `inet` | NULL | IP address if applicable |
| `created_at` | `timestamptz` | DEFAULT now() | When event occurred |

**Indexes:**
```sql
CREATE INDEX idx_audit_log_event_type ON audit_log(event_type);
CREATE INDEX idx_audit_log_created_at ON audit_log(created_at DESC);
CREATE INDEX idx_audit_log_severity ON audit_log(severity);
CREATE INDEX idx_audit_log_user ON audit_log(user_identifier);
```

**Partitioning (Future):**
```sql
-- Partition by month for efficient archival
CREATE TABLE audit_log_2025_10 PARTITION OF audit_log
FOR VALUES FROM ('2025-10-01') TO ('2025-11-01');
```

**Example Data:**
```sql
INSERT INTO audit_log (event_type, event_data, severity, source) VALUES
('app.startup', '{"version": "1.0.0", "environment": "Production"}', 'INFO', 'API'),
('configuration.changed', '{"key": "api.rate_limit.requests_per_minute", "old_value": "30", "new_value": "60"}', 'INFO', 'Admin'),
('api.error', '{"endpoint": "/api/recipes", "error": "Database connection timeout", "duration_ms": 5000}', 'ERROR', 'API');
```

**Entity Framework Core Model:**
```csharp
public class AuditLog
{
    public long Id { get; set; }
    public string EventType { get; set; } = string.Empty;
    public JsonDocument EventData { get; set; } = JsonDocument.Parse("{}");
    public string Severity { get; set; } = "INFO";
    public string Source { get; set; } = string.Empty;
    public string? UserIdentifier { get; set; }
    public System.Net.IPAddress? IpAddress { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
}
```

---

### 3. HealthCheck

**Purpose:** Store health check results for monitoring service availability and performance.

**Table Name:** `health_check`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `bigserial` | PRIMARY KEY | Unique identifier |
| `service_name` | `varchar(100)` | NOT NULL | Service being checked (API, Database, ExchangeAPI, etc.) |
| `status` | `varchar(20)` | NOT NULL | Health status (Healthy, Degraded, Unhealthy) |
| `response_time_ms` | `integer` | NOT NULL | Response time in milliseconds |
| `details` | `jsonb` | NULL | Additional health check details |
| `checked_at` | `timestamptz` | DEFAULT now() | When health check was performed |

**Indexes:**
```sql
CREATE INDEX idx_health_check_service ON health_check(service_name, checked_at DESC);
CREATE INDEX idx_health_check_status ON health_check(status, checked_at DESC);
```

**Example Data:**
```sql
INSERT INTO health_check (service_name, status, response_time_ms, details) VALUES
('API', 'Healthy', 15, '{"version": "1.0.0", "uptime_seconds": 3600}'),
('Database', 'Healthy', 5, '{"connection_pool_available": 8, "active_connections": 2}'),
('ExchangeAPI', 'Degraded', 2500, '{"last_update": "2025-10-07T18:30:00Z", "stale_data": true}');
```

**Entity Framework Core Model:**
```csharp
public class HealthCheckRecord
{
    public long Id { get; set; }
    public string ServiceName { get; set; } = string.Empty;
    public string Status { get; set; } = "Healthy";
    public int ResponseTimeMs { get; set; }
    public JsonDocument? Details { get; set; }
    public DateTimeOffset CheckedAt { get; set; }
}
```

---

## Database Context

**Entity Framework Core DbContext:**

```csharp
using Microsoft.EntityFrameworkCore;

namespace GalacticTycoonsManager.Api.Data;

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }

    public DbSet<Configuration> Configurations => Set<Configuration>();
    public DbSet<AuditLog> AuditLogs => Set<AuditLog>();
    public DbSet<HealthCheckRecord> HealthChecks => Set<HealthCheckRecord>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Configuration entity
        modelBuilder.Entity<Configuration>(entity =>
        {
            entity.ToTable("configuration");
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.Key).IsUnique();
            entity.Property(e => e.Key).HasMaxLength(255);
            entity.Property(e => e.Value).IsRequired();
            entity.Property(e => e.CreatedAt).HasDefaultValueSql("now()");
            entity.Property(e => e.UpdatedAt).HasDefaultValueSql("now()");
        });

        // AuditLog entity
        modelBuilder.Entity<AuditLog>(entity =>
        {
            entity.ToTable("audit_log");
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.EventType);
            entity.HasIndex(e => e.CreatedAt);
            entity.Property(e => e.EventType).HasMaxLength(100);
            entity.Property(e => e.Severity).HasMaxLength(20);
            entity.Property(e => e.Source).HasMaxLength(255);
            entity.Property(e => e.EventData).HasColumnType("jsonb");
            entity.Property(e => e.CreatedAt).HasDefaultValueSql("now()");
        });

        // HealthCheckRecord entity
        modelBuilder.Entity<HealthCheckRecord>(entity =>
        {
            entity.ToTable("health_check");
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => new { e.ServiceName, e.CheckedAt });
            entity.Property(e => e.ServiceName).HasMaxLength(100);
            entity.Property(e => e.Status).HasMaxLength(20);
            entity.Property(e => e.Details).HasColumnType("jsonb");
            entity.Property(e => e.CheckedAt).HasDefaultValueSql("now()");
        });
    }
}
```

---

## Initial Migration

**Migration Name:** `InitialCreate`

**Commands:**
```bash
# Create migration
dotnet ef migrations add InitialCreate --project src/Api --output-dir Data/Migrations

# Apply migration locally
dotnet ef database update --project src/Api

# Generate SQL script (for manual deployment)
dotnet ef migrations script --project src/Api --output migrations.sql
```

**Seed Data:**

```csharp
// Data/DbInitializer.cs
public static class DbInitializer
{
    public static async Task SeedAsync(ApplicationDbContext context)
    {
        // Seed default configuration
        if (!await context.Configurations.AnyAsync())
        {
            context.Configurations.AddRange(
                new Configuration
                {
                    Key = "api.rate_limit.requests_per_minute",
                    Value = "60",
                    Description = "API rate limit per client IP address"
                },
                new Configuration
                {
                    Key = "feature.profit_calculator.enabled",
                    Value = "true",
                    Description = "Enable/disable profit calculator feature"
                },
                new Configuration
                {
                    Key = "exchange.poll_interval_seconds",
                    Value = "2",
                    Description = "Interval for polling Galactic Tycoons Exchange API"
                }
            );

            await context.SaveChangesAsync();
        }

        // Log initialization
        context.AuditLogs.Add(new AuditLog
        {
            EventType = "database.initialized",
            EventData = JsonDocument.Parse($$"""
                {"timestamp": "{{DateTimeOffset.UtcNow:O}}", "tables_seeded": ["configuration"]}
                """),
            Severity = "INFO",
            Source = "DbInitializer"
        });

        await context.SaveChangesAsync();
    }
}
```

---

## Database Maintenance

### Retention Policies

**AuditLog:**
- Retain INFO/WARNING logs for 90 days
- Retain ERROR/CRITICAL logs for 1 year
- Archive old logs to cold storage (S3/Azure Blob)

**HealthCheck:**
- Retain detailed records for 30 days
- Aggregate to hourly averages for 1 year
- Discard after 1 year

### Cleanup Jobs (Future)

```sql
-- Delete old INFO logs (run daily)
DELETE FROM audit_log
WHERE severity = 'INFO'
  AND created_at < now() - INTERVAL '90 days';

-- Delete old health checks (run weekly)
DELETE FROM health_check
WHERE checked_at < now() - INTERVAL '30 days';
```

### Monitoring Queries

```sql
-- Check recent errors
SELECT event_type, COUNT(*), MAX(created_at) as last_occurrence
FROM audit_log
WHERE severity IN ('ERROR', 'CRITICAL')
  AND created_at > now() - INTERVAL '1 hour'
GROUP BY event_type
ORDER BY COUNT(*) DESC;

-- Check service health trends
SELECT service_name,
       AVG(response_time_ms) as avg_response_ms,
       COUNT(*) FILTER (WHERE status = 'Unhealthy') as unhealthy_count
FROM health_check
WHERE checked_at > now() - INTERVAL '1 hour'
GROUP BY service_name;
```

---

## Future Schema Extensions

As features are developed, additional tables will be added:

### For Profit Calculator Feature:
- `materials` - Galactic Tycoons materials/resources
- `recipes` - Production recipes
- `price_history` - Historical Exchange prices

### For User Management (if needed):
- `users` - User accounts
- `user_preferences` - User settings
- `user_bases` - Saved base configurations

### For Real-Time Features:
- `subscriptions` - WebSocket subscriptions
- `notifications` - User notifications

---

## Connection Pooling Configuration

**appsettings.json:**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=galactictycoons;Username=postgres;Password=postgres;Pooling=true;MinPoolSize=2;MaxPoolSize=20;ConnectionIdleLifetime=300"
  }
}
```

**Parameters:**
- `MinPoolSize=2`: Keep 2 connections alive (reduce connection startup latency)
- `MaxPoolSize=20`: Limit to 20 concurrent connections (prevent exhaustion)
- `ConnectionIdleLifetime=300`: Close idle connections after 5 minutes

---

## Testing Strategy

### Unit Tests
```csharp
public class ApplicationDbContextTests
{
    [Fact]
    public async Task CanAddAndRetrieveConfiguration()
    {
        // Arrange: In-memory database
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase("TestDb")
            .Options;

        // Act
        using (var context = new ApplicationDbContext(options))
        {
            context.Configurations.Add(new Configuration
            {
                Key = "test.key",
                Value = "test.value"
            });
            await context.SaveChangesAsync();
        }

        // Assert
        using (var context = new ApplicationDbContext(options))
        {
            var config = await context.Configurations
                .FirstOrDefaultAsync(c => c.Key == "test.key");
            Assert.NotNull(config);
            Assert.Equal("test.value", config.Value);
        }
    }
}
```

### Integration Tests (Testcontainers)
```csharp
public class DatabaseIntegrationTests : IClassFixture<DatabaseFixture>
{
    [Fact]
    public async Task MigrationsApplySuccessfully()
    {
        // Arrange: Real PostgreSQL via Testcontainers
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseNpgsql(_fixture.ConnectionString)
            .Options;

        // Act: Apply migrations
        using var context = new ApplicationDbContext(options);
        await context.Database.MigrateAsync();

        // Assert: Tables exist
        var hasConfigTable = await context.Database
            .ExecuteSqlRawAsync("SELECT 1 FROM configuration LIMIT 1") >= 0;
        Assert.True(hasConfigTable);
    }
}
```

---

## Summary

This initial schema provides:
- ✅ **Configuration Management:** Dynamic settings without redeployment
- ✅ **Audit Trail:** Compliance and debugging support
- ✅ **Health Monitoring:** Service availability tracking
- ✅ **Extensibility:** Foundation for future feature tables
- ✅ **Performance:** Proper indexing and connection pooling
- ✅ **Testability:** Both in-memory and real database testing

---

*This data model follows the Galactic Tycoons Manager Constitution v1.0.0*  
*Designed for P2 (Data Accuracy), P3 (Performance), and P5 (Extensibility) compliance*

