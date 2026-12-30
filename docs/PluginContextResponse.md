# PluginContextResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cycles** | Pointer to [**[]ProjectStatusSummaryCyclesInner**](ProjectStatusSummaryCyclesInner.md) |  | [optional]
**Project** | Pointer to [**ClockifyWorkspacesResponseWorkspacesInner**](ClockifyWorkspacesResponseWorkspacesInner.md) |  | [optional]
**Tasks** | Pointer to [**[]PluginContextResponseTasksInner**](PluginContextResponseTasksInner.md) |  | [optional]

## Methods

### NewPluginContextResponse

`func NewPluginContextResponse() *PluginContextResponse`

NewPluginContextResponse instantiates a new PluginContextResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPluginContextResponseWithDefaults

`func NewPluginContextResponseWithDefaults() *PluginContextResponse`

NewPluginContextResponseWithDefaults instantiates a new PluginContextResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCycles

`func (o *PluginContextResponse) GetCycles() []ProjectStatusSummaryCyclesInner`

GetCycles returns the Cycles field if non-nil, zero value otherwise.

### GetCyclesOk

`func (o *PluginContextResponse) GetCyclesOk() (*[]ProjectStatusSummaryCyclesInner, bool)`

GetCyclesOk returns a tuple with the Cycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycles

`func (o *PluginContextResponse) SetCycles(v []ProjectStatusSummaryCyclesInner)`

SetCycles sets Cycles field to given value.

### HasCycles

`func (o *PluginContextResponse) HasCycles() bool`

HasCycles returns a boolean if a field has been set.

### GetProject

`func (o *PluginContextResponse) GetProject() ClockifyWorkspacesResponseWorkspacesInner`

GetProject returns the Project field if non-nil, zero value otherwise.

### GetProjectOk

`func (o *PluginContextResponse) GetProjectOk() (*ClockifyWorkspacesResponseWorkspacesInner, bool)`

GetProjectOk returns a tuple with the Project field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProject

`func (o *PluginContextResponse) SetProject(v ClockifyWorkspacesResponseWorkspacesInner)`

SetProject sets Project field to given value.

### HasProject

`func (o *PluginContextResponse) HasProject() bool`

HasProject returns a boolean if a field has been set.

### GetTasks

`func (o *PluginContextResponse) GetTasks() []PluginContextResponseTasksInner`

GetTasks returns the Tasks field if non-nil, zero value otherwise.

### GetTasksOk

`func (o *PluginContextResponse) GetTasksOk() (*[]PluginContextResponseTasksInner, bool)`

GetTasksOk returns a tuple with the Tasks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasks

`func (o *PluginContextResponse) SetTasks(v []PluginContextResponseTasksInner)`

SetTasks sets Tasks field to given value.

### HasTasks

`func (o *PluginContextResponse) HasTasks() bool`

HasTasks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


