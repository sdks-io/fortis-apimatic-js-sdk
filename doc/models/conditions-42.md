
# Conditions 42

*This model accepts additional fields of type unknown.*

## Structure

`Conditions42`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`Method5 \| undefined`](../../doc/models/method-5.md) | Optional | - |
| `values` | [`Values6 \| undefined`](../../doc/models/values-6.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "oxor",
  "values": "accountvault_c2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

