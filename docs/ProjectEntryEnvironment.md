# ProjectEntryEnvironment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Capabilities** | [**ProjectEnvironmentCapabilities**](ProjectEnvironmentCapabilities.md) |  |
**CreatedAt** | **NullableString** |  |
**State** | **string** |  |
**WorkspaceRoot** | **string** |  |

## Methods

### NewProjectEntryEnvironment

`func NewProjectEntryEnvironment(capabilities ProjectEnvironmentCapabilities, createdAt NullableString, state string, workspaceRoot string, ) *ProjectEntryEnvironment`

NewProjectEntryEnvironment instantiates a new ProjectEntryEnvironment object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectEntryEnvironmentWithDefaults

`func NewProjectEntryEnvironmentWithDefaults() *ProjectEntryEnvironment`

NewProjectEntryEnvironmentWithDefaults instantiates a new ProjectEntryEnvironment object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCapabilities

`func (o *ProjectEntryEnvironment) GetCapabilities() ProjectEnvironmentCapabilities`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *ProjectEntryEnvironment) GetCapabilitiesOk() (*ProjectEnvironmentCapabilities, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *ProjectEntryEnvironment) SetCapabilities(v ProjectEnvironmentCapabilities)`

SetCapabilities sets Capabilities field to given value.


### GetCreatedAt

`func (o *ProjectEntryEnvironment) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ProjectEntryEnvironment) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ProjectEntryEnvironment) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### SetCreatedAtNil

`func (o *ProjectEntryEnvironment) SetCreatedAtNil(b bool)`

 SetCreatedAtNil sets the value for CreatedAt to be an explicit nil

### UnsetCreatedAt
`func (o *ProjectEntryEnvironment) UnsetCreatedAt()`

UnsetCreatedAt ensures that no value is present for CreatedAt, not even an explicit nil
### GetState

`func (o *ProjectEntryEnvironment) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ProjectEntryEnvironment) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ProjectEntryEnvironment) SetState(v string)`

SetState sets State field to given value.


### GetWorkspaceRoot

`func (o *ProjectEntryEnvironment) GetWorkspaceRoot() string`

GetWorkspaceRoot returns the WorkspaceRoot field if non-nil, zero value otherwise.

### GetWorkspaceRootOk

`func (o *ProjectEntryEnvironment) GetWorkspaceRootOk() (*string, bool)`

GetWorkspaceRootOk returns a tuple with the WorkspaceRoot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaceRoot

`func (o *ProjectEntryEnvironment) SetWorkspaceRoot(v string)`

SetWorkspaceRoot sets WorkspaceRoot field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


