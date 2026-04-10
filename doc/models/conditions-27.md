
# Conditions 27

*This model accepts additional fields of type unknown.*

## Structure

`Conditions27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`Method \| undefined`](../../doc/models/method.md) | Optional | - |
| `values` | [`Values99 \| undefined`](../../doc/models/values-99.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "xor",
  "values": "previous_transaction_id",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

