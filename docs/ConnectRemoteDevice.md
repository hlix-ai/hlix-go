# ConnectRemoteDevice

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ConnectRemoteDeviceOneOf](ConnectRemoteDeviceOneOf.md) | `challenge`, `proof`, `role` |
| [ConnectRemoteDeviceOneOf1](ConnectRemoteDeviceOneOf1.md) | `role` |
| [ConnectRemoteDeviceOneOf2](ConnectRemoteDeviceOneOf2.md) | `role` |
| [ConnectRemoteDeviceOneOf3](ConnectRemoteDeviceOneOf3.md) | `role` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ConnectRemoteDeviceOneOf` | `*ConnectRemoteDeviceOneOf` |
| `ConnectRemoteDeviceOneOf1` | `*ConnectRemoteDeviceOneOf1` |
| `ConnectRemoteDeviceOneOf2` | `*ConnectRemoteDeviceOneOf2` |
| `ConnectRemoteDeviceOneOf3` | `*ConnectRemoteDeviceOneOf3` |

## Methods

### ConnectRemoteDeviceOneOfAsConnectRemoteDevice

`func ConnectRemoteDeviceOneOfAsConnectRemoteDevice(v *ConnectRemoteDeviceOneOf) ConnectRemoteDevice`

### ConnectRemoteDeviceOneOf1AsConnectRemoteDevice

`func ConnectRemoteDeviceOneOf1AsConnectRemoteDevice(v *ConnectRemoteDeviceOneOf1) ConnectRemoteDevice`

### ConnectRemoteDeviceOneOf2AsConnectRemoteDevice

`func ConnectRemoteDeviceOneOf2AsConnectRemoteDevice(v *ConnectRemoteDeviceOneOf2) ConnectRemoteDevice`

### ConnectRemoteDeviceOneOf3AsConnectRemoteDevice

`func ConnectRemoteDeviceOneOf3AsConnectRemoteDevice(v *ConnectRemoteDeviceOneOf3) ConnectRemoteDevice`

### UnmarshalJSON

`func (dst *ConnectRemoteDevice) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ConnectRemoteDevice) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *ConnectRemoteDevice) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj ConnectRemoteDevice) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


