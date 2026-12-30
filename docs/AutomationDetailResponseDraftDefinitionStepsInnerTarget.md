# AutomationDetailResponseDraftDefinitionStepsInnerTarget

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf](AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf.md) | `kind` |
| [AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1](AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1.md) | `deviceId`, `kind` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf` | `*AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf` |
| `AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1` | `*AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1` |

## Methods

### AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOfAsAutomationDetailResponseDraftDefinitionStepsInnerTarget

`func AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOfAsAutomationDetailResponseDraftDefinitionStepsInnerTarget(v *AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf) AutomationDetailResponseDraftDefinitionStepsInnerTarget`

### AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1AsAutomationDetailResponseDraftDefinitionStepsInnerTarget

`func AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1AsAutomationDetailResponseDraftDefinitionStepsInnerTarget(v *AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1) AutomationDetailResponseDraftDefinitionStepsInnerTarget`

### UnmarshalJSON

`func (dst *AutomationDetailResponseDraftDefinitionStepsInnerTarget) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src AutomationDetailResponseDraftDefinitionStepsInnerTarget) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *AutomationDetailResponseDraftDefinitionStepsInnerTarget) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj AutomationDetailResponseDraftDefinitionStepsInnerTarget) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


