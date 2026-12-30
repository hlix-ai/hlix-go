# AutopilotStartedAutopilotScope

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [AutopilotStartedAutopilotScopeOneOf](AutopilotStartedAutopilotScopeOneOf.md) | `kind` |
| [AutopilotStartedAutopilotScopeOneOf1](AutopilotStartedAutopilotScopeOneOf1.md) | `cycleIds`, `kind` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `AutopilotStartedAutopilotScopeOneOf` | `*AutopilotStartedAutopilotScopeOneOf` |
| `AutopilotStartedAutopilotScopeOneOf1` | `*AutopilotStartedAutopilotScopeOneOf1` |

## Methods

### AutopilotStartedAutopilotScopeOneOfAsAutopilotStartedAutopilotScope

`func AutopilotStartedAutopilotScopeOneOfAsAutopilotStartedAutopilotScope(v *AutopilotStartedAutopilotScopeOneOf) AutopilotStartedAutopilotScope`

### AutopilotStartedAutopilotScopeOneOf1AsAutopilotStartedAutopilotScope

`func AutopilotStartedAutopilotScopeOneOf1AsAutopilotStartedAutopilotScope(v *AutopilotStartedAutopilotScopeOneOf1) AutopilotStartedAutopilotScope`

### UnmarshalJSON

`func (dst *AutopilotStartedAutopilotScope) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src AutopilotStartedAutopilotScope) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *AutopilotStartedAutopilotScope) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj AutopilotStartedAutopilotScope) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


