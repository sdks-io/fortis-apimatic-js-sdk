
# Resources

Resource Information on `expand`

*This model accepts additional fields of type unknown.*

## Structure

`Resources`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `string \| undefined` | Optional | Resource Title<br><br>**Constraints**: *Maximum Length*: `64` |
| `priv` | `string \| null \| undefined` | Optional | Priv<br><br>**Constraints**: *Maximum Length*: `64` |
| `resourceName` | `string \| undefined` | Optional | Resource Name<br><br>**Constraints**: *Maximum Length*: `64` |
| `id` | `number \| undefined` | Optional | Resource ID |
| `lastUsedDate` | `number \| null \| undefined` | Optional | Last Used Date |
| `createdTs` | `number \| null \| undefined` | Optional | Created Time Stamp |
| `modifiedTs` | `number \| null \| undefined` | Optional | Modified Time Stamp |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "title": "My terminal",
  "resource_name": "v2.addons.iframe.get",
  "id": 5693,
  "last_used_date": 1422040992,
  "created_ts": 1422040992,
  "modified_ts": 1422040992,
  "priv": "priv0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

