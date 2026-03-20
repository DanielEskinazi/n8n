# n8n Integrations & Credentials

## Credential Management Overview

n8n supports multiple authentication methods: API keys, OAuth2, Basic Auth, Bearer tokens, and custom headers.

### Creating Credentials via REST API

```
POST /rest/credentials
```

Request body:
```json
{
  "name": "MyAirtable",
  "type": "airtableApi",
  "nodesAccess": [
    {"nodeType": "n8n-nodes-base.airtable"}
  ],
  "data": {"apiKey": "your-api-key"}
}
```

## Authentication Methods

### Header-Based Authentication

```
Authorization: Bearer {{$credentials.authToken}}
```

### Query String Parameters

```
token: {{$credentials.token}}
```

### Body-Based Authentication

Credentials embedded in request bodies for services requiring form-data or JSON payloads.

### Basic Authentication

Standard HTTP Basic Auth using the `auth` property with username and password.

## OAuth2 Configuration

### Redirect URI Setup

Pattern: `<YOUR-N8N-URL>/rest/oauth2-credential/callback`

Example: `https://n8n-12345678.us-west1.run.app/rest/oauth2-credential/callback`

### Credential Overwrites

```bash
CREDENTIALS_OVERWRITE_ENDPOINT=send-credentials
CREDENTIALS_OVERWRITE_PERSISTENCE=true  # Store encrypted in DB, broadcast to workers
```

Overwrites can include OAuth `clientId` and `clientSecret` for services like Asana and GitHub.

### Environment Configuration for OAuth

Set `WEBHOOK_URL` for OAuth callbacks. For local development with services that don't accept localhost (e.g., GetResponse), use ngrok:
```bash
ngrok http 5678
```

## Supported Services

### Major Integrations

| Service | Credential Type | Auth Method |
|---------|----------------|-------------|
| Airtable | airtableApi | API Key |
| Gmail | gmailOAuth2 | OAuth2 |
| Google Drive | googleDriveOAuth2Api | OAuth2 |
| Google Sheets | - | OAuth2 (drive.file, spreadsheets scopes) |
| SendGrid/FriendGrid | friendGridApi | API Key (Bearer) |
| Asana | - | OAuth2 / API credentials |
| GitHub | - | OAuth2 |
| NASA APOD | - | API Key |
| Microsoft Entra ID | - | Tenant-based with cloud env support |
| GetResponse | - | OAuth2 (requires public callback URL) |
| Wise | - | RSA key pair (SCA) |
| MySQL | - | Connection credentials |

### Microsoft Entra ID Cloud Environments

Supports standard, US Government, US Government DOD, and China tenants, each with specific Microsoft Graph API base URL.

## Dynamic Credentials via Webhooks

Workflows can accept credentials through webhook payloads:

```
credentials: {{$json.userCredentials}}
```

Enables multi-user credential management without hardcoding.

## Custom Node Credential Development

Using TypeScript interfaces:

```typescript
export class MyApi implements ICredentialType {
  name = 'myApi';
  displayName = 'My API';
  properties: INodeProperties[] = [{
    displayName: 'API Key',
    name: 'apiKey',
    type: 'string',
    default: '',
  }];
  authenticate: IAuthenticateGeneric = {
    type: 'generic',
    properties: {
      headers: {
        Authorization: '=Bearer {{$credentials.apiKey}}',
      },
    },
  };
  test: ICredentialTestRequest = {
    request: {
      baseURL: 'https://api.example.com/v1',
      url: '/test',
    },
  };
}
```

## External Secrets Integration

Access secrets from external vaults at runtime:

```
{{ $secrets.<vault-name>.<secret-name> }}
```

## Community Nodes

Install community-developed nodes to extend n8n's capabilities. Register in `package.json`:

```json
{
  "n8n": {
    "n8nNodesApiVersion": 1,
    "credentials": ["dist/credentials/ApiName.credentials.js"],
    "nodes": ["dist/nodes/NodeFolder/NodeName.node.js"]
  }
}
```
