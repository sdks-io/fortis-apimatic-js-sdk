
# Document

Array of document objects.

*This model accepts additional fields of type unknown.*

## Structure

`Document`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `documentName` | `string` | Required | Array of bank account objects.<br><br>**Constraints**: *Maximum Length*: `32` |
| `documentData` | `string` | Required | Base64 encoded document content.<br><br>> Base64 encoded document content. |
| `mimeType` | `string` | Required | Mime type of document.<br><br>**Constraints**: *Maximum Length*: `20` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "document_name": "ImportantDoc.txt",
  "document_data": "alskj;asijia;eiom;weirj;iomj",
  "mime_type": "application/json",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

