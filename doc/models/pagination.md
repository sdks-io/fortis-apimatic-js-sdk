
# Pagination

Pagination info

*This model accepts additional fields of type unknown.*

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type3 \| undefined`](../../doc/models/type-3.md) | Optional | - |
| `totalCount` | `number \| undefined` | Optional | Total records count |
| `pageCount` | `number \| undefined` | Optional | Total page count |
| `pageNumber` | `number \| undefined` | Optional | Current page |
| `pageSize` | `number \| undefined` | Optional | Page size |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "total_count": 423,
  "page_count": 42,
  "page_number": 6,
  "page_size": 10,
  "type": "Pagination",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

