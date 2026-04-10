
# Response 412 Error

*This model accepts additional fields of type unknown.*

## Structure

`Response412Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string \| undefined` | Optional | - |
| `id` | `string \| undefined` | Optional | - |
| `statusCode` | `number \| undefined` | Optional | Response code |
| `title` | `string \| undefined` | Optional | Error description |
| `detail` | `string \| undefined` | Optional | Error details |
| `meta` | [`Meta \| undefined`](../../doc/models/meta.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "clj4ge1234004t9ptdoz34567",
  "id": "clj4ge1234004t9ptdoz34567",
  "statusCode": 412,
  "title": "Precondition Failed",
  "detail": "\"fieldName\" is required",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

