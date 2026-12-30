# ProjectTriggerListResponseInnerState

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ProjectTriggerListResponseInnerStateOneOf](ProjectTriggerListResponseInnerStateOneOf.md) | `automationId`, `enabled`, `nextAt`, `state` |
| [ProjectTriggerListResponseInnerStateOneOf1](ProjectTriggerListResponseInnerStateOneOf1.md) | `event`, `source`, `state` |
| [ProjectTriggerListResponseInnerStateOneOf2](ProjectTriggerListResponseInnerStateOneOf2.md) | `connector`, `state`, `why` |
| [ProjectTriggerListResponseInnerStateOneOf3](ProjectTriggerListResponseInnerStateOneOf3.md) | `state`, `why` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ProjectTriggerListResponseInnerStateOneOf` | `*ProjectTriggerListResponseInnerStateOneOf` |
| `ProjectTriggerListResponseInnerStateOneOf1` | `*ProjectTriggerListResponseInnerStateOneOf1` |
| `ProjectTriggerListResponseInnerStateOneOf2` | `*ProjectTriggerListResponseInnerStateOneOf2` |
| `ProjectTriggerListResponseInnerStateOneOf3` | `*ProjectTriggerListResponseInnerStateOneOf3` |

## Methods

### ProjectTriggerListResponseInnerStateOneOfAsProjectTriggerListResponseInnerState

`func ProjectTriggerListResponseInnerStateOneOfAsProjectTriggerListResponseInnerState(v *ProjectTriggerListResponseInnerStateOneOf) ProjectTriggerListResponseInnerState`

### ProjectTriggerListResponseInnerStateOneOf1AsProjectTriggerListResponseInnerState

`func ProjectTriggerListResponseInnerStateOneOf1AsProjectTriggerListResponseInnerState(v *ProjectTriggerListResponseInnerStateOneOf1) ProjectTriggerListResponseInnerState`

### ProjectTriggerListResponseInnerStateOneOf2AsProjectTriggerListResponseInnerState

`func ProjectTriggerListResponseInnerStateOneOf2AsProjectTriggerListResponseInnerState(v *ProjectTriggerListResponseInnerStateOneOf2) ProjectTriggerListResponseInnerState`

### ProjectTriggerListResponseInnerStateOneOf3AsProjectTriggerListResponseInnerState

`func ProjectTriggerListResponseInnerStateOneOf3AsProjectTriggerListResponseInnerState(v *ProjectTriggerListResponseInnerStateOneOf3) ProjectTriggerListResponseInnerState`

### UnmarshalJSON

`func (dst *ProjectTriggerListResponseInnerState) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ProjectTriggerListResponseInnerState) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *ProjectTriggerListResponseInnerState) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj ProjectTriggerListResponseInnerState) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


