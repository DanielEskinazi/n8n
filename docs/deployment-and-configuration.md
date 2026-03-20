# n8n Deployment & Configuration

## Deployment Platforms

### Google Cloud Run

**Easy Mode (Demo)**: In-memory storage, data lost on scale-to-zero. Set `N8N_ENDPOINT_HEALTH=health` to avoid conflicts with Cloud Run's reserved `/healthz`.

**Production Setup**: Requires PostgreSQL, encryption keys, service accounts. Steps:
- `gcloud auth login`
- Enable APIs: Cloud Run, Cloud SQL Admin, Secret Manager
- Create PostgreSQL 13 instance on Cloud SQL
- Deploy with environment variables and secrets

### Kubernetes (GKE & AWS)

Deploy using official manifests from `n8n-hosting` repository:

```shell
git clone https://github.com/n8n-io/n8n-hosting.git
cd n8n-hosting/kubernetes
kubectl apply -f .
```

Features: PersistentVolumeClaim, resource limits (250Mi request, 500Mi limit), AWS gp3 storage class support.

### Docker & Docker Compose

**Basic Docker Run:**
```bash
docker run -it --rm -p 5678:5678 -e N8N_TEMPLATES_ENABLED=false docker.n8n.io/n8nio/n8n
```

**Docker Compose with Traefik**: Full production setup with automatic SSL/TLS via Let's Encrypt, reverse proxy routing, and security headers.

### npm Installation

```bash
pnpm dev          # Development mode with auto-reload
pnpm start        # Production mode
```

Use cloudflared tunnel for webhook exposure during local development.

## Environment Variable Configuration

### Database (PostgreSQL)

```bash
DB_TYPE=postgresdb
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_HOST=postgresdb
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=<password>
DB_POSTGRESDB_SCHEMA=n8n
```

Optional SSL: `DB_POSTGRESDB_SSL_CA`, `DB_POSTGRESDB_SSL_CERT`, `DB_POSTGRESDB_SSL_KEY`, `DB_POSTGRESDB_SSL_REJECT_UNAUTHORIZED`

### Redis & Queue Mode

```bash
EXECUTIONS_MODE=queue
QUEUE_BULL_REDIS_HOST=localhost
QUEUE_BULL_REDIS_PORT=6379
QUEUE_BULL_REDIS_USERNAME=<username>
QUEUE_BULL_REDIS_PASSWORD=<password>
QUEUE_BULL_REDIS_DB=0
QUEUE_BULL_REDIS_TIMEOUT_THRESHOLD=10000
QUEUE_HEALTH_CHECK_ACTIVE=true
```

### OAuth & Security URLs

```bash
SERVICE_URL=https://n8n-12345678.us-west1.run.app  # Full n8n service URL
N8N_HOST=<host>                                      # Host from SERVICE_URL
WEBHOOK_URL=<public-webhook-url>                     # Public webhook URL
N8N_EDITOR_BASE_URL=<editor-url>                     # Front-end editor base URL
```

**OAuth Redirect URI Pattern:** `https://<your-n8n-url>/rest/oauth2-credential/callback`

### Execution & Performance

```bash
EXECUTIONS_DATA_SAVE_ON_ERROR=all
EXECUTIONS_DATA_SAVE_ON_SUCCESS=none
EXECUTIONS_DATA_SAVE_ON_PROGRESS=false
EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS=false
N8N_CONCURRENCY_PRODUCTION_LIMIT=20
EXECUTIONS_TIMEOUT=3600
EXECUTIONS_TIMEOUT_MAX=7200
N8N_GRACEFUL_SHUTDOWN_TIMEOUT=30
```

### External Storage (S3)

```bash
N8N_EXTERNAL_STORAGE_S3_HOST=s3.us-east-1.amazonaws.com
N8N_EXTERNAL_STORAGE_S3_BUCKET_NAME=<bucket>
N8N_EXTERNAL_STORAGE_S3_BUCKET_REGION=<region>
N8N_EXTERNAL_STORAGE_S3_ACCESS_KEY=<key>
N8N_EXTERNAL_STORAGE_S3_ACCESS_SECRET=<secret>
```

### Reverse Proxy

```bash
WEBHOOK_URL=https://n8n.example.com/
N8N_PROXY_HOPS=1
N8N_PROTOCOL=https
```

### Logging & Monitoring

```bash
N8N_LOG_LEVEL=debug
N8N_LOG_OUTPUT=console,file
N8N_LOG_FILE_LOCATION=/path/to/logs/n8n.log
N8N_LOG_FILE_SIZE_MAX=50
N8N_LOG_FILE_COUNT_MAX=60
N8N_METRICS=true
N8N_ENDPOINT_HEALTH=health
```

### Privacy & Features

```bash
N8N_DIAGNOSTICS_ENABLED=false
N8N_VERSION_NOTIFICATIONS_ENABLED=false
N8N_TEMPLATES_ENABLED=false
N8N_PUBLIC_API_DISABLED=true
N8N_PUBLIC_API_SWAGGERUI_DISABLED=true
```

### Credentials & Encryption

```bash
N8N_ENCRYPTION_KEY=<encryption-key>
CREDENTIALS_OVERWRITE_ENDPOINT=send-credentials
CREDENTIALS_OVERWRITE_DATA_FILE=/path/to/credentials
```

### Custom Configuration

```bash
N8N_CUSTOM_EXTENSIONS=/path/to/custom-nodes
GENERIC_TIMEZONE=Europe/Berlin
VUE_APP_URL_BASE_API=https://n8n.example.com/
```

## Configuration Methods

### Method 1: Environment Variables (Shell)
```bash
export <variable>=<value>          # Bash
set <variable>=<value>             # cmd.exe
$env:<variable>=<value>            # PowerShell
```

### Method 2: Docker Run
```bash
docker run -e VARIABLE_NAME=value docker.n8n.io/n8nio/n8n
```

### Method 3: Docker Compose
```yaml
n8n:
  environment:
    - VARIABLE_NAME=value
```

### Method 4: .env File
```
DOMAIN_NAME=example.com
SUBDOMAIN=n8n
GENERIC_TIMEZONE=Europe/Berlin
SSL_EMAIL=user@example.com
```

### Method 5: _FILE Suffix (Secrets)
```bash
DB_POSTGRESDB_PASSWORD_FILE=/run/secrets/db_password
N8N_ENCRYPTION_KEY_FILE=/path/to/encryption_key
```

## Reverse Proxy & SSL Setup

### Caddy Configuration
```
n8n.example.com {
    reverse_proxy n8n:5678 {
      flush_interval -1
    }
}
```

### Docker Compose with Traefik
Includes automatic SSL/TLS via Let's Encrypt, security headers (HSTS, X-Frame-Options, Content-Type nosniff), service routing and load balancing.

## Health Checks & Monitoring

- `/healthz` - Always enabled on main server
- `/metrics` - Disabled by default
- Queue mode workers: Health check disabled by default

```bash
QUEUE_HEALTH_CHECK_ACTIVE=true
N8N_METRICS=true
N8N_ENDPOINT_HEALTH=custom-path
```

## Common Deployment Patterns

### Production Google Cloud Run with Database
Cloud SQL PostgreSQL + encryption keys via Secret Manager + manual scaling.

### Queue Mode (Distributed Processing)
Main instance generates executions; workers process via Redis queue. All workers need identical `N8N_ENCRYPTION_KEY`.

### Local Development with Tunnel
Use cloudflared to expose local n8n for webhook testing.

### Multi-Tenant Setup
Configure webhook paths with variables: `/:tenantId/data` for tenant-specific routing.
