
# Pricing Element

Array of pricing items from template to be changed.

*This model accepts additional fields of type unknown.*

## Structure

`PricingElement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `itemId` | `number` | Required | Item ID.<br><br>**Constraints**: `>= 0` |
| `itemValue` | `number` | Required | Item value.<br><br>**Constraints**: `>= 0` |
| `itemTerm` | `number` | Required | Item term.<br><br>**Constraints**: `>= 0` |
| `itemDescription` | `string \| null \| undefined` | Optional | Item desciption.<br><br>**Constraints**: *Maximum Length*: `100` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "item_id": 5,
  "item_value": 1.5,
  "item_term": 2,
  "item_description": "AVS fee.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

