
# File 5

*This model accepts additional fields of type unknown.*

## Structure

`File5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileName` | `string \| null \| undefined` | Optional | The file name including the extension |
| `content` | `string \| null \| undefined` | Optional | File contents as a base64 encoded string |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "file_name": "file_name6",
  "content": "content6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

