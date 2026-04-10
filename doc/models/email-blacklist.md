
# Email Blacklist

Email Blacklist Information on `expand`

*This model accepts additional fields of type unknown.*

## Structure

`EmailBlacklist`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| null \| undefined` | Optional | Blacklist ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `isBlacklisted` | `boolean \| undefined` | Optional | isBlacklisted |
| `detail` | `boolean \| undefined` | Optional | Contact Id |
| `createdTs` | `number \| null \| undefined` | Optional | Created Time Stamp |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "11e95f8ec39de8fbdb0a4f1a",
  "isBlacklisted": true,
  "detail": true,
  "created_ts": 1422040992,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

