# Technology stack

Build the backend in `backend/` with Laravel Go and the frontend in `frontend/` with React and Tailwind CSS. Use latest versions. 

## Observability

Tracing + monitoring ship in v1. **Structured JSON logs to container `stdout`**; **distributed tracing** via **OpenTelemetry** (OTLP, auto-instrumentation + key spans) → **Jaeger**; **endpoint/service/sampling via env**. Logs + traces first; **metrics deferred** (define in code when added; OTel stays wired); **Grafana** dashboards + metrics-monitoring when added. Not everything manual; backends are separate containers, not app code.

## Event creation and pricing

Anyone who verifies their email can create an event. The first release is free to attract initial customers. Per-event payments are planned soon after launch. When designing event ownership or creation, allow each event to be billed independently, including when one organizer creates several events. **Price: 1 dollar per event** (working value; not v1). **Payment provider not decided yet; probably Adyen** (not v1). Exact payment flow still to be defined; keep ownership/billing per event so per-event billing can be added without rework.

## Deployment portability

Railway is the first deployment target. Keep the same frontend and backend container images deployable on AWS and Google Cloud. Moving hosts should require only infrastructure and runtime configuration changes.

- Keep the frontend in `frontend/` and the backend in `backend/`, each with its own `Dockerfile`. Use Docker Compose at the repository root for local development. On Railway, deploy each service from its own Dockerfile.
- Bind public HTTP services to `0.0.0.0` and honor the runtime `PORT`. Supply the browser's API URL at runtime or use a same-origin `/api` path so changing domains does not require rebuilding React.
- Store photos through an S3-compatible client. Configure the bucket, region, endpoint and credentials per environment. Verify the upload and download operations the app uses against the chosen storage provider.
- Connect to RabbitMQ through a configured AMQP URL. Keep broker credentials and object storage credentials on the server. Keep durable data outside application containers.
- Keep cloud-specific domains, resource references and provisioning in deployment configuration.

## Agent skills

### Issue tracker

Track specs and implementation tickets in Linear. See `docs/agents/issue-tracker.md`.

### Triage labels

Use the five triage labels defined in `docs/agents/triage-labels.md`.

### Domain docs

The frontend and backend share one domain glossary and one set of architecture decisions. See `docs/agents/domain.md`.
