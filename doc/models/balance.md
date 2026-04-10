
# Balance

*This model accepts additional fields of type unknown.*

## Structure

`Balance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amountType` | `string \| null \| undefined` | Optional | The type of amount balance |
| `accountType` | `string \| null \| undefined` | Optional | The type of account balance |
| `amount` | `number \| null \| undefined` | Optional | The amount of balance |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 1000,
  "amount_type": "amount_type4",
  "account_type": "account_type6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

