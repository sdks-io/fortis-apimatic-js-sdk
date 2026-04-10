
# Batch Risk Config

Batch Risk Config

*This model accepts additional fields of type unknown.*

## Structure

`BatchRiskConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `blindRefundTotalCount` | `number \| null \| undefined` | Optional | Blind Refund Total Count<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `blindRefundMaxAmount` | `number \| null \| undefined` | Optional | Blind Refund Max Amount<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "blind_refund_total_count": 110,
  "blind_refund_max_amount": 172,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

