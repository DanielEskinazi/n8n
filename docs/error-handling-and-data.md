# n8n Error Handling & Data Transformation

## Error Handling in Nodes

### NodeOperationError

Used for internal operational errors, validation failures, and configuration issues:

```typescript
new NodeOperationError(node: INode, error: Error | string | JsonObject, options?: NodeOperationErrorOptions)
```

**Input validation example:**
```typescript
const email = this.getNodeParameter("email", itemIndex);
if (email.indexOf("@") === -1) {
  throw new NodeOperationError(this.getNode(), "Invalid email address", {
    description: `The email '${email}' isn't valid`,
    itemIndex,
  });
}
```

### NodeApiError

For external API and service failures:

```typescript
new NodeApiError(node: INode, errorResponse: JsonObject, options?: NodeApiErrorOptions)
```

### Multi-Item Error Handling

```typescript
for (let i = 0; i < items.length; i++) {
  try {
    const result = await processItem(items[i]);
    returnData.push(result);
  } catch (error) {
    if (this.continueOnFail()) {
      returnData.push({
        json: { error: error.message },
        pairedItem: { item: i },
      });
      continue;
    }
    throw new NodeOperationError(this.getNode(), error as Error, {
      itemIndex: i,
    });
  }
}
```

## Error Trigger and Workflow Debugging

### Error Trigger Data Structure

When a workflow fails, the Error Trigger node receives:

```json
{
  "execution": {
    "id": "231",
    "url": "https://n8n.example.com/execution/231",
    "error": {
      "message": "Example Error Message",
      "stack": "Stacktrace"
    },
    "lastNodeExecuted": "Node With Error"
  },
  "workflow": {
    "id": "1",
    "name": "Example Workflow"
  }
}
```

### Error Workflow Configuration

Reference execution details:
```
$("Error Trigger").item.json["workflow"]["name"]
$("Error Trigger").item.json["execution"]["url"]
```

## Logging Configuration

### Environment Variables

```bash
export N8N_LOG_LEVEL=debug
export N8N_LOG_OUTPUT=console,file
export N8N_LOG_FILE_LOCATION=/home/jim/n8n/logs/n8n.log
export N8N_LOG_FILE_SIZE_MAX=50
export N8N_LOG_FILE_COUNT_MAX=60
```

### Custom Logging in Node Development

```javascript
import { LoggerProxy as Logger } from 'n8n-workflow';

Logger.info(`Polling trigger for workflow "${workflow.name}"`, {
  workflowName: workflow.name,
  workflowId: workflow.id
});
```

## Data Transformation and Mapping

### String Manipulation Functions

```javascript
toDateTime()      // replaces toDate()
parseJson()       // parse JSON strings
extractUrlPath()  // extract URL path components
toBoolean()       // convert strings to boolean
base64Encode()    // encode to Base64
base64Decode()    // decode from Base64
toJsonString()    // serialize objects/arrays to JSON
```

### Array Transformation with map()

```javascript
nums.map(num => num * 2)              // [12, 33, 16] => [24, 66, 32]
words.map(word => word.toUpperCase()) // ['hello', 'old', 'chap'] => ['HELLO', 'OLD', 'CHAP']
```

### Data Mapping via Drag-and-Drop

Generates expressions like `{{ $json.fruit }}` automatically.

## Item Linking and Execution Data

### Paired Item Metadata

```typescript
returnData.push({
  json: { error: error.message },
  pairedItem: { item: i }
});
```

### Custom Execution Data

```javascript
// Store single key-value pair
$execution.customData.set("user_email", "me@example.com");

// Store multiple pairs
$execution.customData.setAll({"user_email": "me@example.com", "id": 1234});

// Retrieve all stored data
$execution.customData.getAll();
```

## Data Structure and Access

### Webhook Body Structure

```json
{
  "headers": { "host": "n8n.instance.address" },
  "params": {},
  "query": {},
  "body": {
    "name": "Jim",
    "age": 30,
    "city": "New York"
  }
}
```

Extract specific fields: `{{ $json.body.city }}`

### Binary Data Handling

Convert to File node converts data into a file:
```
fileName: "=report_orderID_{{ $('If').item.json.orderID }}.json"
```

## Execution Data Management

### Save and Prune

```bash
export EXECUTIONS_DATA_SAVE_ON_ERROR=all
export EXECUTIONS_DATA_SAVE_ON_SUCCESS=none
export EXECUTIONS_DATA_PRUNE=true
export EXECUTIONS_DATA_MAX_AGE=168
export EXECUTIONS_DATA_PRUNE_MAX_COUNT=50000
```

## Multi-Item Processing Patterns

### Single Array to Multiple Items

```javascript
return $input.first().json.data.map(item => {
  return { json: item }
});
```

### Multiple Items to Single Aggregated Item

```javascript
return [{
  json: {
    data_object: $input.all().map(item => item.json)
  }
}];
```

## SQL Query Patterns

### Dynamic SQL IN Clauses

```sql
SELECT color, shirt_size FROM shirts WHERE shirt_size IN (
  {{ $json.input_shirt_sizes.map((i, pos) => "$" + (pos+1)).join(', ') }}
);
```

### Merge Node Custom Queries

```sql
SELECT * FROM input1 LEFT JOIN input2 ON input1.name = input2.id
```

## Troubleshooting

### Common Expression Errors

- Check node execution status before accessing data: `$("<node-name>").isExecuted`
- Avoid trailing periods: `$('If').item.json.` (wrong) vs `$('If').item.json.property` (correct)

### Python Data Type Inspection

```python
print(type(myData))
itemDict = item.json.to_py()  # Convert JsProxy objects to dictionaries
print(itemDict)
```
