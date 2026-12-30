# ProjectDeliveryState

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Autopilot** | [**NullableProjectAutopilotState**](ProjectAutopilotState.md) |  |
**Controls** | Pointer to [**ProjectDeliveryStateControls**](ProjectDeliveryStateControls.md) |  | [optional]
**DefaultBranch** | **NullableString** |  |
**DeliveryMode** | **string** |  |
**LegacyPreview** | [**NullableProjectDeliveryStateLegacyPreview**](ProjectDeliveryStateLegacyPreview.md) |  |
**PrimaryRepoId** | **NullableString** |  |
**ProjectId** | **string** |  |

## Methods

### NewProjectDeliveryState

`func NewProjectDeliveryState(autopilot NullableProjectAutopilotState, defaultBranch NullableString, deliveryMode string, legacyPreview NullableProjectDeliveryStateLegacyPreview, primaryRepoId NullableString, projectId string, ) *ProjectDeliveryState`

NewProjectDeliveryState instantiates a new ProjectDeliveryState object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectDeliveryStateWithDefaults

`func NewProjectDeliveryStateWithDefaults() *ProjectDeliveryState`

NewProjectDeliveryStateWithDefaults instantiates a new ProjectDeliveryState object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutopilot

`func (o *ProjectDeliveryState) GetAutopilot() ProjectAutopilotState`

GetAutopilot returns the Autopilot field if non-nil, zero value otherwise.

### GetAutopilotOk

`func (o *ProjectDeliveryState) GetAutopilotOk() (*ProjectAutopilotState, bool)`

GetAutopilotOk returns a tuple with the Autopilot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutopilot

`func (o *ProjectDeliveryState) SetAutopilot(v ProjectAutopilotState)`

SetAutopilot sets Autopilot field to given value.


### SetAutopilotNil

`func (o *ProjectDeliveryState) SetAutopilotNil(b bool)`

 SetAutopilotNil sets the value for Autopilot to be an explicit nil

### UnsetAutopilot
`func (o *ProjectDeliveryState) UnsetAutopilot()`

UnsetAutopilot ensures that no value is present for Autopilot, not even an explicit nil
### GetControls

`func (o *ProjectDeliveryState) GetControls() ProjectDeliveryStateControls`

GetControls returns the Controls field if non-nil, zero value otherwise.

### GetControlsOk

`func (o *ProjectDeliveryState) GetControlsOk() (*ProjectDeliveryStateControls, bool)`

GetControlsOk returns a tuple with the Controls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetControls

`func (o *ProjectDeliveryState) SetControls(v ProjectDeliveryStateControls)`

SetControls sets Controls field to given value.

### HasControls

`func (o *ProjectDeliveryState) HasControls() bool`

HasControls returns a boolean if a field has been set.

### GetDefaultBranch

`func (o *ProjectDeliveryState) GetDefaultBranch() string`

GetDefaultBranch returns the DefaultBranch field if non-nil, zero value otherwise.

### GetDefaultBranchOk

`func (o *ProjectDeliveryState) GetDefaultBranchOk() (*string, bool)`

GetDefaultBranchOk returns a tuple with the DefaultBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultBranch

`func (o *ProjectDeliveryState) SetDefaultBranch(v string)`

SetDefaultBranch sets DefaultBranch field to given value.


### SetDefaultBranchNil

`func (o *ProjectDeliveryState) SetDefaultBranchNil(b bool)`

 SetDefaultBranchNil sets the value for DefaultBranch to be an explicit nil

### UnsetDefaultBranch
`func (o *ProjectDeliveryState) UnsetDefaultBranch()`

UnsetDefaultBranch ensures that no value is present for DefaultBranch, not even an explicit nil
### GetDeliveryMode

`func (o *ProjectDeliveryState) GetDeliveryMode() string`

GetDeliveryMode returns the DeliveryMode field if non-nil, zero value otherwise.

### GetDeliveryModeOk

`func (o *ProjectDeliveryState) GetDeliveryModeOk() (*string, bool)`

GetDeliveryModeOk returns a tuple with the DeliveryMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryMode

`func (o *ProjectDeliveryState) SetDeliveryMode(v string)`

SetDeliveryMode sets DeliveryMode field to given value.


### GetLegacyPreview

`func (o *ProjectDeliveryState) GetLegacyPreview() ProjectDeliveryStateLegacyPreview`

GetLegacyPreview returns the LegacyPreview field if non-nil, zero value otherwise.

### GetLegacyPreviewOk

`func (o *ProjectDeliveryState) GetLegacyPreviewOk() (*ProjectDeliveryStateLegacyPreview, bool)`

GetLegacyPreviewOk returns a tuple with the LegacyPreview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegacyPreview

`func (o *ProjectDeliveryState) SetLegacyPreview(v ProjectDeliveryStateLegacyPreview)`

SetLegacyPreview sets LegacyPreview field to given value.


### SetLegacyPreviewNil

`func (o *ProjectDeliveryState) SetLegacyPreviewNil(b bool)`

 SetLegacyPreviewNil sets the value for LegacyPreview to be an explicit nil

### UnsetLegacyPreview
`func (o *ProjectDeliveryState) UnsetLegacyPreview()`

UnsetLegacyPreview ensures that no value is present for LegacyPreview, not even an explicit nil
### GetPrimaryRepoId

`func (o *ProjectDeliveryState) GetPrimaryRepoId() string`

GetPrimaryRepoId returns the PrimaryRepoId field if non-nil, zero value otherwise.

### GetPrimaryRepoIdOk

`func (o *ProjectDeliveryState) GetPrimaryRepoIdOk() (*string, bool)`

GetPrimaryRepoIdOk returns a tuple with the PrimaryRepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryRepoId

`func (o *ProjectDeliveryState) SetPrimaryRepoId(v string)`

SetPrimaryRepoId sets PrimaryRepoId field to given value.


### SetPrimaryRepoIdNil

`func (o *ProjectDeliveryState) SetPrimaryRepoIdNil(b bool)`

 SetPrimaryRepoIdNil sets the value for PrimaryRepoId to be an explicit nil

### UnsetPrimaryRepoId
`func (o *ProjectDeliveryState) UnsetPrimaryRepoId()`

UnsetPrimaryRepoId ensures that no value is present for PrimaryRepoId, not even an explicit nil
### GetProjectId

`func (o *ProjectDeliveryState) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ProjectDeliveryState) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ProjectDeliveryState) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


