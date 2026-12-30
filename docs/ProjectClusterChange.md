# ProjectClusterChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Changed** | **bool** |  |
**Clusters** | [**[]ProjectClusterChangeClustersInner**](ProjectClusterChangeClustersInner.md) |  |
**PausedCampaigns** | Pointer to **int32** |  | [optional]
**RebuildsEnvironment** | Pointer to **bool** |  | [optional] [default to true]

## Methods

### NewProjectClusterChange

`func NewProjectClusterChange(changed bool, clusters []ProjectClusterChangeClustersInner, ) *ProjectClusterChange`

NewProjectClusterChange instantiates a new ProjectClusterChange object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectClusterChangeWithDefaults

`func NewProjectClusterChangeWithDefaults() *ProjectClusterChange`

NewProjectClusterChangeWithDefaults instantiates a new ProjectClusterChange object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChanged

`func (o *ProjectClusterChange) GetChanged() bool`

GetChanged returns the Changed field if non-nil, zero value otherwise.

### GetChangedOk

`func (o *ProjectClusterChange) GetChangedOk() (*bool, bool)`

GetChangedOk returns a tuple with the Changed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChanged

`func (o *ProjectClusterChange) SetChanged(v bool)`

SetChanged sets Changed field to given value.


### GetClusters

`func (o *ProjectClusterChange) GetClusters() []ProjectClusterChangeClustersInner`

GetClusters returns the Clusters field if non-nil, zero value otherwise.

### GetClustersOk

`func (o *ProjectClusterChange) GetClustersOk() (*[]ProjectClusterChangeClustersInner, bool)`

GetClustersOk returns a tuple with the Clusters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusters

`func (o *ProjectClusterChange) SetClusters(v []ProjectClusterChangeClustersInner)`

SetClusters sets Clusters field to given value.


### GetPausedCampaigns

`func (o *ProjectClusterChange) GetPausedCampaigns() int32`

GetPausedCampaigns returns the PausedCampaigns field if non-nil, zero value otherwise.

### GetPausedCampaignsOk

`func (o *ProjectClusterChange) GetPausedCampaignsOk() (*int32, bool)`

GetPausedCampaignsOk returns a tuple with the PausedCampaigns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedCampaigns

`func (o *ProjectClusterChange) SetPausedCampaigns(v int32)`

SetPausedCampaigns sets PausedCampaigns field to given value.

### HasPausedCampaigns

`func (o *ProjectClusterChange) HasPausedCampaigns() bool`

HasPausedCampaigns returns a boolean if a field has been set.

### GetRebuildsEnvironment

`func (o *ProjectClusterChange) GetRebuildsEnvironment() bool`

GetRebuildsEnvironment returns the RebuildsEnvironment field if non-nil, zero value otherwise.

### GetRebuildsEnvironmentOk

`func (o *ProjectClusterChange) GetRebuildsEnvironmentOk() (*bool, bool)`

GetRebuildsEnvironmentOk returns a tuple with the RebuildsEnvironment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRebuildsEnvironment

`func (o *ProjectClusterChange) SetRebuildsEnvironment(v bool)`

SetRebuildsEnvironment sets RebuildsEnvironment field to given value.

### HasRebuildsEnvironment

`func (o *ProjectClusterChange) HasRebuildsEnvironment() bool`

HasRebuildsEnvironment returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


