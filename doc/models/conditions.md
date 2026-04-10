
# Conditions

*This model accepts additional fields of type unknown.*

## Structure

`Conditions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`Method \| undefined`](../../doc/models/method.md) | Optional | - |
| `values` | [`Values \| undefined`](../../doc/models/values.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "xor",
  "values": "account_vault_id",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

