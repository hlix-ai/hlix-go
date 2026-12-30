# ClusterFiles

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Files** | [**[]ClusterCheckBodyAnyOfFilesInner**](ClusterCheckBodyAnyOfFilesInner.md) |  |
**Repository** | Pointer to [**ClusterFilesRepository**](ClusterFilesRepository.md) |  | [optional]
**RevisionId** | **NullableString** |  |
**Root** | **string** |  |
**Unread** | Pointer to **string** | Why a caller who may change the project&#39;s files gets the stored ones: the repository did not answer, or its branch does not hold this cluster. | [optional]

## Methods

### NewClusterFiles

`func NewClusterFiles(files []ClusterCheckBodyAnyOfFilesInner, revisionId NullableString, root string, ) *ClusterFiles`

NewClusterFiles instantiates a new ClusterFiles object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterFilesWithDefaults

`func NewClusterFilesWithDefaults() *ClusterFiles`

NewClusterFilesWithDefaults instantiates a new ClusterFiles object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetFiles

`func (o *ClusterFiles) GetFiles() []ClusterCheckBodyAnyOfFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *ClusterFiles) GetFilesOk() (*[]ClusterCheckBodyAnyOfFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *ClusterFiles) SetFiles(v []ClusterCheckBodyAnyOfFilesInner)`

SetFiles sets Files field to given value.


### GetRepository

`func (o *ClusterFiles) GetRepository() ClusterFilesRepository`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *ClusterFiles) GetRepositoryOk() (*ClusterFilesRepository, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *ClusterFiles) SetRepository(v ClusterFilesRepository)`

SetRepository sets Repository field to given value.

### HasRepository

`func (o *ClusterFiles) HasRepository() bool`

HasRepository returns a boolean if a field has been set.

### GetRevisionId

`func (o *ClusterFiles) GetRevisionId() string`

GetRevisionId returns the RevisionId field if non-nil, zero value otherwise.

### GetRevisionIdOk

`func (o *ClusterFiles) GetRevisionIdOk() (*string, bool)`

GetRevisionIdOk returns a tuple with the RevisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevisionId

`func (o *ClusterFiles) SetRevisionId(v string)`

SetRevisionId sets RevisionId field to given value.


### SetRevisionIdNil

`func (o *ClusterFiles) SetRevisionIdNil(b bool)`

 SetRevisionIdNil sets the value for RevisionId to be an explicit nil

### UnsetRevisionId
`func (o *ClusterFiles) UnsetRevisionId()`

UnsetRevisionId ensures that no value is present for RevisionId, not even an explicit nil
### GetRoot

`func (o *ClusterFiles) GetRoot() string`

GetRoot returns the Root field if non-nil, zero value otherwise.

### GetRootOk

`func (o *ClusterFiles) GetRootOk() (*string, bool)`

GetRootOk returns a tuple with the Root field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoot

`func (o *ClusterFiles) SetRoot(v string)`

SetRoot sets Root field to given value.


### GetUnread

`func (o *ClusterFiles) GetUnread() string`

GetUnread returns the Unread field if non-nil, zero value otherwise.

### GetUnreadOk

`func (o *ClusterFiles) GetUnreadOk() (*string, bool)`

GetUnreadOk returns a tuple with the Unread field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnread

`func (o *ClusterFiles) SetUnread(v string)`

SetUnread sets Unread field to given value.

### HasUnread

`func (o *ClusterFiles) HasUnread() bool`

HasUnread returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


