# ClusterBenchmarkStartBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConfirmEstimateMicros** | **int64** |  |
**ProjectId** | **string** |  |
**Replay** | Pointer to [**ClusterBenchmarkStartBodyReplay**](ClusterBenchmarkStartBodyReplay.md) |  | [optional]

## Methods

### NewClusterBenchmarkStartBody

`func NewClusterBenchmarkStartBody(confirmEstimateMicros int64, projectId string, ) *ClusterBenchmarkStartBody`

NewClusterBenchmarkStartBody instantiates a new ClusterBenchmarkStartBody object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterBenchmarkStartBodyWithDefaults

`func NewClusterBenchmarkStartBodyWithDefaults() *ClusterBenchmarkStartBody`

NewClusterBenchmarkStartBodyWithDefaults instantiates a new ClusterBenchmarkStartBody object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetConfirmEstimateMicros

`func (o *ClusterBenchmarkStartBody) GetConfirmEstimateMicros() int64`

GetConfirmEstimateMicros returns the ConfirmEstimateMicros field if non-nil, zero value otherwise.

### GetConfirmEstimateMicrosOk

`func (o *ClusterBenchmarkStartBody) GetConfirmEstimateMicrosOk() (*int64, bool)`

GetConfirmEstimateMicrosOk returns a tuple with the ConfirmEstimateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfirmEstimateMicros

`func (o *ClusterBenchmarkStartBody) SetConfirmEstimateMicros(v int64)`

SetConfirmEstimateMicros sets ConfirmEstimateMicros field to given value.


### GetProjectId

`func (o *ClusterBenchmarkStartBody) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterBenchmarkStartBody) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterBenchmarkStartBody) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetReplay

`func (o *ClusterBenchmarkStartBody) GetReplay() ClusterBenchmarkStartBodyReplay`

GetReplay returns the Replay field if non-nil, zero value otherwise.

### GetReplayOk

`func (o *ClusterBenchmarkStartBody) GetReplayOk() (*ClusterBenchmarkStartBodyReplay, bool)`

GetReplayOk returns a tuple with the Replay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplay

`func (o *ClusterBenchmarkStartBody) SetReplay(v ClusterBenchmarkStartBodyReplay)`

SetReplay sets Replay field to given value.

### HasReplay

`func (o *ClusterBenchmarkStartBody) HasReplay() bool`

HasReplay returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


