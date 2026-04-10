
# V1 Wallet Provider Merchant Details Request

*This model accepts additional fields of type unknown.*

## Structure

`V1WalletProviderMerchantDetailsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantOrigin` | `string` | Required | Domain name where the Apple or Google pay button is or will be displayed. Full domain name including subdomain. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "merchantOrigin": "dev.pay.site",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

