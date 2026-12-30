# ClockifyWorkspacesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**User** | [**ClockifyCatalogResponseUser**](ClockifyCatalogResponseUser.md) |  |
**Workspaces** | [**[]ClockifyWorkspacesResponseWorkspacesInner**](ClockifyWorkspacesResponseWorkspacesInner.md) |  |

## Methods

### NewClockifyWorkspacesResponse

`func NewClockifyWorkspacesResponse(user ClockifyCatalogResponseUser, workspaces []ClockifyWorkspacesResponseWorkspacesInner, ) *ClockifyWorkspacesResponse`

NewClockifyWorkspacesResponse instantiates a new ClockifyWorkspacesResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClockifyWorkspacesResponseWithDefaults

`func NewClockifyWorkspacesResponseWithDefaults() *ClockifyWorkspacesResponse`

NewClockifyWorkspacesResponseWithDefaults instantiates a new ClockifyWorkspacesResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetUser

`func (o *ClockifyWorkspacesResponse) GetUser() ClockifyCatalogResponseUser`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *ClockifyWorkspacesResponse) GetUserOk() (*ClockifyCatalogResponseUser, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *ClockifyWorkspacesResponse) SetUser(v ClockifyCatalogResponseUser)`

SetUser sets User field to given value.


### GetWorkspaces

`func (o *ClockifyWorkspacesResponse) GetWorkspaces() []ClockifyWorkspacesResponseWorkspacesInner`

GetWorkspaces returns the Workspaces field if non-nil, zero value otherwise.

### GetWorkspacesOk

`func (o *ClockifyWorkspacesResponse) GetWorkspacesOk() (*[]ClockifyWorkspacesResponseWorkspacesInner, bool)`

GetWorkspacesOk returns a tuple with the Workspaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaces

`func (o *ClockifyWorkspacesResponse) SetWorkspaces(v []ClockifyWorkspacesResponseWorkspacesInner)`

SetWorkspaces sets Workspaces field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


