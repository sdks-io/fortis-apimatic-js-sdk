
# Ui Prefs

Ui Prefs

*This model accepts additional fields of type unknown.*

## Structure

`UiPrefs`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `entryPage` | `string \| null \| undefined` | Optional | Ui Prefs Entry Page |
| `pageSize` | `number \| null \| undefined` | Optional | Ui Prefs Page Size<br><br>**Constraints**: `>= 0`, `<= 99` |
| `reportExportType` | `unknown \| undefined` | Optional | - |
| `processMethod` | `unknown \| undefined` | Optional | - |
| `defaultTerminal` | `string \| null \| undefined` | Optional | Ui Prefs Default Termianl<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "entry_page": "dashboard",
  "page_size": 2,
  "default_terminal": "11e95f8ec39de8fbdb0a4f1a",
  "report_export_type": {
    "key1": "val1",
    "key2": "val2"
  },
  "process_method": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

