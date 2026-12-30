# ClusterWork

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Stages** | [**[]ClusterWorkStagesInner**](ClusterWorkStagesInner.md) |  |
**Week** | [**NullableClusterWorkWeek**](ClusterWorkWeek.md) |  |

## Methods

### NewClusterWork

`func NewClusterWork(stages []ClusterWorkStagesInner, week NullableClusterWorkWeek, ) *ClusterWork`

NewClusterWork instantiates a new ClusterWork object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterWorkWithDefaults

`func NewClusterWorkWithDefaults() *ClusterWork`

NewClusterWorkWithDefaults instantiates a new ClusterWork object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetStages

`func (o *ClusterWork) GetStages() []ClusterWorkStagesInner`

GetStages returns the Stages field if non-nil, zero value otherwise.

### GetStagesOk

`func (o *ClusterWork) GetStagesOk() (*[]ClusterWorkStagesInner, bool)`

GetStagesOk returns a tuple with the Stages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStages

`func (o *ClusterWork) SetStages(v []ClusterWorkStagesInner)`

SetStages sets Stages field to given value.


### GetWeek

`func (o *ClusterWork) GetWeek() ClusterWorkWeek`

GetWeek returns the Week field if non-nil, zero value otherwise.

### GetWeekOk

`func (o *ClusterWork) GetWeekOk() (*ClusterWorkWeek, bool)`

GetWeekOk returns a tuple with the Week field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeek

`func (o *ClusterWork) SetWeek(v ClusterWorkWeek)`

SetWeek sets Week field to given value.


### SetWeekNil

`func (o *ClusterWork) SetWeekNil(b bool)`

 SetWeekNil sets the value for Week to be an explicit nil

### UnsetWeek
`func (o *ClusterWork) UnsetWeek()`

UnsetWeek ensures that no value is present for Week, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


