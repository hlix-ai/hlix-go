# AutomationPreviewResponseStepsInnerTarget

This model accepts exactly one of the alternatives below. JSON null is also accepted. Required JSON properties apply to the selected alternative.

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

### AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOfAsAutomationPreviewResponseStepsInnerTarget

`func AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOfAsAutomationPreviewResponseStepsInnerTarget(v *AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf) AutomationPreviewResponseStepsInnerTarget`

### AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1AsAutomationPreviewResponseStepsInnerTarget

`func AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1AsAutomationPreviewResponseStepsInnerTarget(v *AutomationDetailResponseDraftDefinitionStepsInnerTargetOneOf1) AutomationPreviewResponseStepsInnerTarget`

### UnmarshalJSON

`func (dst *AutomationPreviewResponseStepsInnerTarget) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src AutomationPreviewResponseStepsInnerTarget) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *AutomationPreviewResponseStepsInnerTarget) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj AutomationPreviewResponseStepsInnerTarget) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


