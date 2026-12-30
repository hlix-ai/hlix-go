# ProjectEntryBoard

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Activity** | [**[]ProjectBoardActivityInner**](ProjectBoardActivityInner.md) |  |
**Agents** | [**[]ProjectBoardAgentsInner**](ProjectBoardAgentsInner.md) |  |
**Cycles** | [**[]ProjectBoardCyclesInner**](ProjectBoardCyclesInner.md) |  |
**LiveGrowthRunIds** | **[]string** |  |
**Preview** | [**ProjectBoardPreview**](ProjectBoardPreview.md) |  |
**Project** | [**ProjectBoardProject**](ProjectBoardProject.md) |  |
**Tasks** | [**[]ProjectBoardTasksInner**](ProjectBoardTasksInner.md) |  |

## Methods

### NewProjectEntryBoard

`func NewProjectEntryBoard(activity []ProjectBoardActivityInner, agents []ProjectBoardAgentsInner, cycles []ProjectBoardCyclesInner, liveGrowthRunIds []string, preview ProjectBoardPreview, project ProjectBoardProject, tasks []ProjectBoardTasksInner, ) *ProjectEntryBoard`

NewProjectEntryBoard instantiates a new ProjectEntryBoard object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectEntryBoardWithDefaults

`func NewProjectEntryBoardWithDefaults() *ProjectEntryBoard`

NewProjectEntryBoardWithDefaults instantiates a new ProjectEntryBoard object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActivity

`func (o *ProjectEntryBoard) GetActivity() []ProjectBoardActivityInner`

GetActivity returns the Activity field if non-nil, zero value otherwise.

### GetActivityOk

`func (o *ProjectEntryBoard) GetActivityOk() (*[]ProjectBoardActivityInner, bool)`

GetActivityOk returns a tuple with the Activity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActivity

`func (o *ProjectEntryBoard) SetActivity(v []ProjectBoardActivityInner)`

SetActivity sets Activity field to given value.


### GetAgents

`func (o *ProjectEntryBoard) GetAgents() []ProjectBoardAgentsInner`

GetAgents returns the Agents field if non-nil, zero value otherwise.

### GetAgentsOk

`func (o *ProjectEntryBoard) GetAgentsOk() (*[]ProjectBoardAgentsInner, bool)`

GetAgentsOk returns a tuple with the Agents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgents

`func (o *ProjectEntryBoard) SetAgents(v []ProjectBoardAgentsInner)`

SetAgents sets Agents field to given value.


### GetCycles

`func (o *ProjectEntryBoard) GetCycles() []ProjectBoardCyclesInner`

GetCycles returns the Cycles field if non-nil, zero value otherwise.

### GetCyclesOk

`func (o *ProjectEntryBoard) GetCyclesOk() (*[]ProjectBoardCyclesInner, bool)`

GetCyclesOk returns a tuple with the Cycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycles

`func (o *ProjectEntryBoard) SetCycles(v []ProjectBoardCyclesInner)`

SetCycles sets Cycles field to given value.


### GetLiveGrowthRunIds

`func (o *ProjectEntryBoard) GetLiveGrowthRunIds() []string`

GetLiveGrowthRunIds returns the LiveGrowthRunIds field if non-nil, zero value otherwise.

### GetLiveGrowthRunIdsOk

`func (o *ProjectEntryBoard) GetLiveGrowthRunIdsOk() (*[]string, bool)`

GetLiveGrowthRunIdsOk returns a tuple with the LiveGrowthRunIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiveGrowthRunIds

`func (o *ProjectEntryBoard) SetLiveGrowthRunIds(v []string)`

SetLiveGrowthRunIds sets LiveGrowthRunIds field to given value.


### GetPreview

`func (o *ProjectEntryBoard) GetPreview() ProjectBoardPreview`

GetPreview returns the Preview field if non-nil, zero value otherwise.

### GetPreviewOk

`func (o *ProjectEntryBoard) GetPreviewOk() (*ProjectBoardPreview, bool)`

GetPreviewOk returns a tuple with the Preview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreview

`func (o *ProjectEntryBoard) SetPreview(v ProjectBoardPreview)`

SetPreview sets Preview field to given value.


### GetProject

`func (o *ProjectEntryBoard) GetProject() ProjectBoardProject`

GetProject returns the Project field if non-nil, zero value otherwise.

### GetProjectOk

`func (o *ProjectEntryBoard) GetProjectOk() (*ProjectBoardProject, bool)`

GetProjectOk returns a tuple with the Project field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProject

`func (o *ProjectEntryBoard) SetProject(v ProjectBoardProject)`

SetProject sets Project field to given value.


### GetTasks

`func (o *ProjectEntryBoard) GetTasks() []ProjectBoardTasksInner`

GetTasks returns the Tasks field if non-nil, zero value otherwise.

### GetTasksOk

`func (o *ProjectEntryBoard) GetTasksOk() (*[]ProjectBoardTasksInner, bool)`

GetTasksOk returns a tuple with the Tasks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasks

`func (o *ProjectEntryBoard) SetTasks(v []ProjectBoardTasksInner)`

SetTasks sets Tasks field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


