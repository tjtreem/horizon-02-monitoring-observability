# Horizon 02 — Verification

## Purpose

Record technical feasibility findings, implementation validation,
controlled failure scenarios and measured engineering outcomes.

## 1. Environment and Resource Baseline

### Baseline — December 26, 2026

Environment: Windows host, WSL2 Ubuntu, Docker Desktop.

### Application Resource Consumption

| Container | CPU | Memory |
|---|---:|---:|
| Chirpy | 0.00% | 3.852 MiB |
| PostgreSQL | 0.00% | 39.93 MiB |
| Combined | 0.00% | 43.78 MiB |

### WSL Resource Availability

| Resource | Measurement |
|---|---:|
| Total memory | 2.8 GiB |
| Used memory | 1.6 GiB |
| Available memory | 1.2 GiB |
| Swap usage | 17 MiB |
| Root filesystem available | 941 GiB |

### Docker Storage Consumption

| Resource | Measurement |
|---|---:|
| Images | 1.726 GB |
| Containers | 81.92 kB |
| Local volumes | 3.978 GB |
| Build cache | 12.77 GB |

### Assessment

Baseline measurements were collected before introducing monitoring
infrastructure using docker stats, free, df and docker system df.

Measurements represent a point-in-time snapshot rather than sustained
resource consumption under load.

Memory availability is the primary resource constraint. Actual monitoring
overhead will be measured during implementation.

WSL filesystem capacity does not independently establish available
physical host storage.

## 2. Technology Feasibility

- [x] Prometheus
- [x] Grafana
- [x] Blackbox Exporter
- [x] cAdvisor
- [x] Slack integration
- [x] Docker network connectivity
- [x] Chirpy instrumentation

### Prometheus — Initial Feasibility

- Image: prom/prometheus:v3.13.7
- Deployment: Temporary Docker container
- Readiness endpoint: HTTP 200 OK
- Self-monitoring verified through PromQL
- CPU utilization: 1.01–1.14%
- Memory consumption: 29.73–36.25 MiB

Result: Provisionally feasible.

### Grafana — Initial Feasibility

- Image: grafana/grafana:latest
- Deployment: Temporary Docker container
- Web interface accessible
- Dashboard and alerting capabilities reviewed
- CPU utilization: 3.12–3.32%
- Memory consumption: 555.7–555.9 MiB
- WSL available memory: 1.2 GiB
- WSL swap usage: 274 MiB (baseline: 17 MiB)

Result: Provisionally feasible.

### Resource Assessment

Measurements were collected independently using Docker stats
before introducing the complete monitoring stack.

Both technologies passed initial feasibility checks.

Combined resource consumption, sustained memory pressure and
performance under representative workloads remain subject to
implementation testing.

### Blackbox Exporter — Initial Feasibility

Image: prom/blackbox-exporter:latest

Verified external HTTP and TCP monitoring through manually
initiated probes.

| Target | Module | Duration | HTTP Status | Success |
|---|---|---:|---:|---:|
| Chirpy | http_2xx | 315.01 ms | 200 | 1 |
| PostgreSQL | tcp_connect | 34.75 ms | N/A | 1 |

PostgreSQL TCP connectivity confirms network reachability.
Database functionality will be verified separately through
application readiness checks.

#### Resource Consumption

- CPU utilization: 0.00%
- Memory consumption: 7.836 MiB
- Memory utilization: 0.28%

Measurements represent a point-in-time snapshot following
approximately 36 hours of container uptime.

Result: Provisionally feasible.

### Docker Network Connectivity

Created a dedicated user-defined bridge network named
horizon-monitoring.

Connected Blackbox Exporter, Chirpy and PostgreSQL without
restarting existing containers or removing their original
network memberships.

Verified container-name DNS resolution and communication
through the dedicated monitoring network.

Result: Feasible.

### cAdvisor — Initial Feasibility

Image: ghcr.io/google/cadvisor:0.55.1

Verified container resource monitoring using a restricted
security configuration.

Security configuration:

- No privileged mode.
- No Docker socket access.
- All additional Linux capabilities dropped.
- Read-only /sys bind mount.
- No-new-privileges enabled.
- Host cgroup namespace.

| Measurement | Result |
|---|---|
| Container CPU utilization | Verified |
| Container memory utilization | Verified |
| Container block I/O | Verified |
| Per-container network traffic | Unavailable in tested configuration |

Resource consumption:

- CPU utilization: 1.29%
- Memory consumption: 45.58 MiB
- Memory utilization: 1.61%

Container identification is available through cgroup IDs.
Human-readable container names were not observed.

Per-container network metrics remain an outstanding limitation.
Alternative approaches will be evaluated during implementation.

Result: Provisionally feasible.

### Slack Integration — Initial Feasibility

- Workspace: Horizon Engineering
- Application: Horizon Monitoring
- Channel: #monitoring-alerts
- Integration: Incoming webhook
- Permission scope: incoming-webhook
- Grafana version: 13.4.1

Verified notification delivery from Grafana through Slack
to a mobile device with push notifications enabled.

The Slack application was configured with the minimum
permission required to deliver channel notifications.

The webhook URL is treated as a secret and excluded
from version control.

The temporary Grafana container was stopped and removed
following successful verification.

Result: Feasible.

### Chirpy Instrumentation — Architectural Feasibility

Reviewed the existing Chirpy application architecture and
identified integration points for application monitoring.

- Dedicated HTTP monitoring middleware can collect request
  volume, latency and response status codes without modifying
  individual handlers or existing middleware.
- Direct access to the existing database connection pool can
  provide connection statistics through Stats() and database
  connectivity verification through PingContext().
- A dedicated metrics endpoint can expose operational data
  to Prometheus while restricting unauthorized access.

No additional database connection pool is required.

Implementation, access restrictions and runtime overhead
remain subject to functional verification.

Result: Architecturally feasible.

## 3. Functional Verification

Pending implementation.

## 4. Failure and Recovery Testing

Pending implementation.

## 5. Resource Consumption and Overhead

Pending measurement.

## 6. Findings and Remediation

Record identified issues, root causes, corrective actions and
verification results.
