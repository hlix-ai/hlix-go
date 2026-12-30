# ClusterFilesRepository

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Branch** | **string** |  |
**Editing** | **bool** |  |
**From** | Pointer to **string** |  | [optional]
**FromChanged** | Pointer to **bool** |  | [optional] [default to true]
**ProjectId** | **string** |  |
**RepoId** | **string** |  |
**Sha** | **string** |  |
**TooLarge** | Pointer to **[]string** |  | [optional]

## Methods

### NewClusterFilesRepository

`func NewClusterFilesRepository(branch string, editing bool, projectId string, repoId string, sha string, ) *ClusterFilesRepository`

NewClusterFilesRepository instantiates a new ClusterFilesRepository object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterFilesRepositoryWithDefaults

`func NewClusterFilesRepositoryWithDefaults() *ClusterFilesRepository`

NewClusterFilesRepositoryWithDefaults instantiates a new ClusterFilesRepository object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBranch

`func (o *ClusterFilesRepository) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *ClusterFilesRepository) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *ClusterFilesRepository) SetBranch(v string)`

SetBranch sets Branch field to given value.


### GetEditing

`func (o *ClusterFilesRepository) GetEditing() bool`

GetEditing returns the Editing field if non-nil, zero value otherwise.

### GetEditingOk

`func (o *ClusterFilesRepository) GetEditingOk() (*bool, bool)`

GetEditingOk returns a tuple with the Editing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEditing

`func (o *ClusterFilesRepository) SetEditing(v bool)`

SetEditing sets Editing field to given value.


### GetFrom

`func (o *ClusterFilesRepository) GetFrom() string`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *ClusterFilesRepository) GetFromOk() (*string, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *ClusterFilesRepository) SetFrom(v string)`

SetFrom sets From field to given value.

### HasFrom

`func (o *ClusterFilesRepository) HasFrom() bool`

HasFrom returns a boolean if a field has been set.

### GetFromChanged

`func (o *ClusterFilesRepository) GetFromChanged() bool`

GetFromChanged returns the FromChanged field if non-nil, zero value otherwise.

### GetFromChangedOk

`func (o *ClusterFilesRepository) GetFromChangedOk() (*bool, bool)`

GetFromChangedOk returns a tuple with the FromChanged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFromChanged

`func (o *ClusterFilesRepository) SetFromChanged(v bool)`

SetFromChanged sets FromChanged field to given value.

### HasFromChanged

`func (o *ClusterFilesRepository) HasFromChanged() bool`

HasFromChanged returns a boolean if a field has been set.

### GetProjectId

`func (o *ClusterFilesRepository) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterFilesRepository) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterFilesRepository) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRepoId

`func (o *ClusterFilesRepository) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *ClusterFilesRepository) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *ClusterFilesRepository) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.


### GetSha

`func (o *ClusterFilesRepository) GetSha() string`

GetSha returns the Sha field if non-nil, zero value otherwise.

### GetShaOk

`func (o *ClusterFilesRepository) GetShaOk() (*string, bool)`

GetShaOk returns a tuple with the Sha field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha

`func (o *ClusterFilesRepository) SetSha(v string)`

SetSha sets Sha field to given value.


### GetTooLarge

`func (o *ClusterFilesRepository) GetTooLarge() []string`

GetTooLarge returns the TooLarge field if non-nil, zero value otherwise.

### GetTooLargeOk

`func (o *ClusterFilesRepository) GetTooLargeOk() (*[]string, bool)`

GetTooLargeOk returns a tuple with the TooLarge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTooLarge

`func (o *ClusterFilesRepository) SetTooLarge(v []string)`

SetTooLarge sets TooLarge field to given value.

### HasTooLarge

`func (o *ClusterFilesRepository) HasTooLarge() bool`

HasTooLarge returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


