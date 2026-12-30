# AdhocPreviewTarget

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [AdhocPreviewTargetOneOf](AdhocPreviewTargetOneOf.md) | `kind` |
| [AdhocPreviewTargetOneOf1](AdhocPreviewTargetOneOf1.md) | `cycleId`, `kind` |
| [AdhocPreviewTargetOneOf2](AdhocPreviewTargetOneOf2.md) | `kind` |
| [AdhocPreviewTargetOneOf3](AdhocPreviewTargetOneOf3.md) | `kind`, `ref` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `AdhocPreviewTargetOneOf` | `*AdhocPreviewTargetOneOf` |
| `AdhocPreviewTargetOneOf1` | `*AdhocPreviewTargetOneOf1` |
| `AdhocPreviewTargetOneOf2` | `*AdhocPreviewTargetOneOf2` |
| `AdhocPreviewTargetOneOf3` | `*AdhocPreviewTargetOneOf3` |

## Methods

### AdhocPreviewTargetOneOfAsAdhocPreviewTarget

`func AdhocPreviewTargetOneOfAsAdhocPreviewTarget(v *AdhocPreviewTargetOneOf) AdhocPreviewTarget`

### AdhocPreviewTargetOneOf1AsAdhocPreviewTarget

`func AdhocPreviewTargetOneOf1AsAdhocPreviewTarget(v *AdhocPreviewTargetOneOf1) AdhocPreviewTarget`

### AdhocPreviewTargetOneOf2AsAdhocPreviewTarget

`func AdhocPreviewTargetOneOf2AsAdhocPreviewTarget(v *AdhocPreviewTargetOneOf2) AdhocPreviewTarget`

### AdhocPreviewTargetOneOf3AsAdhocPreviewTarget

`func AdhocPreviewTargetOneOf3AsAdhocPreviewTarget(v *AdhocPreviewTargetOneOf3) AdhocPreviewTarget`

### UnmarshalJSON

`func (dst *AdhocPreviewTarget) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src AdhocPreviewTarget) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *AdhocPreviewTarget) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj AdhocPreviewTarget) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


