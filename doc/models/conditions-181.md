
# Conditions 181

*This model accepts additional fields of type unknown.*

## Structure

`Conditions181`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`Method53 \| undefined`](../../doc/models/method-53.md) | Optional | - |
| `values` | [`Values51 \| undefined`](../../doc/models/values-51.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "and",
  "values": "routing_number",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

