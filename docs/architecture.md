# Horizon 02 — Architecture

## 1. Purpose

Provide independent monitoring, operational visibility and automated
incident notification for the Horizon 01 application environment.

## 2. Architectural Principles

- Maintain separation between application delivery and monitoring.
- Preserve existing application functionality and security controls.
- Minimize monitoring resource overhead.
- Prefer established technologies over custom implementations.
- Support incremental expansion through future Horizon projects.

## 3. System Architecture

The monitoring infrastructure operates in a separate Docker Compose
stack with an independent operational lifecycle.

A dedicated Docker network provides connectivity between the
application and monitoring environments without requiring additional
externally exposed application ports.

Both environments share a physical host.

## 4. Technology Selection

| Component | Responsibility |
|---|---|
| Prometheus | Metrics collection and historical storage |
| Grafana | Visualization and alert management |
| Blackbox Exporter | External availability monitoring |
| cAdvisor | Container resource utilization |
| Chirpy instrumentation | Internal application metrics |
| Slack | Mobile push notifications |
| Docker logs | Application-level event logging |

All selections remain subject to feasibility verification.

## 5. Monitoring Requirements

### Application Health

- Verify application liveness through `/api/healthz`.
- Verify database-dependent readiness through `/api/readyz`.
- Independently verify PostgreSQL network reachability.
- Detect failures without relying exclusively on application telemetry.

### Application Performance

- Request volume.
- Response latency.
- HTTP error rates.
- Database connectivity failures.

### Infrastructure Performance

Monitor both application and monitoring containers for:

- CPU utilization.
- Memory consumption.
- Disk I/O.
- Network activity.
- Resource saturation.

### Application Instrumentation

Instrumentation must:

- Preserve existing application behavior and API contracts.
- Introduce minimal measurable overhead.
- Remain independent of monitoring infrastructure availability.
- Prevent exposure of credentials and sensitive application data.
- Pass existing Horizon 01 CI/CD security controls.

## 6. System Health Classification

| State | Definition |
|---|---|
| HEALTHY | Essential services operational within acceptable thresholds |
| DEGRADED | Services operational with abnormal performance or recurring failures |
| DOWN | Chirpy or critical PostgreSQL functionality unavailable |

PostgreSQL is a critical application dependency.

## 7. Alerting and Escalation

| Condition | Severity | Response |
|---|---|---|
| Isolated transient interruption | INFO | Log for investigation |
| Repeated interruptions | WARNING | Dashboard notification |
| Persistent recurring interruptions | WARNING | Dashboard and mobile notification |
| Sustained service failure | CRITICAL | Dashboard and mobile notification |
| Recovery from notified incident | RESOLVED | Dashboard update and mobile notification |

Additional requirements:

- Automatically notify operators of degraded system conditions.
- Repeat unresolved critical notifications at configurable intervals.
- Avoid unnecessary notifications for isolated transient events.
- Notify operators when previously reported incidents resolve.
- Define escalation thresholds during implementation.

### Notification Content

Notifications shall include, where applicable:

- Affected service.
- Error or incident type.
- Severity.
- Timestamp.
- Frequency or duration.
- Current operational status.

## 8. Dashboard Requirements

Provide a system-wide overview with component-level investigation.

Display:

- Overall system health.
- Individual service availability.
- Active alerts and severity.
- Request volume and latency.
- Error rates.
- Infrastructure resource utilization.
- Historical performance trends.

## 9. Data Retention

Historical metrics shall be retained for seven days initially.

Retention must remain configurable to accommodate future
infrastructure capacity and operational requirements.

## 10. Acceptance Criteria

- [ ] Monitoring operates independently of the application stack.
- [ ] Application and database availability are independently verified.
- [ ] Application performance metrics are collected and displayed.
- [ ] Resource utilization is visible for both Docker Compose stacks.
- [ ] Dashboard reflects healthy, degraded and down states.
- [ ] Transient failures are recorded without unnecessary escalation.
- [ ] Recurring failures trigger appropriate escalation.
- [ ] Critical incidents generate mobile notifications and reminders.
- [ ] Recovery notifications are delivered successfully.
- [ ] Historical metrics retention is configured and verified.
- [ ] Monitoring resource overhead is measured and documented.
- [ ] Existing application behavior and security controls are preserved.
- [ ] Controlled failure and recovery scenarios are documented.

## 11. Scope Limitations

The following capabilities are deferred to future projects:

- Centralized logging.
- Distributed tracing.
- Host-level failure detection.
- Automated remediation.
- High-availability monitoring infrastructure.

## Future Enhancements

### Monitoring Network Security

Evaluate and implement encrypted, authenticated communication
between monitoring infrastructure and monitored services.

- Transport Layer Security (TLS).
- Mutual TLS (mTLS) for service identity verification.
- Certificate issuance, rotation and revocation.
- Service-specific authorization and network segmentation.

The objective is to protect operational data in transit and
prevent unauthorized access between services sharing network
infrastructure.