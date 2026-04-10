
# Merchant Risk Indicator

Contains purchase information

*This model accepts additional fields of type unknown.*

## Structure

`MerchantRiskIndicator`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `shipIndicator` | [`ShipIndicator \| undefined`](../../doc/models/ship-indicator.md) | Optional | - |
| `deliveryTimeframe` | [`DeliveryTimeframe \| undefined`](../../doc/models/delivery-timeframe.md) | Optional | - |
| `deliveryEmailAddress` | `string \| undefined` | Optional | For electronic delivery, the email address to which the merchandise was delivered. |
| `reorderItemsInd` | [`ReorderItemsInd \| undefined`](../../doc/models/reorder-items-ind.md) | Optional | - |
| `preOrderPurchaseInd` | [`PreOrderPurchaseInd \| undefined`](../../doc/models/pre-order-purchase-ind.md) | Optional | - |
| `preOrderDate` | `string \| undefined` | Optional | For a pre-ordered purchase, the expected date that the merchandise will be available. Date format must be YYYYMMDD. |
| `giftCardAmount` | `number \| undefined` | Optional | For prepaid or gift card purchase, the purchase amount total of prepaid or gift card(s) in major units (for example, USD 123.45 is 123). |
| `giftCardCurr` | `string \| undefined` | Optional | For prepaid or gift card purchase, the currency code of the card as defined in ISO 4217 except 955 - 964 and 999. |
| `giftCardCount` | `number \| undefined` | Optional | For prepaid or gift card purchase, total count of individual prepaid or gift cards/codes purchased.<br><br>**Constraints**: `>= 0`, `<= 99` |
| `transChar` | [`TransChar[] \| undefined`](../../doc/models/trans-char.md) | Optional | Available starting in EMV 3DS 2.3.1.1.  Indicates to the ACS specific transactions identified by the Merchant.<br><br>> 01 - Cryptocurrency transaction<br>> <br>> 02 - NFT transaction<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `2` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "delivery_email_address": "fortis@example.com",
  "ship_indicator": "05",
  "delivery_timeframe": "01",
  "reorder_items_ind": "01",
  "pre_order_purchase_ind": "01",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

