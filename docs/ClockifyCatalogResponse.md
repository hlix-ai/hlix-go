# ClockifyCatalogResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FromCache** | **bool** |  |
**Projects** | [**[]ClockifyCatalogResponseProjectsInner**](ClockifyCatalogResponseProjectsInner.md) |  |
**Region** | **string** |  |
**Tags** | [**[]ClockifyCatalogResponseTagsInner**](ClockifyCatalogResponseTagsInner.md) |  |
**UpdatedAt** | **string** |  |
**User** | [**ClockifyCatalogResponseUser**](ClockifyCatalogResponseUser.md) |  |
**WorkspaceId** | **string** |  |

## Methods

### NewClockifyCatalogResponse

`func NewClockifyCatalogResponse(fromCache bool, projects []ClockifyCatalogResponseProjectsInner, region string, tags []ClockifyCatalogResponseTagsInner, updatedAt string, user ClockifyCatalogResponseUser, workspaceId string, ) *ClockifyCatalogResponse`

NewClockifyCatalogResponse instantiates a new ClockifyCatalogResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClockifyCatalogResponseWithDefaults

`func NewClockifyCatalogResponseWithDefaults() *ClockifyCatalogResponse`

NewClockifyCatalogResponseWithDefaults instantiates a new ClockifyCatalogResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetFromCache

`func (o *ClockifyCatalogResponse) GetFromCache() bool`

GetFromCache returns the FromCache field if non-nil, zero value otherwise.

### GetFromCacheOk

`func (o *ClockifyCatalogResponse) GetFromCacheOk() (*bool, bool)`

GetFromCacheOk returns a tuple with the FromCache field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFromCache

`func (o *ClockifyCatalogResponse) SetFromCache(v bool)`

SetFromCache sets FromCache field to given value.


### GetProjects

`func (o *ClockifyCatalogResponse) GetProjects() []ClockifyCatalogResponseProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ClockifyCatalogResponse) GetProjectsOk() (*[]ClockifyCatalogResponseProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ClockifyCatalogResponse) SetProjects(v []ClockifyCatalogResponseProjectsInner)`

SetProjects sets Projects field to given value.


### GetRegion

`func (o *ClockifyCatalogResponse) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *ClockifyCatalogResponse) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *ClockifyCatalogResponse) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetTags

`func (o *ClockifyCatalogResponse) GetTags() []ClockifyCatalogResponseTagsInner`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ClockifyCatalogResponse) GetTagsOk() (*[]ClockifyCatalogResponseTagsInner, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ClockifyCatalogResponse) SetTags(v []ClockifyCatalogResponseTagsInner)`

SetTags sets Tags field to given value.


### GetUpdatedAt

`func (o *ClockifyCatalogResponse) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ClockifyCatalogResponse) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ClockifyCatalogResponse) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetUser

`func (o *ClockifyCatalogResponse) GetUser() ClockifyCatalogResponseUser`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *ClockifyCatalogResponse) GetUserOk() (*ClockifyCatalogResponseUser, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *ClockifyCatalogResponse) SetUser(v ClockifyCatalogResponseUser)`

SetUser sets User field to given value.


### GetWorkspaceId

`func (o *ClockifyCatalogResponse) GetWorkspaceId() string`

GetWorkspaceId returns the WorkspaceId field if non-nil, zero value otherwise.

### GetWorkspaceIdOk

`func (o *ClockifyCatalogResponse) GetWorkspaceIdOk() (*string, bool)`

GetWorkspaceIdOk returns a tuple with the WorkspaceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaceId

`func (o *ClockifyCatalogResponse) SetWorkspaceId(v string)`

SetWorkspaceId sets WorkspaceId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


