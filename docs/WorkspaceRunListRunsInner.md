# WorkspaceRunListRunsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterId** | **string** |  |
**ClusterName** | **NullableString** | Null for a cluster that no longer exists. |
**CycleId** | **string** |  |
**CycleTitle** | **string** |  |
**EndedAt** | **NullableString** |  |
**Id** | **string** |  |
**MachineCostMicros** | **NullableInt64** |  |
**MachinePending** | **bool** |  |
**ModelCostMicros** | **int64** | What the run&#39;s model requests were charged, in micros of H$. Machine time is not in it. |
**ProjectId** | **string** |  |
**ProjectName** | **string** |  |
**Proof** | [**WorkspaceRunListRunsInnerProof**](WorkspaceRunListRunsInnerProof.md) |  |
**Source** | **NullableString** | Where the cycle&#39;s request came from; null or an internal value for work hlix planned itself. |
**Stage** | **string** |  |
**StartedAt** | **string** |  |
**Status** | **string** |  |
**WorkedMs** | **int32** | The time the agent worked in the spans that have ended, without queue or waiting time. |
**WorkingSince** | **NullableString** | Set while the agent works now: when the current span started. |

## Methods

### NewWorkspaceRunListRunsInner

`func NewWorkspaceRunListRunsInner(clusterId string, clusterName NullableString, cycleId string, cycleTitle string, endedAt NullableString, id string, machineCostMicros NullableInt64, machinePending bool, modelCostMicros int64, projectId string, projectName string, proof WorkspaceRunListRunsInnerProof, source NullableString, stage string, startedAt string, status string, workedMs int32, workingSince NullableString, ) *WorkspaceRunListRunsInner`

NewWorkspaceRunListRunsInner instantiates a new WorkspaceRunListRunsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWorkspaceRunListRunsInnerWithDefaults

`func NewWorkspaceRunListRunsInnerWithDefaults() *WorkspaceRunListRunsInner`

NewWorkspaceRunListRunsInnerWithDefaults instantiates a new WorkspaceRunListRunsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetClusterId

`func (o *WorkspaceRunListRunsInner) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *WorkspaceRunListRunsInner) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *WorkspaceRunListRunsInner) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetClusterName

`func (o *WorkspaceRunListRunsInner) GetClusterName() string`

GetClusterName returns the ClusterName field if non-nil, zero value otherwise.

### GetClusterNameOk

`func (o *WorkspaceRunListRunsInner) GetClusterNameOk() (*string, bool)`

GetClusterNameOk returns a tuple with the ClusterName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterName

`func (o *WorkspaceRunListRunsInner) SetClusterName(v string)`

SetClusterName sets ClusterName field to given value.


### SetClusterNameNil

`func (o *WorkspaceRunListRunsInner) SetClusterNameNil(b bool)`

 SetClusterNameNil sets the value for ClusterName to be an explicit nil

### UnsetClusterName
`func (o *WorkspaceRunListRunsInner) UnsetClusterName()`

UnsetClusterName ensures that no value is present for ClusterName, not even an explicit nil
### GetCycleId

`func (o *WorkspaceRunListRunsInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *WorkspaceRunListRunsInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *WorkspaceRunListRunsInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### GetCycleTitle

`func (o *WorkspaceRunListRunsInner) GetCycleTitle() string`

GetCycleTitle returns the CycleTitle field if non-nil, zero value otherwise.

### GetCycleTitleOk

`func (o *WorkspaceRunListRunsInner) GetCycleTitleOk() (*string, bool)`

GetCycleTitleOk returns a tuple with the CycleTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleTitle

`func (o *WorkspaceRunListRunsInner) SetCycleTitle(v string)`

SetCycleTitle sets CycleTitle field to given value.


### GetEndedAt

`func (o *WorkspaceRunListRunsInner) GetEndedAt() string`

GetEndedAt returns the EndedAt field if non-nil, zero value otherwise.

### GetEndedAtOk

`func (o *WorkspaceRunListRunsInner) GetEndedAtOk() (*string, bool)`

GetEndedAtOk returns a tuple with the EndedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAt

`func (o *WorkspaceRunListRunsInner) SetEndedAt(v string)`

SetEndedAt sets EndedAt field to given value.


### SetEndedAtNil

`func (o *WorkspaceRunListRunsInner) SetEndedAtNil(b bool)`

 SetEndedAtNil sets the value for EndedAt to be an explicit nil

### UnsetEndedAt
`func (o *WorkspaceRunListRunsInner) UnsetEndedAt()`

UnsetEndedAt ensures that no value is present for EndedAt, not even an explicit nil
### GetId

`func (o *WorkspaceRunListRunsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WorkspaceRunListRunsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WorkspaceRunListRunsInner) SetId(v string)`

SetId sets Id field to given value.


### GetMachineCostMicros

`func (o *WorkspaceRunListRunsInner) GetMachineCostMicros() int64`

GetMachineCostMicros returns the MachineCostMicros field if non-nil, zero value otherwise.

### GetMachineCostMicrosOk

`func (o *WorkspaceRunListRunsInner) GetMachineCostMicrosOk() (*int64, bool)`

GetMachineCostMicrosOk returns a tuple with the MachineCostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachineCostMicros

`func (o *WorkspaceRunListRunsInner) SetMachineCostMicros(v int64)`

SetMachineCostMicros sets MachineCostMicros field to given value.


### SetMachineCostMicrosNil

`func (o *WorkspaceRunListRunsInner) SetMachineCostMicrosNil(b bool)`

 SetMachineCostMicrosNil sets the value for MachineCostMicros to be an explicit nil

### UnsetMachineCostMicros
`func (o *WorkspaceRunListRunsInner) UnsetMachineCostMicros()`

UnsetMachineCostMicros ensures that no value is present for MachineCostMicros, not even an explicit nil
### GetMachinePending

`func (o *WorkspaceRunListRunsInner) GetMachinePending() bool`

GetMachinePending returns the MachinePending field if non-nil, zero value otherwise.

### GetMachinePendingOk

`func (o *WorkspaceRunListRunsInner) GetMachinePendingOk() (*bool, bool)`

GetMachinePendingOk returns a tuple with the MachinePending field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachinePending

`func (o *WorkspaceRunListRunsInner) SetMachinePending(v bool)`

SetMachinePending sets MachinePending field to given value.


### GetModelCostMicros

`func (o *WorkspaceRunListRunsInner) GetModelCostMicros() int64`

GetModelCostMicros returns the ModelCostMicros field if non-nil, zero value otherwise.

### GetModelCostMicrosOk

`func (o *WorkspaceRunListRunsInner) GetModelCostMicrosOk() (*int64, bool)`

GetModelCostMicrosOk returns a tuple with the ModelCostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelCostMicros

`func (o *WorkspaceRunListRunsInner) SetModelCostMicros(v int64)`

SetModelCostMicros sets ModelCostMicros field to given value.


### GetProjectId

`func (o *WorkspaceRunListRunsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *WorkspaceRunListRunsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *WorkspaceRunListRunsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *WorkspaceRunListRunsInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *WorkspaceRunListRunsInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *WorkspaceRunListRunsInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetProof

`func (o *WorkspaceRunListRunsInner) GetProof() WorkspaceRunListRunsInnerProof`

GetProof returns the Proof field if non-nil, zero value otherwise.

### GetProofOk

`func (o *WorkspaceRunListRunsInner) GetProofOk() (*WorkspaceRunListRunsInnerProof, bool)`

GetProofOk returns a tuple with the Proof field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProof

`func (o *WorkspaceRunListRunsInner) SetProof(v WorkspaceRunListRunsInnerProof)`

SetProof sets Proof field to given value.


### GetSource

`func (o *WorkspaceRunListRunsInner) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *WorkspaceRunListRunsInner) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *WorkspaceRunListRunsInner) SetSource(v string)`

SetSource sets Source field to given value.


### SetSourceNil

`func (o *WorkspaceRunListRunsInner) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *WorkspaceRunListRunsInner) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil
### GetStage

