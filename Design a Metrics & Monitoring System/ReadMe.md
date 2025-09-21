Question: Design a Metrics & Monitoring System

-------------------------------------------------------------------------------------------------------

Mini brief: Collect and visualize system/application metrics, generate alerts.

-------------------------------------------------------------------------------------------------------

System Design topics: Time-series data, aggregation, alerting thresholds, retention policies.

-------------------------------------------------------------------------------------------------------

Architecture topics: TSDB (Prometheus), dashboard (Grafana), agent-based data collection, alert manager.

-------------------------------------------------------------------------------------------------------

Java skills to use: Micrometer, Spring Boot Actuator, Prometheus integration.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: prom-client, Express /metrics endpoint, Grafana dashboards.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Metrics collector, Time-series DB, Alert manager, Dashboard
•	Flow: Services emit metrics → collector → store in TSDB → dashboard → alerts

-------------------------------------------------------------------------------------------------------

LLD
DB Schema (Time-series): Table: metrics (timestamp, service, metric_name, value)
Java Classes: MetricsService, AlertService
Node/TS Classes: MetricsService, AlertService
API Endpoints:
•	/metrics → collect metrics
•	/alerts → query alerts
Design Patterns: Observer (metrics emitter), Singleton (TSDB client)

-------------------------------------------------------------------------------------------------------