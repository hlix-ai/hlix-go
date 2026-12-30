# CoderAccountFundingFundingValue

This model accepts at least one of the alternatives below. JSON null is also accepted. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [CoderAccountFundingFundingValueAnyOf](CoderAccountFundingFundingValueAnyOf.md) | `kind`, `mine` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `CoderAccountFundingFundingValueAnyOf` | `*CoderAccountFundingFundingValueAnyOf` |

## Methods

### UnmarshalJSON

`func (dst *CoderAccountFundingFundingValue) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src CoderAccountFundingFundingValue) MarshalJSON() ([]byte, error)`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


