
# Changelog

*This model accepts additional fields of type unknown.*

## Structure

`Changelog`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | Change Log ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `createdTs` | `number \| null \| undefined` | Optional | Created Time Stamp |
| `action` | `string \| null \| undefined` | Optional | Action<br><br>**Constraints**: *Maximum Length*: `255` |
| `model` | `string \| null \| undefined` | Optional | Model<br><br>**Constraints**: *Maximum Length*: `255` |
| `modelId` | `string \| null \| undefined` | Optional | Model ID<br><br>**Constraints**: *Maximum Length*: `255` |
| `userId` | `string \| null \| undefined` | Optional | User ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `changelogDetails` | [`ChangelogDetail[] \| undefined`](../../doc/models/changelog-detail.md) | Optional | Change Log Details |
| `user` | [`User4 \| undefined`](../../doc/models/user-4.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "11e95f8ec39de8fbdb0a4f1a",
  "created_ts": 1422040992,
  "action": "CREATE",
  "model": "TransactionRequest",
  "model_id": "11ec829598f0d4008be9aba4",
  "user_id": "11e95f8ec39de8fbdb0a4f1a",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

