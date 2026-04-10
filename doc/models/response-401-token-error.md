
# Response 401 Token Error

*This model accepts additional fields of type unknown.*

## Structure

`Response401TokenError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number \| undefined` | Optional | Response code |
| `error` | `string \| undefined` | Optional | Unauthorized |
| `message` | `string \| undefined` | Optional | Invalid token |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "statusCode": 401,
  "error": "Unauthorized",
  "message": "Invalid token",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

