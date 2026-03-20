# n8n REST API Reference

## API Overview

The n8n REST API provides programmatic access to n8n's workflow automation platform, allowing you to manage workflows, executions, credentials, and other resources.

### Base URLs

**n8n Cloud:**
```
https://{instance}.app.n8n.cloud/api/v1
```

**Self-Hosted:**
```
{url}/api/v1
```

## Authentication

All API requests require the `X-N8N-API-KEY` header with a valid API key:

```bash
curl -X 'GET' \
  '<N8N_HOST>:<N8N_PORT>/<N8N_PATH>/api/v<version>/workflows?active=true' \
  -H 'accept: application/json' \
  -H 'X-N8N-API-KEY: <your-api-key>'
```

## Workflows API

### GET /api/v{version}/workflows

Retrieves paginated workflow list with cursor-based pagination. Defaults to 100 results per page; maximum is 250.

**Query Parameters:**
- `active` (boolean) - Filter by active status
- `limit` (integer) - Results per page (default: 100, max: 250)
- `cursor` (string) - Token for next page

**Response includes:**
- `data` array of workflow objects
- `nextCursor` string for pagination

### POST /rest/workflows

Creates a new workflow. Request body must contain complete workflow JSON with nodes, connections, and metadata.

**Request fields:**
- `name` (string) - Required
- `nodes` (array) - Required
- `connections` (object) - Required
- `active`, `settings`, `staticData`, `tags` - Optional

### GET /rest/workflows/{id}

Retrieves the JSON definition of a specific workflow by ID.

### PATCH /rest/workflows/{id}

Updates workflow status. Set `"active": true` to publish/activate.

## Credentials API

### POST /rest/credentials

Creates service credentials for workflow nodes.

**Request body:**
```json
{
  "name": "MyAirtable",
  "type": "airtableApi",
  "nodesAccess": [
    {"nodeType": "n8n-nodes-base.airtable"}
  ],
  "data": {"apiKey": "q12we34r5t67yu"}
}
```

**Response includes:**
- `id` - Credential ID
- `createdAt`, `updatedAt` - Timestamps
- `nodesAccess` - Node access configuration

### Credential Schema Access

Get credential schemas at: `N8N_HOST:N8N_PORT/N8N_PATH/api/v<version>/credentials/schema/{credentialTypeName}`

## Health & Monitoring Endpoints

### GET /health
Health check endpoint to verify API availability and operational status. Returns HTTP 200 with status.

### GET /healthz
Basic health check verifying instance reachability without database checks.

### GET /healthz/readiness
Readiness check verifying both reachability and database connectivity. Returns 200 only when ready.

### GET /metrics
Provides detailed instance status (self-hosted only; disabled by default).

## Source Control API

### POST /api/v1/source-control/pull
Triggers Git repository pull to n8n instance for CI/CD automation.

```bash
curl --request POST \
  --location '<YOUR-INSTANCE-URL>/api/v1/source-control/pull' \
  --header 'X-N8N-API-KEY: <YOUR-API-KEY>' \
  --data '{"force": true}'
```

## Security Configuration

Disable public API access:
```bash
export N8N_PUBLIC_API_DISABLED=true
```

Disable API playground:
```bash
export N8N_PUBLIC_API_SWAGGERUI_DISABLED=true
```

## Credential Overwrites

Configure endpoint:
```bash
export CREDENTIALS_OVERWRITE_ENDPOINT=send-credentials
```

Apply credentials with authentication token:
```bash
curl -H "Authorization: Bearer secure-token" \
  --data @oauth-credentials.json \
  http://localhost:5678/send-credentials
```

## API Documentation

The API documentation is generated from the OpenAPI specification and provides detailed endpoint descriptions, request/response schemas, parameter documentation, code examples, and error responses.

OpenAPI spec available at: `/api/v1/openapi.yml`
