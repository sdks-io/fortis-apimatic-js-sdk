
# V1 Recurrings Skip Payment Request

*This model accepts additional fields of type unknown.*

## Structure

`V1RecurringsSkipPaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `skipCount` | `number` | Required | Skip Count<br><br>**Constraints**: `>= 1`, `<= 99` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "skip_count": 7,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

