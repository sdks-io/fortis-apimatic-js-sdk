
# V1 Recurrings Defer Payment Request

*This model accepts additional fields of type unknown.*

## Structure

`V1RecurringsDeferPaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `deferCount` | `number` | Required | Defer Count<br><br>**Constraints**: `>= 1`, `<= 99` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "defer_count": 5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

