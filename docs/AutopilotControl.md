# AutopilotControl

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [AutopilotControlOneOf](AutopilotControlOneOf.md) | `action` |
| [AutopilotControlOneOf1](AutopilotControlOneOf1.md) | `action`, `cycles`, `wholeProject` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `AutopilotControlOneOf` | `*AutopilotControlOneOf` |
| `AutopilotControlOneOf1` | `*AutopilotControlOneOf1` |

## Methods

### AutopilotControlOneOfAsAutopilotControl

`func AutopilotControlOneOfAsAutopilotControl(v *AutopilotControlOneOf) AutopilotControl`

### AutopilotControlOneOf1AsAutopilotControl

`func AutopilotControlOneOf1AsAutopilotControl(v *AutopilotControlOneOf1) AutopilotControl`

### UnmarshalJSON

`func (dst *AutopilotControl) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src AutopilotControl) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *AutopilotControl) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj AutopilotControl) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


