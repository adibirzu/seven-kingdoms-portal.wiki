# Observability Pipeline

## Overview

The Seven Kingdoms Portal implements end-to-end observability using OCI native services:

```
Browser (RUM Agent)
    │
    ▼
FastAPI Server (OpenTelemetry SDK)
    │
    ├── security_span() → Trace spans with MITRE/OWASP attributes
    │
    ▼
OCI APM Domain
    │
    ├── Trace Explorer → View distributed traces
    ├── Span Snapshots → Query security.attack.* attributes
    │
    ▼
OCI Log Analytics
    │
    ├── 38 Detection Rules (saved searches)
    ├── Security Dashboard
    │
    ▼
OCI Monitoring
    │
    ├── Custom Metrics (attack counts, latency)
    ├── Alarms → Notifications (email, Slack, PagerDuty)
    │
    ▼
SOC Dashboard
```

## OpenTelemetry Integration

### Instrumentation (server/main.py)

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

# APM endpoint from environment
provider = TracerProvider()
exporter = OTLPSpanExporter(endpoint=OCI_APM_ENDPOINT)
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

# Auto-instrument FastAPI
FastAPIInstrumentor.instrument_app(app)
```

### Security Span Pattern (server/otel_security.py)

Every vulnerability endpoint uses the `security_span()` context manager:

```python
with security_span("sqli", severity="critical", payload=user_input) as span:
    # Execute vulnerable logic
    result = db.execute(f"SELECT * FROM users WHERE id = '{user_input}'")
    span.set_attribute("security.attack.flag", "FLAG{...}")
```

This creates spans with 15+ standardized attributes that enable unified detection across all vulnerability types.

## Detection Rules

38 saved searches in OCI Log Analytics, organized by attack category:

### Query Pattern

All detection rules follow this pattern:

```sql
'Log Source' = 'OCI APM Trace - Spans'
| where SpanAttribute['security.attack.detected'] = 'true'
| where SpanAttribute['security.attack.type'] = '<attack_type>'
| stats count as AttackCount by
    SpanAttribute['security.attack.type'] as AttackType,
    SpanAttribute['security.attack.severity'] as Severity,
    SpanAttribute['security.attack.mitre_id'] as MitreID,
    SpanAttribute['security.source_ip'] as SourceIP
| sort -AttackCount
```

### Rules by Category

| # | Rule Name | Attack Type | Severity | MITRE |
|---|-----------|-------------|----------|-------|
| 1 | SQL Injection Detection | `sqli` | Critical | T1190 |
| 2 | Command Injection | `cmdi` | Critical | T1059 |
| 3 | Server-Side Request Forgery | `ssrf` | High | T1090 |
| 4 | Path Traversal | `path_traversal` | High | T1083 |
| 5 | Directory Listing | `directory_listing` | Medium | T1083 |
| 6 | Template Injection (SSTI) | `ssti` | Critical | T1059 |
| 7 | LDAP Injection | `ldap_injection` | High | T1190 |
| 8 | IDOR - User Data | `idor` | High | T1530 |
| 9 | IDOR - Treasury | `idor` | High | T1530 |
| 10 | IDOR - Messages | `idor` | High | T1530 |
| 11-20 | Auth bypass, JWT, XSS, CSRF, etc. | Various | Various | Various |
| 21-30 | Shop vulns: coupon, wallet, XXE | Various | Various | Various |
| 31-38 | Admin panel, prototype pollution, etc. | Various | Various | Various |

## APM Trace Explorer Queries

### Find All Attacks

```
SpanAttribute['security.attack.detected'] = 'true'
```

### Critical Attacks Only

```
SpanAttribute['security.attack.detected'] = 'true'
AND SpanAttribute['security.attack.severity'] IN ('critical', 'high')
```

### Specific Attack Type

```
SpanAttribute['security.attack.type'] = 'sqli'
```

### Attacks by Source IP

```
SpanAttribute['security.attack.detected'] = 'true'
| stats count by SpanAttribute['security.source_ip']
```

## RUM (Real User Monitoring)

The OCI APM Browser Agent is injected into HTML pages at serving time:

```html
<script>
  window.apmrum = (window.apmrum || {});
  window.apmrum.serviceName = 'seven-kingdoms-portal';
  window.apmrum.webApplication = 'skp-web';
  window.apmrum.ociDataUploadEndpoint = '<APM_ENDPOINT>';
  window.apmrum.OracleAPMPublicDataKey = '<PUBLIC_DATA_KEY>';
</script>
<script async crossorigin="anonymous" src="<APM_ENDPOINT>/static/jslib/apmrum.min.js"></script>
```

This captures:
- Page load timing
- AJAX request timing
- JavaScript errors
- User session data
- Trace context propagation (links browser spans to server spans)

## Monitoring Alarms

| Alarm | Condition | Notification |
|-------|-----------|-------------|
| High Attack Rate | >100 attacks/5min | Email + Slack |
| Critical Severity | Any critical attack | Email + PagerDuty |
| App Health Failure | Health check fails 3x | Email |
| LB Backend Down | All backends unhealthy | Email + Slack |
