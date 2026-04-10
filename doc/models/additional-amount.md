
# Additional Amount

*This model accepts additional fields of type unknown.*

## Structure

`AdditionalAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `unknown \| undefined` | Optional | - |
| `amount` | `number \| null \| undefined` | Optional | The amount of additional amount. |
| `accountType` | `unknown \| undefined` | Optional | - |
| `currency` | `number \| null \| undefined` | Optional | Currency Code |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 10,
  "currency": 840.0,
  "type": {
    "key1": "val1",
    "key2": "val2"
  },
  "account_type": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

