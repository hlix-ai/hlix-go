# ClusterFilesWriteBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseRevisionId** | **string** |  |
**Files** | **map[string]string** |  |

## Methods

### NewClusterFilesWriteBody

`func NewClusterFilesWriteBody(baseRevisionId string, files map[string]string, ) *ClusterFilesWriteBody`

NewClusterFilesWriteBody instantiates a new ClusterFilesWriteBody object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterFilesWriteBodyWithDefaults

`func NewClusterFilesWriteBodyWithDefaults() *ClusterFilesWriteBody`

NewClusterFilesWriteBodyWithDefaults instantiates a new ClusterFilesWriteBody object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBaseRevisionId

`func (o *ClusterFilesWriteBody) GetBaseRevisionId() string`

GetBaseRevisionId returns the BaseRevisionId field if non-nil, zero value otherwise.

### GetBaseRevisionIdOk

`func (o *ClusterFilesWriteBody) GetBaseRevisionIdOk() (*string, bool)`

GetBaseRevisionIdOk returns a tuple with the BaseRevisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseRevisionId

`func (o *ClusterFilesWriteBody) SetBaseRevisionId(v string)`

SetBaseRevisionId sets BaseRevisionId field to given value.


### GetFiles

`func (o *ClusterFilesWriteBody) GetFiles() map[string]string`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *ClusterFilesWriteBody) GetFilesOk() (*map[string]string, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *ClusterFilesWriteBody) SetFiles(v map[string]string)`

SetFiles sets Files field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


