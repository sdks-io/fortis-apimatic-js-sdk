
# Broad Info 1

*This model accepts additional fields of type unknown.*

## Structure

`BroadInfo1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category` | [`Category \| undefined`](../../doc/models/category.md) | Optional | - |
| `description` | `string \| undefined` | Optional | Information to be broadcasted to the recipients. Accepted value length is maximum 4000 characters. This field is optional.<br><br>**Constraints**: *Maximum Length*: `4000` |
| `expireDate` | `string \| undefined` | Optional | The date after which the relevance of the broadcasted information (e.g., ceritifacte expiration dates) expires. The accepted value length is 8 characters. The accepted format is YYYYMMDD.<br><br>**Constraints**: *Maximum Length*: `8` |
| `severity` | [`Severity \| undefined`](../../doc/models/severity.md) | Optional | - |
| `recipients` | [`Recipients \| undefined`](../../doc/models/recipients.md) | Optional | - |
| `source` | [`Source \| undefined`](../../doc/models/source.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "category": "82",
  "description": "description6",
  "expire_date": "expire_date6",
  "severity": "03",
  "recipients": "01",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

