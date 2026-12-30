# AutomationDeviceReceipt

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [AutomationDeviceReceiptOneOf](AutomationDeviceReceiptOneOf.md) | `deviceId`, `handle`, `id`, `lease`, `projectId`, `proof`, `status` |
| [AutomationDeviceReceiptOneOf1](AutomationDeviceReceiptOneOf1.md) | `deviceId`, `id`, `lease`, `projectId`, `proof`, `status` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `AutomationDeviceReceiptOneOf` | `*AutomationDeviceReceiptOneOf` |
| `AutomationDeviceReceiptOneOf1` | `*AutomationDeviceReceiptOneOf1` |

## Methods

### AutomationDeviceReceiptOneOfAsAutomationDeviceReceipt

`func AutomationDeviceReceiptOneOfAsAutomationDeviceReceipt(v *AutomationDeviceReceiptOneOf) AutomationDeviceReceipt`

### AutomationDeviceReceiptOneOf1AsAutomationDeviceReceipt

`func AutomationDeviceReceiptOneOf1AsAutomationDeviceReceipt(v *AutomationDeviceReceiptOneOf1) AutomationDeviceReceipt`

### UnmarshalJSON

`func (dst *AutomationDeviceReceipt) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src AutomationDeviceReceipt) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *AutomationDeviceReceipt) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj AutomationDeviceReceipt) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


