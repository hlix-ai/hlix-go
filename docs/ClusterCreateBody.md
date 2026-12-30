# ClusterCreateBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Files** | [**[]ClusterCheckBodyAnyOfFilesInner**](ClusterCheckBodyAnyOfFilesInner.md) |  |
**Name** | **string** |  |
**ProjectIds** | Pointer to **[]string** |  | [optional]

## Methods

### NewClusterCreateBody

`func NewClusterCreateBody(files []ClusterCheckBodyAnyOfFilesInner, name string, ) *ClusterCreateBody`

NewClusterCreateBody instantiates a new ClusterCreateBody object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterCreateBodyWithDefaults

`func NewClusterCreateBodyWithDefaults() *ClusterCreateBody`

NewClusterCreateBodyWithDefaults instantiates a new ClusterCreateBody object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetFiles

`func (o *ClusterCreateBody) GetFiles() []ClusterCheckBodyAnyOfFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *ClusterCreateBody) GetFilesOk() (*[]ClusterCheckBodyAnyOfFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *ClusterCreateBody) SetFiles(v []ClusterCheckBodyAnyOfFilesInner)`

SetFiles sets Files field to given value.


### GetName

`func (o *ClusterCreateBody) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterCreateBody) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterCreateBody) SetName(v string)`

SetName sets Name field to given value.


### GetProjectIds

`func (o *ClusterCreateBody) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *ClusterCreateBody) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *ClusterCreateBody) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.

### HasProjectIds

`func (o *ClusterCreateBody) HasProjectIds() bool`

HasProjectIds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


