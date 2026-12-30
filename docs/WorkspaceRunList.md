# WorkspaceRunList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NextCursor** | **NullableString** |  |
**Projects** | [**[]WorkspaceRunListProjectsInner**](WorkspaceRunListProjectsInner.md) |  |
**Runs** | [**[]WorkspaceRunListRunsInner**](WorkspaceRunListRunsInner.md) |  |

## Methods

### NewWorkspaceRunList

`func NewWorkspaceRunList(nextCursor NullableString, projects []WorkspaceRunListProjectsInner, runs []WorkspaceRunListRunsInner, ) *WorkspaceRunList`

NewWorkspaceRunList instantiates a new WorkspaceRunList object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWorkspaceRunListWithDefaults

`func NewWorkspaceRunListWithDefaults() *WorkspaceRunList`

NewWorkspaceRunListWithDefaults instantiates a new WorkspaceRunList object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetNextCursor

`func (o *WorkspaceRunList) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *WorkspaceRunList) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *WorkspaceRunList) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *WorkspaceRunList) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *WorkspaceRunList) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil
### GetProjects

`func (o *WorkspaceRunList) GetProjects() []WorkspaceRunListProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *WorkspaceRunList) GetProjectsOk() (*[]WorkspaceRunListProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *WorkspaceRunList) SetProjects(v []WorkspaceRunListProjectsInner)`

SetProjects sets Projects field to given value.


### GetRuns

`func (o *WorkspaceRunList) GetRuns() []WorkspaceRunListRunsInner`

GetRuns returns the Runs field if non-nil, zero value otherwise.

### GetRunsOk

`func (o *WorkspaceRunList) GetRunsOk() (*[]WorkspaceRunListRunsInner, bool)`

GetRunsOk returns a tuple with the Runs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuns

`func (o *WorkspaceRunList) SetRuns(v []WorkspaceRunListRunsInner)`

SetRuns sets Runs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


