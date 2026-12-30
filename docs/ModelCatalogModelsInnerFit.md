# ModelCatalogModelsInnerFit

This model accepts at least one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ModelCatalogModelsInnerFitAnyOf](ModelCatalogModelsInnerFitAnyOf.md) | `usable` |
| [ModelCatalogModelsInnerFitAnyOf1](ModelCatalogModelsInnerFitAnyOf1.md) | `reason`, `usable` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ModelCatalogModelsInnerFitAnyOf` | `*ModelCatalogModelsInnerFitAnyOf` |
| `ModelCatalogModelsInnerFitAnyOf1` | `*ModelCatalogModelsInnerFitAnyOf1` |

## Methods

### UnmarshalJSON

`func (dst *ModelCatalogModelsInnerFit) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ModelCatalogModelsInnerFit) MarshalJSON() ([]byte, error)`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