`func (o *WorkspaceRunListRunsInner) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *WorkspaceRunListRunsInner) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *WorkspaceRunListRunsInner) SetStage(v string)`

SetStage sets Stage field to given value.


### GetStartedAt

`func (o *WorkspaceRunListRunsInner) GetStartedAt() string`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *WorkspaceRunListRunsInner) GetStartedAtOk() (*string, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *WorkspaceRunListRunsInner) SetStartedAt(v string)`

SetStartedAt sets StartedAt field to given value.


### GetStatus

`func (o *WorkspaceRunListRunsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *WorkspaceRunListRunsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *WorkspaceRunListRunsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetWorkedMs

`func (o *WorkspaceRunListRunsInner) GetWorkedMs() int32`

GetWorkedMs returns the WorkedMs field if non-nil, zero value otherwise.

### GetWorkedMsOk

`func (o *WorkspaceRunListRunsInner) GetWorkedMsOk() (*int32, bool)`

GetWorkedMsOk returns a tuple with the WorkedMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkedMs

`func (o *WorkspaceRunListRunsInner) SetWorkedMs(v int32)`

SetWorkedMs sets WorkedMs field to given value.


### GetWorkingSince

`func (o *WorkspaceRunListRunsInner) GetWorkingSince() string`

GetWorkingSince returns the WorkingSince field if non-nil, zero value otherwise.

### GetWorkingSinceOk

`func (o *WorkspaceRunListRunsInner) GetWorkingSinceOk() (*string, bool)`

GetWorkingSinceOk returns a tuple with the WorkingSince field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingSince

`func (o *WorkspaceRunListRunsInner) SetWorkingSince(v string)`

SetWorkingSince sets WorkingSince field to given value.


### SetWorkingSinceNil

`func (o *WorkspaceRunListRunsInner) SetWorkingSinceNil(b bool)`

 SetWorkingSinceNil sets the value for WorkingSince to be an explicit nil

### UnsetWorkingSince
`func (o *WorkspaceRunListRunsInner) UnsetWorkingSince()`

UnsetWorkingSince ensures that no value is present for WorkingSince, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


