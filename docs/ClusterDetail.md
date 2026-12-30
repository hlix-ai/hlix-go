# ClusterDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentCount** | **int32** |  |
**Compiled** | **map[string]interface{}** |  |
**CostThisWeekMicros** | **int64** |  |
**Description** | **string** |  |
**Id** | **string** |  |
**Issues** | [**[]ClusterCheckIssuesInner**](ClusterCheckIssuesInner.md) |  |
**Name** | **string** |  |
**Notices** | [**[]ClusterCheckNoticesInner**](ClusterCheckNoticesInner.md) |  |
**Origin** | **string** |  |
**ProjectCount** | **int32** |  |
**ProjectId** | **NullableString** |  |
**Projects** | [**[]ClusterDetailProjectsInner**](ClusterDetailProjectsInner.md) |  |
**RecentRuns** | [**[]ClusterDetailRecentRunsInner**](ClusterDetailRecentRunsInner.md) |  |
**ScorerPassRate** | **NullableFloat32** |  |
**Status** | **string** |  |

## Methods

### NewClusterDetail

`func NewClusterDetail(agentCount int32, compiled map[string]interface{}, costThisWeekMicros int64, description string, id string, issues []ClusterCheckIssuesInner, name string, notices []ClusterCheckNoticesInner, origin string, projectCount int32, projectId NullableString, projects []ClusterDetailProjectsInner, recentRuns []ClusterDetailRecentRunsInner, scorerPassRate NullableFloat32, status string, ) *ClusterDetail`

NewClusterDetail instantiates a new ClusterDetail object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterDetailWithDefaults

`func NewClusterDetailWithDefaults() *ClusterDetail`

NewClusterDetailWithDefaults instantiates a new ClusterDetail object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentCount

`func (o *ClusterDetail) GetAgentCount() int32`

GetAgentCount returns the AgentCount field if non-nil, zero value otherwise.

### GetAgentCountOk

`func (o *ClusterDetail) GetAgentCountOk() (*int32, bool)`

GetAgentCountOk returns a tuple with the AgentCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentCount

`func (o *ClusterDetail) SetAgentCount(v int32)`

SetAgentCount sets AgentCount field to given value.


### GetCompiled

`func (o *ClusterDetail) GetCompiled() map[string]interface{}`

GetCompiled returns the Compiled field if non-nil, zero value otherwise.

### GetCompiledOk

`func (o *ClusterDetail) GetCompiledOk() (*map[string]interface{}, bool)`

GetCompiledOk returns a tuple with the Compiled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompiled

`func (o *ClusterDetail) SetCompiled(v map[string]interface{})`

SetCompiled sets Compiled field to given value.


### SetCompiledNil

`func (o *ClusterDetail) SetCompiledNil(b bool)`

 SetCompiledNil sets the value for Compiled to be an explicit nil

### UnsetCompiled
`func (o *ClusterDetail) UnsetCompiled()`

UnsetCompiled ensures that no value is present for Compiled, not even an explicit nil
### GetCostThisWeekMicros

`func (o *ClusterDetail) GetCostThisWeekMicros() int64`

GetCostThisWeekMicros returns the CostThisWeekMicros field if non-nil, zero value otherwise.

### GetCostThisWeekMicrosOk

`func (o *ClusterDetail) GetCostThisWeekMicrosOk() (*int64, bool)`

GetCostThisWeekMicrosOk returns a tuple with the CostThisWeekMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostThisWeekMicros

`func (o *ClusterDetail) SetCostThisWeekMicros(v int64)`

SetCostThisWeekMicros sets CostThisWeekMicros field to given value.


### GetDescription

`func (o *ClusterDetail) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ClusterDetail) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ClusterDetail) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetId

`func (o *ClusterDetail) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterDetail) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterDetail) SetId(v string)`

SetId sets Id field to given value.


### GetIssues

`func (o *ClusterDetail) GetIssues() []ClusterCheckIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *ClusterDetail) GetIssuesOk() (*[]ClusterCheckIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *ClusterDetail) SetIssues(v []ClusterCheckIssuesInner)`

SetIssues sets Issues field to given value.


### GetName

`func (o *ClusterDetail) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterDetail) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterDetail) SetName(v string)`

SetName sets Name field to given value.


### GetNotices

`func (o *ClusterDetail) GetNotices() []ClusterCheckNoticesInner`

GetNotices returns the Notices field if non-nil, zero value otherwise.

### GetNoticesOk

`func (o *ClusterDetail) GetNoticesOk() (*[]ClusterCheckNoticesInner, bool)`

GetNoticesOk returns a tuple with the Notices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotices

`func (o *ClusterDetail) SetNotices(v []ClusterCheckNoticesInner)`

SetNotices sets Notices field to given value.


### GetOrigin

`func (o *ClusterDetail) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *ClusterDetail) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *ClusterDetail) SetOrigin(v string)`

SetOrigin sets Origin field to given value.


### GetProjectCount

`func (o *ClusterDetail) GetProjectCount() int32`

GetProjectCount returns the ProjectCount field if non-nil, zero value otherwise.

### GetProjectCountOk

`func (o *ClusterDetail) GetProjectCountOk() (*int32, bool)`

GetProjectCountOk returns a tuple with the ProjectCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectCount

`func (o *ClusterDetail) SetProjectCount(v int32)`

SetProjectCount sets ProjectCount field to given value.


### GetProjectId

`func (o *ClusterDetail) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterDetail) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterDetail) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *ClusterDetail) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *ClusterDetail) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetProjects

`func (o *ClusterDetail) GetProjects() []ClusterDetailProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ClusterDetail) GetProjectsOk() (*[]ClusterDetailProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ClusterDetail) SetProjects(v []ClusterDetailProjectsInner)`

SetProjects sets Projects field to given value.


### GetRecentRuns

`func (o *ClusterDetail) GetRecentRuns() []ClusterDetailRecentRunsInner`

GetRecentRuns returns the RecentRuns field if non-nil, zero value otherwise.

### GetRecentRunsOk

`func (o *ClusterDetail) GetRecentRunsOk() (*[]ClusterDetailRecentRunsInner, bool)`

GetRecentRunsOk returns a tuple with the RecentRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecentRuns

`func (o *ClusterDetail) SetRecentRuns(v []ClusterDetailRecentRunsInner)`

SetRecentRuns sets RecentRuns field to given value.


### GetScorerPassRate

`func (o *ClusterDetail) GetScorerPassRate() float32`

GetScorerPassRate returns the ScorerPassRate field if non-nil, zero value otherwise.

### GetScorerPassRateOk

`func (o *ClusterDetail) GetScorerPassRateOk() (*float32, bool)`

GetScorerPassRateOk returns a tuple with the ScorerPassRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScorerPassRate

`func (o *ClusterDetail) SetScorerPassRate(v float32)`

SetScorerPassRate sets ScorerPassRate field to given value.


### SetScorerPassRateNil

`func (o *ClusterDetail) SetScorerPassRateNil(b bool)`

 SetScorerPassRateNil sets the value for ScorerPassRate to be an explicit nil

### UnsetScorerPassRate
`func (o *ClusterDetail) UnsetScorerPassRate()`

UnsetScorerPassRate ensures that no value is present for ScorerPassRate, not even an explicit nil
### GetStatus

`func (o *ClusterDetail) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterDetail) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterDetail) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


