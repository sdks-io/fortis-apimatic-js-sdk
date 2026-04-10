
# Conditions 4

*This model accepts additional fields of type unknown.*

## Structure

`Conditions4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`Method5 \| undefined`](../../doc/models/method-5.md) | Optional | - |
| `values` | [`Values4 \| undefined`](../../doc/models/values-4.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "oxor",
  "values": "token_api_id",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

