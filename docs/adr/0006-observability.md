# Observability in v1: structured logs + tracing; metrics deferred

Ship observability in v1. 

- **Logs:** **structured JSON** to **container stdout/stderr**; no in-container files; collector ships onward. 
- **Traces:** **OpenTelemetry** (OTLP, **auto-instrumentation** + key spans; init in code) → **Jaeger**; endpoint/service/sampling via env; separate container. 
- **Monitoring:** logs + traces + basic dashboards first; **metrics deferred** (metrics are code-defined counters/gauges/histograms; OTel stays wired); **Grafana** dashboards + metrics-store + alerting when added. **Note:** an earlier "monitoring in v1" vs later "metrics later" is reconciled as v1 logs+traces+basic monitoring; full metrics monitoring later. 
- Not everything manual; backends/collector are separate containers + config, not app code. `AGENTS.md` updated.
