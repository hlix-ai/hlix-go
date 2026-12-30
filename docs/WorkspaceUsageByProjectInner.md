# WorkspaceUsageByProjectInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CostMicros** | **int64** | The price in micros of the usage (cost plus markup). It is what the workspace is charged and what the meter is sent, in micros of Hlix Dollars (H$ 1 &#x3D; US$ 1). Requests on the workspace&#39;s own key or login are in no total. A request with no price yet adds nothing: totals.unpricedRuns counts them. |
**ProjectId** | **NullableString** | Null on the one row of requests outside any project: Ask hlix, and the runs of deleted projects. |
**ProjectName** | **NullableString** |  |
**Runs** | **float32** |  |
**UnpricedRuns** | **int32** |  |

## Methods

### NewWorkspaceUsageByProjectInner

`func NewWorkspaceUsageByProjectInner(costMicros int64, projectId NullableString, projectName NullableString, runs float32, unpricedRuns int32, ) *WorkspaceUsageByProjectInner`

NewWorkspaceUsageByProjectInner instantiates a new WorkspaceUsageByProjectInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWorkspaceUsageByProjectInnerWithDefaults

`func NewWorkspaceUsageByProjectInnerWithDefaults() *WorkspaceUsageByProjectInner`

NewWorkspaceUsageByProjectInnerWithDefaults instantiates a new WorkspaceUsageByProjectInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCostMicros

`func (o *WorkspaceUsageByProjectInner) GetCostMicros() int64`

GetCostMicros returns the CostMicros field if non-nil, zero value otherwise.

### GetCostMicrosOk

`func (o *WorkspaceUsageByProjectInner) GetCostMicrosOk() (*int64, bool)`

GetCostMicrosOk returns a tuple with the CostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostMicros

`func (o *WorkspaceUsageByProjectInner) SetCostMicros(v int64)`

SetCostMicros sets CostMicros field to given value.


### GetProjectId

`func (o *WorkspaceUsageByProjectInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *WorkspaceUsageByProjectInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *WorkspaceUsageByProjectInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *WorkspaceUsageByProjectInner) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *WorkspaceUsageByProjectInner) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetProjectName

`func (o *WorkspaceUsageByProjectInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *WorkspaceUsageByProjectInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *WorkspaceUsageByProjectInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### SetProjectNameNil

`func (o *WorkspaceUsageByProjectInner) SetProjectNameNil(b bool)`

 SetProjectNameNil sets the value for ProjectName to be an explicit nil

### UnsetProjectName
`func (o *WorkspaceUsageByProjectInner) UnsetProjectName()`

UnsetProjectName ensures that no value is present for ProjectName, not even an explicit nil
### GetRuns

`func (o *WorkspaceUsageByProjectInner) GetRuns() float32`

GetRuns returns the Runs field if non-nil, zero value otherwise.

### GetRunsOk

`func (o *WorkspaceUsageByProjectInner) GetRunsOk() (*float32, bool)`

GetRunsOk returns a tuple with the Runs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuns

`func (o *WorkspaceUsageByProjectInner) SetRuns(v float32)`

SetRuns sets Runs field to given value.


### GetUnpricedRuns

`func (o *WorkspaceUsageByProjectInner) GetUnpricedRuns() int32`

GetUnpricedRuns returns the UnpricedRuns field if non-nil, zero value otherwise.

### GetUnpricedRunsOk

`func (o *WorkspaceUsageByProjectInner) GetUnpricedRunsOk() (*int32, bool)`

GetUnpricedRunsOk returns a tuple with the UnpricedRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnpricedRuns

`func (o *WorkspaceUsageByProjectInner) SetUnpricedRuns(v int32)`

SetUnpricedRuns sets UnpricedRuns field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


