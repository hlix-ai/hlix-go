# ClusterFilesWritten

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Changed** | **bool** |  |
**Id** | **string** |  |
**Name** | **string** |  |
**PausedCampaigns** | Pointer to **int32** |  | [optional]
**Rebuilt** | Pointer to [**ClusterCreatedRebuilt**](ClusterCreatedRebuilt.md) |  | [optional]
**RevisionId** | **string** |  |

## Methods

### NewClusterFilesWritten

`func NewClusterFilesWritten(changed bool, id string, name string, revisionId string, ) *ClusterFilesWritten`

NewClusterFilesWritten instantiates a new ClusterFilesWritten object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterFilesWrittenWithDefaults

`func NewClusterFilesWrittenWithDefaults() *ClusterFilesWritten`

NewClusterFilesWrittenWithDefaults instantiates a new ClusterFilesWritten object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChanged

`func (o *ClusterFilesWritten) GetChanged() bool`

GetChanged returns the Changed field if non-nil, zero value otherwise.

### GetChangedOk

`func (o *ClusterFilesWritten) GetChangedOk() (*bool, bool)`

GetChangedOk returns a tuple with the Changed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChanged

`func (o *ClusterFilesWritten) SetChanged(v bool)`

SetChanged sets Changed field to given value.


### GetId

`func (o *ClusterFilesWritten) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterFilesWritten) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterFilesWritten) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *ClusterFilesWritten) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterFilesWritten) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterFilesWritten) SetName(v string)`

SetName sets Name field to given value.


### GetPausedCampaigns

`func (o *ClusterFilesWritten) GetPausedCampaigns() int32`

GetPausedCampaigns returns the PausedCampaigns field if non-nil, zero value otherwise.

### GetPausedCampaignsOk

`func (o *ClusterFilesWritten) GetPausedCampaignsOk() (*int32, bool)`

GetPausedCampaignsOk returns a tuple with the PausedCampaigns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedCampaigns

`func (o *ClusterFilesWritten) SetPausedCampaigns(v int32)`

SetPausedCampaigns sets PausedCampaigns field to given value.

### HasPausedCampaigns

`func (o *ClusterFilesWritten) HasPausedCampaigns() bool`

HasPausedCampaigns returns a boolean if a field has been set.

### GetRebuilt

`func (o *ClusterFilesWritten) GetRebuilt() ClusterCreatedRebuilt`

GetRebuilt returns the Rebuilt field if non-nil, zero value otherwise.

### GetRebuiltOk

`func (o *ClusterFilesWritten) GetRebuiltOk() (*ClusterCreatedRebuilt, bool)`

GetRebuiltOk returns a tuple with the Rebuilt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRebuilt

`func (o *ClusterFilesWritten) SetRebuilt(v ClusterCreatedRebuilt)`

SetRebuilt sets Rebuilt field to given value.

### HasRebuilt

`func (o *ClusterFilesWritten) HasRebuilt() bool`

HasRebuilt returns a boolean if a field has been set.

### GetRevisionId

`func (o *ClusterFilesWritten) GetRevisionId() string`

GetRevisionId returns the RevisionId field if non-nil, zero value otherwise.

### GetRevisionIdOk

`func (o *ClusterFilesWritten) GetRevisionIdOk() (*string, bool)`

GetRevisionIdOk returns a tuple with the RevisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevisionId

`func (o *ClusterFilesWritten) SetRevisionId(v string)`

SetRevisionId sets RevisionId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


