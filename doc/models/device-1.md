
# Device 1

*This model accepts additional fields of type unknown.*

## Structure

`Device1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `deviceBindingStatus` | [`DeviceBindingStatus \| undefined`](../../doc/models/device-binding-status.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "device_binding_status": "01",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

