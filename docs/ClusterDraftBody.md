# ClusterDraftBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Change** | Pointer to **string** |  | [optional]
**Files** | Pointer to [**[]ClusterCheckBodyAnyOfFilesInner**](ClusterCheckBodyAnyOfFilesInner.md) |  | [optional]
**ProjectId** | Pointer to **string** |  | [optional]
**Prompt** | **string** |  |
**Start** | Pointer to [**ClusterDraftBodyStart**](ClusterDraftBodyStart.md) |  | [optional]

## Methods

### NewClusterDraftBody

`func NewClusterDraftBody(prompt string, ) *ClusterDraftBody`

NewClusterDraftBody instantiates a new ClusterDraftBody object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterDraftBodyWithDefaults

`func NewClusterDraftBodyWithDefaults() *ClusterDraftBody`

NewClusterDraftBodyWithDefaults instantiates a new ClusterDraftBody object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChange

`func (o *ClusterDraftBody) GetChange() string`

GetChange returns the Change field if non-nil, zero value otherwise.

### GetChangeOk

`func (o *ClusterDraftBody) GetChangeOk() (*string, bool)`

GetChangeOk returns a tuple with the Change field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChange

`func (o *ClusterDraftBody) SetChange(v string)`

SetChange sets Change field to given value.

### HasChange

`func (o *ClusterDraftBody) HasChange() bool`

HasChange returns a boolean if a field has been set.

### GetFiles

`func (o *ClusterDraftBody) GetFiles() []ClusterCheckBodyAnyOfFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *ClusterDraftBody) GetFilesOk() (*[]ClusterCheckBodyAnyOfFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *ClusterDraftBody) SetFiles(v []ClusterCheckBodyAnyOfFilesInner)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *ClusterDraftBody) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetProjectId

`func (o *ClusterDraftBody) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterDraftBody) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterDraftBody) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *ClusterDraftBody) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetPrompt

`func (o *ClusterDraftBody) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *ClusterDraftBody) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *ClusterDraftBody) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetStart

`func (o *ClusterDraftBody) GetStart() ClusterDraftBodyStart`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *ClusterDraftBody) GetStartOk() (*ClusterDraftBodyStart, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *ClusterDraftBody) SetStart(v ClusterDraftBodyStart)`

SetStart sets Start field to given value.

### HasStart

`func (o *ClusterDraftBody) HasStart() bool`

HasStart returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


