
# Response 416 Date Range

*This model accepts additional fields of type unknown.*

## Structure

`Response416DateRange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number \| undefined` | Optional | Response code |
| `error` | `string \| undefined` | Optional | Requested Range Not Satisfiable |
| `message` | `string \| undefined` | Optional | The "fieldDate" should be less or equal to "ISODate". |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "statusCode": 416,
  "error": "Requested Range Not Satisfiable",
  "message": "The \"startDate\" should be less or equal \"2019-08-20T03:00:00.000Z\".",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

