FROM golang:1.27.4-bookworm AS build
WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 go build -trimpath -o /out/event-photo-sharing .

FROM debian:bookworm-slim
WORKDIR /app

COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=build /out/event-photo-sharing /usr/local/bin/event-photo-sharing

ENV SERVER_HOST=0.0.0.0
EXPOSE 8000
USER 10001:10001

CMD ["sh", "-c", "export SERVER_PORT=\"${PORT:-${SERVER_PORT:-8000}}\"; exec /usr/local/bin/event-photo-sharing"]
