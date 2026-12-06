# Event Photo Sharing API

Run the API container from the repository root.

```bash
docker compose up --build backend
```

The image honors the runtime `PORT` environment variable and defaults to port 8000.

## Run directly with Go

Run from this directory with Go 1.27 or newer.

```bash
go run . serve --host=127.0.0.1 --port=8000
```

Check the HTTP listener from another terminal.

```bash
curl -f http://127.0.0.1:8000/api/healthz
```
