
# Kyc Response Object

Array of KYC response objects.

*This model accepts additional fields of type unknown.*

## Structure

`KycResponseObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `value` | `string` | Required | KYC object value. |
| `type` | `string` | Required | KYC oject type.<br><br>**Constraints**: *Maximum Length*: `32` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "value": "KYC value.",
  "type": "KYC type",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

