# ClusterCheckBody

This model accepts at least one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ClusterCheckBodyAnyOf](ClusterCheckBodyAnyOf.md) | `files` |
| [ClusterCheckBodyAnyOf1](ClusterCheckBodyAnyOf1.md) | `changes`, `cluster`, `projectId`, `sha` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ClusterCheckBodyAnyOf` | `*ClusterCheckBodyAnyOf` |
| `ClusterCheckBodyAnyOf1` | `*ClusterCheckBodyAnyOf1` |

## Methods

### UnmarshalJSON

`func (dst *ClusterCheckBody) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ClusterCheckBody) MarshalJSON() ([]byte, error)`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


