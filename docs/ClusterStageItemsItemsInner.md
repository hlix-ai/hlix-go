# ClusterStageItemsItemsInner

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ClusterStageItemsItemsInnerOneOf](ClusterStageItemsItemsInnerOneOf.md) | `at`, `campaign`, `id`, `kind`, `name`, `projectId`, `projectName`, `waiting` |
| [ClusterStageItemsItemsInnerOneOf1](ClusterStageItemsItemsInnerOneOf1.md) | `at`, `campaign`, `company`, `draft`, `id`, `kind`, `name`, `next`, `projectId`, `projectName`, `reply`, `unsure`, `waiting` |
| [ClusterStageItemsItemsInnerOneOf2](ClusterStageItemsItemsInnerOneOf2.md) | `at`, `id`, `kind`, `projectId`, `projectName`, `tasks`, `tasksDone`, `title`, `waiting` |
| [ClusterStageItemsItemsInnerOneOf3](ClusterStageItemsItemsInnerOneOf3.md) | `at`, `id`, `kind`, `projectId`, `projectName`, `waiting` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ClusterStageItemsItemsInnerOneOf` | `*ClusterStageItemsItemsInnerOneOf` |
| `ClusterStageItemsItemsInnerOneOf1` | `*ClusterStageItemsItemsInnerOneOf1` |
| `ClusterStageItemsItemsInnerOneOf2` | `*ClusterStageItemsItemsInnerOneOf2` |
| `ClusterStageItemsItemsInnerOneOf3` | `*ClusterStageItemsItemsInnerOneOf3` |

## Methods

### ClusterStageItemsItemsInnerOneOfAsClusterStageItemsItemsInner

`func ClusterStageItemsItemsInnerOneOfAsClusterStageItemsItemsInner(v *ClusterStageItemsItemsInnerOneOf) ClusterStageItemsItemsInner`

### ClusterStageItemsItemsInnerOneOf1AsClusterStageItemsItemsInner

`func ClusterStageItemsItemsInnerOneOf1AsClusterStageItemsItemsInner(v *ClusterStageItemsItemsInnerOneOf1) ClusterStageItemsItemsInner`

### ClusterStageItemsItemsInnerOneOf2AsClusterStageItemsItemsInner

`func ClusterStageItemsItemsInnerOneOf2AsClusterStageItemsItemsInner(v *ClusterStageItemsItemsInnerOneOf2) ClusterStageItemsItemsInner`

### ClusterStageItemsItemsInnerOneOf3AsClusterStageItemsItemsInner

`func ClusterStageItemsItemsInnerOneOf3AsClusterStageItemsItemsInner(v *ClusterStageItemsItemsInnerOneOf3) ClusterStageItemsItemsInner`

### UnmarshalJSON

`func (dst *ClusterStageItemsItemsInner) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ClusterStageItemsItemsInner) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *ClusterStageItemsItemsInner) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj ClusterStageItemsItemsInner) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


