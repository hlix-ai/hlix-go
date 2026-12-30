# ProjectEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Board** | [**ProjectEntryBoard**](ProjectEntryBoard.md) |  |
**Budget** | [**NullableProjectEntryBudget**](ProjectEntryBudget.md) |  |
**Cycle** | [**NullableProjectEntryCycle**](ProjectEntryCycle.md) |  |
**Cycles** | [**[]ProjectEntryCyclesInner**](ProjectEntryCyclesInner.md) |  |
**Environment** | [**NullableProjectEntryEnvironment**](ProjectEntryEnvironment.md) |  |
**Project** | [**ProjectEntryProject**](ProjectEntryProject.md) |  |
**RoutineInbox** | [**NullableProjectEntryRoutineInbox**](ProjectEntryRoutineInbox.md) |  |

## Methods

### NewProjectEntry

`func NewProjectEntry(board ProjectEntryBoard, budget NullableProjectEntryBudget, cycle NullableProjectEntryCycle, cycles []ProjectEntryCyclesInner, environment NullableProjectEntryEnvironment, project ProjectEntryProject, routineInbox NullableProjectEntryRoutineInbox, ) *ProjectEntry`

NewProjectEntry instantiates a new ProjectEntry object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectEntryWithDefaults

`func NewProjectEntryWithDefaults() *ProjectEntry`

NewProjectEntryWithDefaults instantiates a new ProjectEntry object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBoard

`func (o *ProjectEntry) GetBoard() ProjectEntryBoard`

GetBoard returns the Board field if non-nil, zero value otherwise.

### GetBoardOk

`func (o *ProjectEntry) GetBoardOk() (*ProjectEntryBoard, bool)`

GetBoardOk returns a tuple with the Board field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBoard

`func (o *ProjectEntry) SetBoard(v ProjectEntryBoard)`

SetBoard sets Board field to given value.


### GetBudget

`func (o *ProjectEntry) GetBudget() ProjectEntryBudget`

GetBudget returns the Budget field if non-nil, zero value otherwise.

### GetBudgetOk

`func (o *ProjectEntry) GetBudgetOk() (*ProjectEntryBudget, bool)`

GetBudgetOk returns a tuple with the Budget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBudget

`func (o *ProjectEntry) SetBudget(v ProjectEntryBudget)`

SetBudget sets Budget field to given value.


### SetBudgetNil

`func (o *ProjectEntry) SetBudgetNil(b bool)`

 SetBudgetNil sets the value for Budget to be an explicit nil

### UnsetBudget
`func (o *ProjectEntry) UnsetBudget()`

UnsetBudget ensures that no value is present for Budget, not even an explicit nil
### GetCycle

`func (o *ProjectEntry) GetCycle() ProjectEntryCycle`

GetCycle returns the Cycle field if non-nil, zero value otherwise.

### GetCycleOk

`func (o *ProjectEntry) GetCycleOk() (*ProjectEntryCycle, bool)`

GetCycleOk returns a tuple with the Cycle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycle

`func (o *ProjectEntry) SetCycle(v ProjectEntryCycle)`

SetCycle sets Cycle field to given value.


### SetCycleNil

`func (o *ProjectEntry) SetCycleNil(b bool)`

 SetCycleNil sets the value for Cycle to be an explicit nil

### UnsetCycle
`func (o *ProjectEntry) UnsetCycle()`

UnsetCycle ensures that no value is present for Cycle, not even an explicit nil
### GetCycles

`func (o *ProjectEntry) GetCycles() []ProjectEntryCyclesInner`

GetCycles returns the Cycles field if non-nil, zero value otherwise.

### GetCyclesOk

`func (o *ProjectEntry) GetCyclesOk() (*[]ProjectEntryCyclesInner, bool)`

GetCyclesOk returns a tuple with the Cycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycles

`func (o *ProjectEntry) SetCycles(v []ProjectEntryCyclesInner)`

SetCycles sets Cycles field to given value.


### GetEnvironment

`func (o *ProjectEntry) GetEnvironment() ProjectEntryEnvironment`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *ProjectEntry) GetEnvironmentOk() (*ProjectEntryEnvironment, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *ProjectEntry) SetEnvironment(v ProjectEntryEnvironment)`

SetEnvironment sets Environment field to given value.


### SetEnvironmentNil

`func (o *ProjectEntry) SetEnvironmentNil(b bool)`

 SetEnvironmentNil sets the value for Environment to be an explicit nil

### UnsetEnvironment
`func (o *ProjectEntry) UnsetEnvironment()`

UnsetEnvironment ensures that no value is present for Environment, not even an explicit nil
### GetProject

`func (o *ProjectEntry) GetProject() ProjectEntryProject`

GetProject returns the Project field if non-nil, zero value otherwise.

### GetProjectOk

`func (o *ProjectEntry) GetProjectOk() (*ProjectEntryProject, bool)`

GetProjectOk returns a tuple with the Project field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProject

`func (o *ProjectEntry) SetProject(v ProjectEntryProject)`

SetProject sets Project field to given value.


### GetRoutineInbox

`func (o *ProjectEntry) GetRoutineInbox() ProjectEntryRoutineInbox`

GetRoutineInbox returns the RoutineInbox field if non-nil, zero value otherwise.

### GetRoutineInboxOk

`func (o *ProjectEntry) GetRoutineInboxOk() (*ProjectEntryRoutineInbox, bool)`

GetRoutineInboxOk returns a tuple with the RoutineInbox field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoutineInbox

`func (o *ProjectEntry) SetRoutineInbox(v ProjectEntryRoutineInbox)`

SetRoutineInbox sets RoutineInbox field to given value.


### SetRoutineInboxNil

`func (o *ProjectEntry) SetRoutineInboxNil(b bool)`

 SetRoutineInboxNil sets the value for RoutineInbox to be an explicit nil

### UnsetRoutineInbox
`func (o *ProjectEntry) UnsetRoutineInbox()`

UnsetRoutineInbox ensures that no value is present for RoutineInbox, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


