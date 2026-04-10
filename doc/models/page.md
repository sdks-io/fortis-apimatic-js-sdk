
# Page

Use this field to specify paginate your results, by using page size and number. You can use one of the following methods:

> /endpoint?page={ "number": 1, "size": 50 }
> 
> /endpoint?page[number]=1&page[size]=50

*This model accepts additional fields of type unknown.*

## Structure

`Page`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `number \| undefined` | Optional | The current page number of the page to be retrieved.<br><br>**Constraints**: `>= 1` |
| `size` | `number \| undefined` | Optional | The maximum number of records ta will be returned per page.<br><br>**Constraints**: `>= 1`, `<= 5000` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "number": 1,
  "size": 50,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

