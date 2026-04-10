
# Device

Contains device information.

Available for supporting EMV 3DS 2.3.1 and later versions.

*This model accepts additional fields of type unknown.*

## Structure

`Device`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `deviceBindingStatus` | [`DeviceBindingStatus \| undefined`](../../doc/models/device-binding-status.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "device_binding_status": "38",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

