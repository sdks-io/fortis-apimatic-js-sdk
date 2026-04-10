
# Data 9

*This model accepts additional fields of type unknown.*

## Structure

`Data9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result \| undefined`](../../doc/models/result.md) | Optional | - |
| `status` | [`Status5 \| undefined`](../../doc/models/status-5.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "result": {
    "client_app_id": "client_app_id2",
    "dba_name": "dba_name4",
    "email": "email0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "status": {
    "response_code": "response_code0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

