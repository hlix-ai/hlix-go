# AdhocPreview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **string** |  |
**RepoId** | Pointer to **string** |  | [optional]
**Target** | [**AdhocPreviewTarget**](AdhocPreviewTarget.md) |  |

## Methods

### NewAdhocPreview

`func NewAdhocPreview(projectId string, target AdhocPreviewTarget, ) *AdhocPreview`

NewAdhocPreview instantiates a new AdhocPreview object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAdhocPreviewWithDefaults

`func NewAdhocPreviewWithDefaults() *AdhocPreview`

NewAdhocPreviewWithDefaults instantiates a new AdhocPreview object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetProjectId

`func (o *AdhocPreview) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *AdhocPreview) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *AdhocPreview) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRepoId

`func (o *AdhocPreview) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *AdhocPreview) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *AdhocPreview) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.

### HasRepoId

`func (o *AdhocPreview) HasRepoId() bool`

HasRepoId returns a boolean if a field has been set.

### GetTarget

`func (o *AdhocPreview) GetTarget() AdhocPreviewTarget`

GetTarget returns the Target field if non-nil, zero value otherwise.

### GetTargetOk

`func (o *AdhocPreview) GetTargetOk() (*AdhocPreviewTarget, bool)`

GetTargetOk returns a tuple with the Target field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTarget

`func (o *AdhocPreview) SetTarget(v AdhocPreviewTarget)`

SetTarget sets Target field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


