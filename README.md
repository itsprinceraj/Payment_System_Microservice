# Payment System Microservice

A Go payment platform composed of six independently deployed services. The
gateway is the public entry point; the remaining services own their APIs,
databases, and business workflows.

## Architecture

### Services

| Service | Responsibility |
| --- | --- |
| Gateway | Public HTTP entry point; authentication, routing, CORS, rate limiting, and request policy |
| Auth | Users, password verification, access tokens, and refresh-token lifecycle |
| Wallet | Wallet balances, double-entry ledger, deposits, holds, FX, statements, and reconciliation |
| Transfer | Transfer state and saga orchestration, including holds, capture/release, retries, and compensation |
| Notification | Consumes payment events and sends idempotent notifications |
| Webhook | Stores webhook registrations, delivers signed events with retries, and supports replay |

### Communication and data

- The gateway forwards public requests to the appropriate service over HTTP or
  gRPC.
- Wallet and transfer communication uses gRPC for synchronous operations.
- NATS JetStream carries asynchronous events between services.
- Each service has its own PostgreSQL database and migration set.
- Redis supports caching, idempotency, rate limiting, and transfer risk checks.
- NATS consumers, transactional outboxes, and idempotency keys are used to
  make asynchronous work and money-moving operations reliable.
- Internal service communication uses development TLS configuration generated
  by the repository tools.

### Infrastructure

Docker Compose provides PostgreSQL, Redis, NATS JetStream, Mailpit, Jaeger,
Prometheus, and Grafana. The application profile also builds and runs all six
services, applies their migrations, and exposes the public API on port `8080`.

The repository also contains a Helm chart and Kubernetes manifests under
`deploy/` for cluster deployment.

### Core repository layout

- `cmd/<service>`: service entry points and configuration
- `internal/<service>`: service implementations and tests
- `db/<service>`: migrations and SQL queries
- `proto/wallet/v1`: wallet gRPC contract
- `deploy`: Docker Compose support, PostgreSQL initialization, observability,
  Helm, and Kubernetes configuration
- `api`: HTTP request examples

Money is represented as an integer count of minor units, not floating-point
values. Ledger entries are append-only and transactions balance to zero per
currency.

## Setup

Prerequisites:

- Docker with Docker Compose
- Go 1.26.11 or compatible with the version declared in `go.mod`
- `make`
- OpenSSL

Clone the repository and enter it:

```bash
git clone https://github.com/itsprinceraj/Payment_System_Microservice.git
cd Payment_System_Microservice
```

Generate the local signing keys and development mTLS certificates:

```bash
make keys
make certs
```

The generated files are stored in `secrets/` and are required by the Compose
application profile.

## Running the full system

Build and start the infrastructure, migrations, and all application services:

```bash
docker compose --profile app up -d --build --wait
```

The gateway is available at <http://localhost:8080>. Stop the system with:

```bash
docker compose --profile app down
```

To remove the local PostgreSQL data as well:

```bash
docker compose --profile app down -v
```

### Local development

Start only the infrastructure:

```bash
docker compose up -d
```

Then run a service from source, for example:

```bash
make run-wallet
```

Available source targets include `run-auth`, `run-transfer`,
`run-notification`, `run-gateway`, and `run-webhook`.

### Useful endpoints

| Component | URL |
| --- | --- |
| API gateway | http://localhost:8080 |
| Mailpit | http://localhost:8025 |
| Jaeger | http://localhost:16686 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

## Testing

```bash
make test
make test-integration
make test-race
```

`make test-integration` and `make test-race` require Docker.
