
# Settings

*This model accepts additional fields of type unknown.*

## Structure

`Settings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `enabled` | `boolean \| undefined` | Optional | Enabled |
| `columns` | `number \| undefined` | Optional | Columns |
| `rows` | `number \| undefined` | Optional | Rows |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "enabled": true,
  "columns": 1.0,
  "rows": 1.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

