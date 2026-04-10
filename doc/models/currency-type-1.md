
# Currency Type 1

*This model accepts additional fields of type unknown.*

## Structure

`CurrencyType1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| null \| undefined` | Optional | ID |
| `title` | `string \| undefined` | Optional | Title |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": 50,
  "title": "Sample Title",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

