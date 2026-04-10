
# Conditions 18

*This model accepts additional fields of type unknown.*

## Structure

`Conditions18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`Method \| undefined`](../../doc/models/method.md) | Optional | - |
| `values` | [`Values50 \| undefined`](../../doc/models/values-50.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "xor",
  "values": "account_number",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

