
# Address 81

Array of merchant addresses.

*This model accepts additional fields of type unknown.*

## Structure

`Address81`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `addressLine1` | `string` | Required | Line 1 of address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `addressLine2` | `string \| null \| undefined` | Optional | Line 2 of address.<br><br>**Constraints**: *Maximum Length*: `20` |
| `city` | `string` | Required | City of address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `stateProvince` | `string` | Required | State or province of address.<br><br>**Constraints**: *Maximum Length*: `2` |
| `postalCode` | `string` | Required | Postal code of address.<br><br>**Constraints**: *Maximum Length*: `10` |
| `countryCode` | `string` | Required | Country of address.<br><br>**Constraints**: *Maximum Length*: `2` |
| `addressType` | [`AddressType`](../../doc/models/address-type.md) | Required | **Constraints**: *Maximum Length*: `20` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "address_line_1": "121 E Main",
  "address_line_2": "Apt 707",
  "city": "Dallas",
  "state_province": "TX",
  "postal_code": "75087",
  "country_code": "US",
  "address_type": "corporate",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

