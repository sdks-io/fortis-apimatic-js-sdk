
# Field 18

*This model accepts additional fields of type unknown.*

## Structure

`Field18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | id |
| `label` | `string \| undefined` | Optional | Label |
| `fieldType` | `string \| undefined` | Optional | Field Type |
| `position` | `string[] \| undefined` | Optional | Position<br><br>**Constraints**: *Minimum Items*: `1` |
| `required` | `boolean \| undefined` | Optional | Required |
| `readonly` | `boolean \| undefined` | Optional | Read Only |
| `visible` | `boolean \| undefined` | Optional | Visible |
| `value` | `string \| null \| undefined` | Optional | Value |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "transaction_amount",
  "label": "Header",
  "field_type": "heading",
  "position": [
    "1",
    "0",
    "1",
    "1"
  ],
  "required": true,
  "readonly": true,
  "visible": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

