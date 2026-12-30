# ClusterDetailRecentRunsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CostMicros** | **int64** |  |
**Id** | **string** |  |
**MachineCostMicros** | **NullableInt64** |  |
**MachinePending** | **bool** |  |
**ProjectId** | **string** |  |
**ProjectName** | **string** |  |
**Scores** | [**[]ClusterDetailRecentRunsInnerScoresInner**](ClusterDetailRecentRunsInnerScoresInner.md) |  |
**Stage** | **string** |  |
**StartedAt** | **string** |  |
**Status** | **string** |  |

## Methods

### NewClusterDetailRecentRunsInner

`func NewClusterDetailRecentRunsInner(costMicros int64, id string, machineCostMicros NullableInt64, machinePending bool, projectId string, projectName string, scores []ClusterDetailRecentRunsInnerScoresInner, stage string, startedAt string, status string, ) *ClusterDetailRecentRunsInner`

NewClusterDetailRecentRunsInner instantiates a new ClusterDetailRecentRunsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterDetailRecentRunsInnerWithDefaults

`func NewClusterDetailRecentRunsInnerWithDefaults() *ClusterDetailRecentRunsInner`

NewClusterDetailRecentRunsInnerWithDefaults instantiates a new ClusterDetailRecentRunsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCostMicros

`func (o *ClusterDetailRecentRunsInner) GetCostMicros() int64`

GetCostMicros returns the CostMicros field if non-nil, zero value otherwise.

### GetCostMicrosOk

`func (o *ClusterDetailRecentRunsInner) GetCostMicrosOk() (*int64, bool)`

GetCostMicrosOk returns a tuple with the CostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostMicros

`func (o *ClusterDetailRecentRunsInner) SetCostMicros(v int64)`

SetCostMicros sets CostMicros field to given value.


### GetId

`func (o *ClusterDetailRecentRunsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterDetailRecentRunsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterDetailRecentRunsInner) SetId(v string)`

SetId sets Id field to given value.


### GetMachineCostMicros

`func (o *ClusterDetailRecentRunsInner) GetMachineCostMicros() int64`

GetMachineCostMicros returns the MachineCostMicros field if non-nil, zero value otherwise.

### GetMachineCostMicrosOk

`func (o *ClusterDetailRecentRunsInner) GetMachineCostMicrosOk() (*int64, bool)`

GetMachineCostMicrosOk returns a tuple with the MachineCostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachineCostMicros

`func (o *ClusterDetailRecentRunsInner) SetMachineCostMicros(v int64)`

SetMachineCostMicros sets MachineCostMicros field to given value.


### SetMachineCostMicrosNil

`func (o *ClusterDetailRecentRunsInner) SetMachineCostMicrosNil(b bool)`

 SetMachineCostMicrosNil sets the value for MachineCostMicros to be an explicit nil

### UnsetMachineCostMicros
`func (o *ClusterDetailRecentRunsInner) UnsetMachineCostMicros()`

UnsetMachineCostMicros ensures that no value is present for MachineCostMicros, not even an explicit nil
### GetMachinePending

`func (o *ClusterDetailRecentRunsInner) GetMachinePending() bool`

GetMachinePending returns the MachinePending field if non-nil, zero value otherwise.

### GetMachinePendingOk

`func (o *ClusterDetailRecentRunsInner) GetMachinePendingOk() (*bool, bool)`

GetMachinePendingOk returns a tuple with the MachinePending field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachinePending

`func (o *ClusterDetailRecentRunsInner) SetMachinePending(v bool)`

SetMachinePending sets MachinePending field to given value.


### GetProjectId

`func (o *ClusterDetailRecentRunsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterDetailRecentRunsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterDetailRecentRunsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *ClusterDetailRecentRunsInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *ClusterDetailRecentRunsInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *ClusterDetailRecentRunsInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetScores

`func (o *ClusterDetailRecentRunsInner) GetScores() []ClusterDetailRecentRunsInnerScoresInner`

GetScores returns the Scores field if non-nil, zero value otherwise.

### GetScoresOk

`func (o *ClusterDetailRecentRunsInner) GetScoresOk() (*[]ClusterDetailRecentRunsInnerScoresInner, bool)`

GetScoresOk returns a tuple with the Scores field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScores

`func (o *ClusterDetailRecentRunsInner) SetScores(v []ClusterDetailRecentRunsInnerScoresInner)`

SetScores sets Scores field to given value.


### GetStage

`func (o *ClusterDetailRecentRunsInner) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *ClusterDetailRecentRunsInner) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *ClusterDetailRecentRunsInner) SetStage(v string)`

SetStage sets Stage field to given value.


### GetStartedAt

`func (o *ClusterDetailRecentRunsInner) GetStartedAt() string`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *ClusterDetailRecentRunsInner) GetStartedAtOk() (*string, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *ClusterDetailRecentRunsInner) SetStartedAt(v string)`

SetStartedAt sets StartedAt field to given value.


### GetStatus

`func (o *ClusterDetailRecentRunsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterDetailRecentRunsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterDetailRecentRunsInner) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


