# ClusterCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BlockedBy** | Pointer to **string** | A file outside this editor with a mistake: only this cluster was checked, not its place in the project. | [optional]
**FileCount** | **int32** |  |
**Issues** | [**[]ClusterCheckIssuesInner**](ClusterCheckIssuesInner.md) |  |
**Notes** | **[]string** |  |
**Notices** | [**[]ClusterCheckNoticesInner**](ClusterCheckNoticesInner.md) |  |
**Ok** | **bool** |  |
**TooLarge** | Pointer to **bool** | &#x60;blockedBy&#x60; is over the size limits of cluster files, so it was not read. | [optional] [default to true]
**Unchecked** | Pointer to **bool** | Something the files need could not be reached, so they were not checked. | [optional] [default to true]

## Methods

### NewClusterCheck

`func NewClusterCheck(fileCount int32, issues []ClusterCheckIssuesInner, notes []string, notices []ClusterCheckNoticesInner, ok bool, ) *ClusterCheck`

NewClusterCheck instantiates a new ClusterCheck object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterCheckWithDefaults

`func NewClusterCheckWithDefaults() *ClusterCheck`

NewClusterCheckWithDefaults instantiates a new ClusterCheck object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBlockedBy

`func (o *ClusterCheck) GetBlockedBy() string`

GetBlockedBy returns the BlockedBy field if non-nil, zero value otherwise.

### GetBlockedByOk

`func (o *ClusterCheck) GetBlockedByOk() (*string, bool)`

GetBlockedByOk returns a tuple with the BlockedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockedBy

`func (o *ClusterCheck) SetBlockedBy(v string)`

SetBlockedBy sets BlockedBy field to given value.

### HasBlockedBy

`func (o *ClusterCheck) HasBlockedBy() bool`

HasBlockedBy returns a boolean if a field has been set.

### GetFileCount

`func (o *ClusterCheck) GetFileCount() int32`

GetFileCount returns the FileCount field if non-nil, zero value otherwise.

### GetFileCountOk

`func (o *ClusterCheck) GetFileCountOk() (*int32, bool)`

GetFileCountOk returns a tuple with the FileCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileCount

`func (o *ClusterCheck) SetFileCount(v int32)`

SetFileCount sets FileCount field to given value.


### GetIssues

`func (o *ClusterCheck) GetIssues() []ClusterCheckIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *ClusterCheck) GetIssuesOk() (*[]ClusterCheckIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *ClusterCheck) SetIssues(v []ClusterCheckIssuesInner)`

SetIssues sets Issues field to given value.


### GetNotes

`func (o *ClusterCheck) GetNotes() []string`

GetNotes returns the Notes field if non-nil, zero value otherwise.

### GetNotesOk

`func (o *ClusterCheck) GetNotesOk() (*[]string, bool)`

GetNotesOk returns a tuple with the Notes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotes

`func (o *ClusterCheck) SetNotes(v []string)`

SetNotes sets Notes field to given value.


### GetNotices

`func (o *ClusterCheck) GetNotices() []ClusterCheckNoticesInner`

GetNotices returns the Notices field if non-nil, zero value otherwise.

### GetNoticesOk

`func (o *ClusterCheck) GetNoticesOk() (*[]ClusterCheckNoticesInner, bool)`

GetNoticesOk returns a tuple with the Notices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotices

`func (o *ClusterCheck) SetNotices(v []ClusterCheckNoticesInner)`

SetNotices sets Notices field to given value.


### GetOk

`func (o *ClusterCheck) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *ClusterCheck) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *ClusterCheck) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetTooLarge

`func (o *ClusterCheck) GetTooLarge() bool`

GetTooLarge returns the TooLarge field if non-nil, zero value otherwise.

### GetTooLargeOk

`func (o *ClusterCheck) GetTooLargeOk() (*bool, bool)`

GetTooLargeOk returns a tuple with the TooLarge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTooLarge

`func (o *ClusterCheck) SetTooLarge(v bool)`

SetTooLarge sets TooLarge field to given value.

### HasTooLarge

`func (o *ClusterCheck) HasTooLarge() bool`

HasTooLarge returns a boolean if a field has been set.

### GetUnchecked

`func (o *ClusterCheck) GetUnchecked() bool`

GetUnchecked returns the Unchecked field if non-nil, zero value otherwise.

### GetUncheckedOk

`func (o *ClusterCheck) GetUncheckedOk() (*bool, bool)`

GetUncheckedOk returns a tuple with the Unchecked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnchecked

`func (o *ClusterCheck) SetUnchecked(v bool)`

SetUnchecked sets Unchecked field to given value.

### HasUnchecked

`func (o *ClusterCheck) HasUnchecked() bool`

HasUnchecked returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


