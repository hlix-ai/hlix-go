# ClusterDraftBodyStart

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ClusterDraftBodyStartOneOf](ClusterDraftBodyStartOneOf.md) | `id`, `kind` |
| [ClusterDraftBodyStartOneOf1](ClusterDraftBodyStartOneOf1.md) | `id`, `kind` |
| [ClusterDraftBodyStartOneOf2](ClusterDraftBodyStartOneOf2.md) | `kind`, `source` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ClusterDraftBodyStartOneOf` | `*ClusterDraftBodyStartOneOf` |
| `ClusterDraftBodyStartOneOf1` | `*ClusterDraftBodyStartOneOf1` |
| `ClusterDraftBodyStartOneOf2` | `*ClusterDraftBodyStartOneOf2` |

## Methods

### ClusterDraftBodyStartOneOfAsClusterDraftBodyStart

`func ClusterDraftBodyStartOneOfAsClusterDraftBodyStart(v *ClusterDraftBodyStartOneOf) ClusterDraftBodyStart`

### ClusterDraftBodyStartOneOf1AsClusterDraftBodyStart

`func ClusterDraftBodyStartOneOf1AsClusterDraftBodyStart(v *ClusterDraftBodyStartOneOf1) ClusterDraftBodyStart`

### ClusterDraftBodyStartOneOf2AsClusterDraftBodyStart

`func ClusterDraftBodyStartOneOf2AsClusterDraftBodyStart(v *ClusterDraftBodyStartOneOf2) ClusterDraftBodyStart`

### UnmarshalJSON

`func (dst *ClusterDraftBodyStart) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ClusterDraftBodyStart) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *ClusterDraftBodyStart) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj ClusterDraftBodyStart) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


