# PosthogStatusAuthorization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  |
**Projects** | [**[]ClockifyWorkspacesResponseWorkspacesInner**](ClockifyWorkspacesResponseWorkspacesInner.md) |  |
**Status** | **string** |  |

## Methods

### NewPosthogStatusAuthorization

`func NewPosthogStatusAuthorization(id string, projects []ClockifyWorkspacesResponseWorkspacesInner, status string, ) *PosthogStatusAuthorization`

NewPosthogStatusAuthorization instantiates a new PosthogStatusAuthorization object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPosthogStatusAuthorizationWithDefaults

`func NewPosthogStatusAuthorizationWithDefaults() *PosthogStatusAuthorization`

NewPosthogStatusAuthorizationWithDefaults instantiates a new PosthogStatusAuthorization object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetId

`func (o *PosthogStatusAuthorization) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PosthogStatusAuthorization) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PosthogStatusAuthorization) SetId(v string)`

SetId sets Id field to given value.


### GetProjects

`func (o *PosthogStatusAuthorization) GetProjects() []ClockifyWorkspacesResponseWorkspacesInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *PosthogStatusAuthorization) GetProjectsOk() (*[]ClockifyWorkspacesResponseWorkspacesInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *PosthogStatusAuthorization) SetProjects(v []ClockifyWorkspacesResponseWorkspacesInner)`

SetProjects sets Projects field to given value.


### GetStatus

`func (o *PosthogStatusAuthorization) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PosthogStatusAuthorization) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PosthogStatusAuthorization) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


