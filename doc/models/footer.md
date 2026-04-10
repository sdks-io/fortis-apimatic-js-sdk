
# Footer

Footer

*This model accepts additional fields of type unknown.*

## Structure

`Footer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `settings` | [`Settings \| undefined`](../../doc/models/settings.md) | Optional | - |
| `fields` | [`Field18[] \| undefined`](../../doc/models/field-18.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "settings": {
    "enabled": false,
    "columns": 202.28,
    "rows": 235.78,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "fields": [
    {
      "id": "id8",
      "label": "label8",
      "field_type": "field_type4",
      "position": [
        "position7",
        "position8",
        "position9"
      ],
      "required": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id8",
      "label": "label8",
      "field_type": "field_type4",
      "position": [
        "position7",
        "position8",
        "position9"
      ],
      "required": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id8",
      "label": "label8",
      "field_type": "field_type4",
      "position": [
        "position7",
        "position8",
        "position9"
      ],
      "required": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

