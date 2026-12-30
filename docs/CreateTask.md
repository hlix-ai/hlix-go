# CreateTask

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Attachments** | Pointer to [**[]AnalyzeMediaSourceAnyOf1**](AnalyzeMediaSourceAnyOf1.md) |  | [optional]
**ClusterId** | Pointer to **string** | The cluster this work runs under: a &#x60;clusterId&#x60; of the project&#39;s clusters that delivers cycles. Without it hlix picks one. | [optional]
**Description** | **string** |  |
**DoneWhen** | Pointer to **string** |  | [optional]
**ProjectId** | **string** |  |
**TaskConfig** | Pointer to [**CreateTaskTaskConfig**](CreateTaskTaskConfig.md) |  | [optional]
**Title** | Pointer to **string** |  | [optional]

## Methods

### NewCreateTask

`func NewCreateTask(description string, projectId string, ) *CreateTask`

NewCreateTask instantiates a new CreateTask object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCreateTaskWithDefaults

`func NewCreateTaskWithDefaults() *CreateTask`

NewCreateTaskWithDefaults instantiates a new CreateTask object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAttachments

`func (o *CreateTask) GetAttachments() []AnalyzeMediaSourceAnyOf1`

GetAttachments returns the Attachments field if non-nil, zero value otherwise.

### GetAttachmentsOk

`func (o *CreateTask) GetAttachmentsOk() (*[]AnalyzeMediaSourceAnyOf1, bool)`

GetAttachmentsOk returns a tuple with the Attachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachments

`func (o *CreateTask) SetAttachments(v []AnalyzeMediaSourceAnyOf1)`

SetAttachments sets Attachments field to given value.

### HasAttachments

`func (o *CreateTask) HasAttachments() bool`

HasAttachments returns a boolean if a field has been set.

### GetClusterId

`func (o *CreateTask) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *CreateTask) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *CreateTask) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.

### HasClusterId

`func (o *CreateTask) HasClusterId() bool`

HasClusterId returns a boolean if a field has been set.

### GetDescription

`func (o *CreateTask) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateTask) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateTask) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDoneWhen

`func (o *CreateTask) GetDoneWhen() string`

GetDoneWhen returns the DoneWhen field if non-nil, zero value otherwise.

### GetDoneWhenOk

`func (o *CreateTask) GetDoneWhenOk() (*string, bool)`

GetDoneWhenOk returns a tuple with the DoneWhen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDoneWhen

`func (o *CreateTask) SetDoneWhen(v string)`

SetDoneWhen sets DoneWhen field to given value.

### HasDoneWhen

`func (o *CreateTask) HasDoneWhen() bool`

HasDoneWhen returns a boolean if a field has been set.

### GetProjectId

`func (o *CreateTask) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *CreateTask) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *CreateTask) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetTaskConfig

`func (o *CreateTask) GetTaskConfig() CreateTaskTaskConfig`

GetTaskConfig returns the TaskConfig field if non-nil, zero value otherwise.

### GetTaskConfigOk

`func (o *CreateTask) GetTaskConfigOk() (*CreateTaskTaskConfig, bool)`

GetTaskConfigOk returns a tuple with the TaskConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskConfig

`func (o *CreateTask) SetTaskConfig(v CreateTaskTaskConfig)`

SetTaskConfig sets TaskConfig field to given value.

### HasTaskConfig

`func (o *CreateTask) HasTaskConfig() bool`

HasTaskConfig returns a boolean if a field has been set.

### GetTitle

`func (o *CreateTask) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *CreateTask) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *CreateTask) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *CreateTask) HasTitle() bool`

HasTitle returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


