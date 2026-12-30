# ClusterCreated

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  |
**Name** | **string** |  |
**PullRequestUrl** | **NullableString** |  |
**Rebuilt** | Pointer to [**ClusterCreatedRebuilt**](ClusterCreatedRebuilt.md) |  | [optional]
**SavedAs** | **string** |  |

## Methods

### NewClusterCreated

`func NewClusterCreated(id string, name string, pullRequestUrl NullableString, savedAs string, ) *ClusterCreated`

NewClusterCreated instantiates a new ClusterCreated object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterCreatedWithDefaults

`func NewClusterCreatedWithDefaults() *ClusterCreated`

NewClusterCreatedWithDefaults instantiates a new ClusterCreated object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetId

`func (o *ClusterCreated) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterCreated) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterCreated) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *ClusterCreated) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterCreated) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterCreated) SetName(v string)`

SetName sets Name field to given value.


### GetPullRequestUrl

`func (o *ClusterCreated) GetPullRequestUrl() string`

GetPullRequestUrl returns the PullRequestUrl field if non-nil, zero value otherwise.

### GetPullRequestUrlOk

`func (o *ClusterCreated) GetPullRequestUrlOk() (*string, bool)`

GetPullRequestUrlOk returns a tuple with the PullRequestUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPullRequestUrl

`func (o *ClusterCreated) SetPullRequestUrl(v string)`

SetPullRequestUrl sets PullRequestUrl field to given value.


### SetPullRequestUrlNil

`func (o *ClusterCreated) SetPullRequestUrlNil(b bool)`

 SetPullRequestUrlNil sets the value for PullRequestUrl to be an explicit nil

### UnsetPullRequestUrl
`func (o *ClusterCreated) UnsetPullRequestUrl()`

UnsetPullRequestUrl ensures that no value is present for PullRequestUrl, not even an explicit nil
### GetRebuilt

`func (o *ClusterCreated) GetRebuilt() ClusterCreatedRebuilt`

GetRebuilt returns the Rebuilt field if non-nil, zero value otherwise.

### GetRebuiltOk

`func (o *ClusterCreated) GetRebuiltOk() (*ClusterCreatedRebuilt, bool)`

GetRebuiltOk returns a tuple with the Rebuilt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRebuilt

`func (o *ClusterCreated) SetRebuilt(v ClusterCreatedRebuilt)`

SetRebuilt sets Rebuilt field to given value.

### HasRebuilt

`func (o *ClusterCreated) HasRebuilt() bool`

HasRebuilt returns a boolean if a field has been set.

### GetSavedAs

`func (o *ClusterCreated) GetSavedAs() string`

GetSavedAs returns the SavedAs field if non-nil, zero value otherwise.

### GetSavedAsOk

`func (o *ClusterCreated) GetSavedAsOk() (*string, bool)`

GetSavedAsOk returns a tuple with the SavedAs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSavedAs

`func (o *ClusterCreated) SetSavedAs(v string)`

SetSavedAs sets SavedAs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


