# StartAutopilotScope

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [AutopilotStartedAutopilotScopeOneOf](AutopilotStartedAutopilotScopeOneOf.md) | `kind` |
| [StartAutopilotScopeOneOf](StartAutopilotScopeOneOf.md) | `cycleIds`, `kind` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `AutopilotStartedAutopilotScopeOneOf` | `*AutopilotStartedAutopilotScopeOneOf` |
| `StartAutopilotScopeOneOf` | `*StartAutopilotScopeOneOf` |

## Methods

### AutopilotStartedAutopilotScopeOneOfAsStartAutopilotScope

`func AutopilotStartedAutopilotScopeOneOfAsStartAutopilotScope(v *AutopilotStartedAutopilotScopeOneOf) StartAutopilotScope`

### StartAutopilotScopeOneOfAsStartAutopilotScope

`func StartAutopilotScopeOneOfAsStartAutopilotScope(v *StartAutopilotScopeOneOf) StartAutopilotScope`

### UnmarshalJSON

`func (dst *StartAutopilotScope) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src StartAutopilotScope) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *StartAutopilotScope) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj StartAutopilotScope) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


