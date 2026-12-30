# MediaSettingsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Disabled** | **[]string** |  |
**Models** | [**MediaSettingsRowModels**](MediaSettingsRowModels.md) |  |
**ProjectId** | **NullableString** |  |
**UpdatedAt** | **string** |  |

## Methods

### NewMediaSettingsRow

`func NewMediaSettingsRow(disabled []string, models MediaSettingsRowModels, projectId NullableString, updatedAt string, ) *MediaSettingsRow`

NewMediaSettingsRow instantiates a new MediaSettingsRow object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewMediaSettingsRowWithDefaults

`func NewMediaSettingsRowWithDefaults() *MediaSettingsRow`

NewMediaSettingsRowWithDefaults instantiates a new MediaSettingsRow object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDisabled

`func (o *MediaSettingsRow) GetDisabled() []string`

GetDisabled returns the Disabled field if non-nil, zero value otherwise.

### GetDisabledOk

`func (o *MediaSettingsRow) GetDisabledOk() (*[]string, bool)`

GetDisabledOk returns a tuple with the Disabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisabled

`func (o *MediaSettingsRow) SetDisabled(v []string)`

SetDisabled sets Disabled field to given value.


### GetModels

`func (o *MediaSettingsRow) GetModels() MediaSettingsRowModels`

GetModels returns the Models field if non-nil, zero value otherwise.

### GetModelsOk

`func (o *MediaSettingsRow) GetModelsOk() (*MediaSettingsRowModels, bool)`

GetModelsOk returns a tuple with the Models field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModels

`func (o *MediaSettingsRow) SetModels(v MediaSettingsRowModels)`

SetModels sets Models field to given value.


### GetProjectId

`func (o *MediaSettingsRow) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *MediaSettingsRow) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *MediaSettingsRow) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *MediaSettingsRow) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *MediaSettingsRow) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetUpdatedAt

`func (o *MediaSettingsRow) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *MediaSettingsRow) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *MediaSettingsRow) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


