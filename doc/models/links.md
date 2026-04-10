
# Links

Pagination page links

*This model accepts additional fields of type unknown.*

## Structure

`Links`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type2 \| undefined`](../../doc/models/type-2.md) | Optional | - |
| `first` | `string \| undefined` | Optional | Link to the first page |
| `previous` | `string \| undefined` | Optional | Link to the previous page |
| `next` | `string \| undefined` | Optional | Link to the next page |
| `last` | `string \| undefined` | Optional | Link to the last page |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "first": "/v1/endpoint?page[size]=10&page[number]=1",
  "previous": "/v1/endpoint?page[size]=10&page[number]=5",
  "next": "/v1/endpoint?page[size]=10&page[number]=7",
  "last": "/v1/endpoint?page[size]=10&page[number]=42",
  "type": "Links",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

