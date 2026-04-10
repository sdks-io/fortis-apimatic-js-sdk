
# Response Transaction

*This model accepts additional fields of type unknown.*

## Structure

`ResponseTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type110 \| undefined`](../../doc/models/type-110.md) | Optional | - |
| `data` | [`Data27 \| undefined`](../../doc/models/data-27.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "Transaction",
  "data": {
    "additional_amounts": [
      {
        "type": {
          "key1": "val1",
          "key2": "val2"
        },
        "amount": 6,
        "account_type": {
          "key1": "val1",
          "key2": "val2"
        },
        "currency": 154.64,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "type": {
          "key1": "val1",
          "key2": "val2"
        },
        "amount": 6,
        "account_type": {
          "key1": "val1",
          "key2": "val2"
        },
        "currency": 154.64,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "billing_address": {
      "city": "city2",
      "state": "state6",
      "postal_code": "postal_code0",
      "street": "street8",
      "phone": "phone2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "checkin_date": "checkin_date2",
    "checkout_date": "checkout_date4",
    "clerk_number": "clerk_number4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

