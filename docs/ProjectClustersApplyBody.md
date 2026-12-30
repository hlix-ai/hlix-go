# ProjectClustersApplyBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DryRun** | Pointer to **bool** |  | [optional]
**Files** | **map[string]string** |  |
**Update** | Pointer to **[]string** |  | [optional]

## Methods

### NewProjectClustersApplyBody

`func NewProjectClustersApplyBody(files map[string]string, ) *ProjectClustersApplyBody`

NewProjectClustersApplyBody instantiates a new ProjectClustersApplyBody object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectClustersApplyBodyWithDefaults

`func NewProjectClustersApplyBodyWithDefaults() *ProjectClustersApplyBody`

NewProjectClustersApplyBodyWithDefaults instantiates a new ProjectClustersApplyBody object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDryRun

`func (o *ProjectClustersApplyBody) GetDryRun() bool`

GetDryRun returns the DryRun field if non-nil, zero value otherwise.

### GetDryRunOk

`func (o *ProjectClustersApplyBody) GetDryRunOk() (*bool, bool)`

GetDryRunOk returns a tuple with the DryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDryRun

`func (o *ProjectClustersApplyBody) SetDryRun(v bool)`

SetDryRun sets DryRun field to given value.

### HasDryRun

`func (o *ProjectClustersApplyBody) HasDryRun() bool`

HasDryRun returns a boolean if a field has been set.

### GetFiles

`func (o *ProjectClustersApplyBody) GetFiles() map[string]string`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *ProjectClustersApplyBody) GetFilesOk() (*map[string]string, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *ProjectClustersApplyBody) SetFiles(v map[string]string)`

SetFiles sets Files field to given value.


### GetUpdate

`func (o *ProjectClustersApplyBody) GetUpdate() []string`

GetUpdate returns the Update field if non-nil, zero value otherwise.

### GetUpdateOk

`func (o *ProjectClustersApplyBody) GetUpdateOk() (*[]string, bool)`

GetUpdateOk returns a tuple with the Update field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdate

`func (o *ProjectClustersApplyBody) SetUpdate(v []string)`

SetUpdate sets Update field to given value.

### HasUpdate

`func (o *ProjectClustersApplyBody) HasUpdate() bool`

HasUpdate returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


