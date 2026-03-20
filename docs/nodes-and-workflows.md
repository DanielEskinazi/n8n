# n8n Nodes & Workflow Building

## Node Development & TypeScript Imports

### Core Type Imports

For declarative-style nodes, import from n8n-workflow:
```typescript
import { NodeConnectionTypes } from 'n8n-workflow';
import type { INodeType, INodeTypeDescription } from 'n8n-workflow';
```

Programmatic-style nodes require additional interfaces:
```typescript
import type {
  IDataObject,
  IExecuteFunctions,
  IHttpRequestOptions,
  INodeExecutionData,
  INodeType,
  INodeTypeDescription,
} from 'n8n-workflow';
```

### Node Class Structure

Implement the `INodeType` interface with a description property:
```typescript
export class NasaPics implements INodeType {
  description: INodeTypeDescription = {
    properties: [
      // Resources and operations configuration
    ]
  };
}
```

### Node Configuration Properties

```typescript
displayName: 'NodeName',
name: 'nodeName',
icon: 'file:icon.svg',
group: ['transform'],
version: 1,
inputs: [NodeConnectionTypes.Main],
outputs: [NodeConnectionTypes.Main],
credentials: [{name: 'apiKey', required: true}]
```

## Credential Configuration

### API Key Authentication Example

```typescript
export class FriendGridApi implements ICredentialType {
  name = 'friendGridApi';
  displayName = 'FriendGrid API';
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
      baseURL: 'https://api.sendgrid.com/v3',
      url: '/marketing/contacts',
    },
  };
}
```

## Workflow Building & Resources

### Resource Definition

```typescript
{
  displayName: 'Resource',
  name: 'resource',
  type: 'options',
  options: [{name: 'Contact', value: 'contact'}],
  default: 'contact',
  noDataExpression: true,
  required: true,
}
```

### Operations with Routing

```typescript
{
  displayName: 'Operation',
  name: 'operation',
  type: 'options',
  displayOptions: {show: {resource: ['resource_name']}},
  options: [{
    name: 'Get',
    value: 'get',
    routing: {
      request: {
        method: 'GET',
        url: '=/path/{{$value}}/photos',
      },
    },
  }],
}
```

### Date/Time Parameters with Query Strings

```typescript
{
  displayName: 'Date',
  name: 'marsRoverDate',
  type: 'dateTime',
  routing: {
    request: {
      qs: {
        earth_date: '={{ new Date($value).toISOString().substr(0,10) }}',
      },
    },
  },
}
```

### HTML Editor UI Element

```javascript
{
  displayName: 'HTML Template',
  name: 'html',
  type: 'string',
  typeOptions: {editor: 'htmlEditor'},
  description: 'HTML template to render',
  noDataExpression: true,
}
```

## Expressions & Data Access

### Basic Node Data Access

```
$("NodeName").first()     // First item only
$("NodeName").item        // Single item
$("NodeName").all()       // All items as array
$("NodeName").last()      // Most recent item
```

### JSON Property References

```
{{ $json.propertyName }}
{{ $json["classType"] }}
```

### Workflow Metadata Access

```
{{ $workflow.id }}
{{ $workflow.name }}
{{ $workflow.active }}
```

### Execution Context ($exec)

- `$exec.id` - Current execution ID (read-only)
- `$exec.mode` - 'test', 'production', or 'evaluation' (read-only)
- `$exec.resumeUrl` - Webhook URL for resuming paused workflows (read-only)
- `$exec.resumeFormUrl` - Form URL for Wait node (read-only)
- `$exec.customData` - Custom execution data (read/write)

### Sub-workflow Values

```
{{ $('Execute Sub-workflow Trigger').item.json.myCustomValue }}
```

### Conditional Logic

```
$if(condition, "true", "false")
condition ? true : false
$ifEmpty(value, defaultValue)
```

### Personalized Messages

```
Hi {{ $json.customer_name }}. Your description is: {{ $json.customer_description }}
```

### Node Execution Status Check

```javascript
$("<node-name>").isExecuted
```

### Input Parameters Reference

```javascript
{{ $input.params }}
```

### Variables and Secrets

```javascript
$vars.<variable-name>           // Access custom environment variables
$json                           // Current node's input data
$parameter                      // Node's configuration settings
$prevNode                       // Information about source node
$now                            // Current timestamp
$runIndex                       // Execution run index
{{ $secrets.<vault-name>.<secret-name> }}  // External secrets
```

## Function Node Operations

### Batch Processing with Calculations

```javascript
let totalBooked = items.length;
let bookedSum = 0;

for(let i=0; i < items.length; i++) {
  bookedSum = bookedSum + items[i].json.orderPrice;
}
return [{json:{totalBooked, bookedSum}}]
```

## Workflow Configuration Structure

### Complete Workflow JSON Schema

Workflows contain metadata, nodes array with parameters/position/credentials, and connections object mapping node outputs to inputs. Each node includes id, name, type, typeVersion, position coordinates, optional credentials references, and node-specific parameters.

### Merge Operations

```json
{
  "parameters": {
    "mode": "combine",
    "mergeByFields": {
      "values": [
        {"field1": "name", "field2": "name"}
      ]
    }
  },
  "type": "n8n-nodes-base.merge",
  "typeVersion": 2.1
}
```

## Webhook Node Configuration

- Supports dynamic path parameters: `/:organizationId/users/:userId`
- Authentication methods: None, Basic auth, Header auth, JWT
- Response options: Immediate, on completion, custom, or streaming
- Maximum payload: 16MB (adjustable with `N8N_PAYLOAD_SIZE_MAX`)

## Project Setup & Build

### Clone Node Starter Repository

```shell
git clone https://github.com/<organization>/<repo-name>.git n8n-nodes-projectname
cd n8n-nodes-projectname
```

### Install Dependencies & Build

```shell
npm i
n8n-node build
```

### Register Nodes & Credentials in package.json

```json
{
  "name": "n8n-nodes-packagename",
  "n8n": {
    "n8nNodesApiVersion": 1,
    "credentials": ["dist/credentials/ApiName.credentials.js"],
    "nodes": ["dist/nodes/NodeFolder/NodeName.node.js"]
  }
}
```

### Node Metadata (Codex JSON)

```json
{
  "node": "n8n-nodes-base.NodeName",
  "nodeVersion": "1.0",
  "codexVersion": "1.0",
  "categories": ["Miscellaneous"],
  "resources": {
    "credentialDocumentation": [{"url": ""}],
    "primaryDocumentation": [{"url": ""}]
  }
}
```
