
# Response Apple Pay Validate Merchant

## Structure

`ResponseApplePayValidateMerchant`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type136Enum \| undefined`](../../doc/models/type-136-enum.md) | Optional | Resource Type<br><br>**Default**: `Type136Enum.ApplePayValidateMerchant` |
| `data` | [`Data37 \| undefined`](../../doc/models/data-37.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "ApplePayValidateMerchant",
  "data": {
    "merchantSession": "merchantSession0"
  }
}
```

