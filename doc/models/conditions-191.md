
# Conditions 191

*This model accepts additional fields of type unknown.*

## Structure

`Conditions191`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`Method53 \| undefined`](../../doc/models/method-53.md) | Optional | - |
| `values` | [`Values58 \| undefined`](../../doc/models/values-58.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "and",
  "values": "account_number",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

