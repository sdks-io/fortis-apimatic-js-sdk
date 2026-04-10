
# Response 417 Filter Channels

*This model accepts additional fields of type unknown.*

## Structure

`Response417FilterChannels`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number \| undefined` | Optional | Response code |
| `error` | `string \| undefined` | Optional | Expectation Failed |
| `message` | `string \| undefined` | Optional | Channel filters are not set for this project |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "statusCode": 417,
  "error": "Expectation Failed",
  "message": "Channel filters are not set for this project",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

