# AutomationDraftBody

This model accepts at least one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [AutomationDraftBodyAnyOf](AutomationDraftBodyAnyOf.md) | `definition`, `idempotencyKey`, `name` |
| [AutomationDraftBodyAnyOf1](AutomationDraftBodyAnyOf1.md) | `definition`, `expectedRevision`, `id`, `name` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `AutomationDraftBodyAnyOf` | `*AutomationDraftBodyAnyOf` |
| `AutomationDraftBodyAnyOf1` | `*AutomationDraftBodyAnyOf1` |

## Methods

### UnmarshalJSON

`func (dst *AutomationDraftBody) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src AutomationDraftBody) MarshalJSON() ([]byte, error)`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


