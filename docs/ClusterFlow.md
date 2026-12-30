# ClusterFlow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CycleTimeMs** | [**ClusterFlowCycleTimeMs**](ClusterFlowCycleTimeMs.md) |  |
**FirstTryReviewPass** | **NullableFloat32** |  |
**SampleSize** | **float32** |  |

## Methods

### NewClusterFlow

`func NewClusterFlow(cycleTimeMs ClusterFlowCycleTimeMs, firstTryReviewPass NullableFloat32, sampleSize float32, ) *ClusterFlow`

NewClusterFlow instantiates a new ClusterFlow object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterFlowWithDefaults

`func NewClusterFlowWithDefaults() *ClusterFlow`

NewClusterFlowWithDefaults instantiates a new ClusterFlow object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCycleTimeMs

`func (o *ClusterFlow) GetCycleTimeMs() ClusterFlowCycleTimeMs`

GetCycleTimeMs returns the CycleTimeMs field if non-nil, zero value otherwise.

### GetCycleTimeMsOk

`func (o *ClusterFlow) GetCycleTimeMsOk() (*ClusterFlowCycleTimeMs, bool)`

GetCycleTimeMsOk returns a tuple with the CycleTimeMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleTimeMs

`func (o *ClusterFlow) SetCycleTimeMs(v ClusterFlowCycleTimeMs)`

SetCycleTimeMs sets CycleTimeMs field to given value.


### GetFirstTryReviewPass

`func (o *ClusterFlow) GetFirstTryReviewPass() float32`

GetFirstTryReviewPass returns the FirstTryReviewPass field if non-nil, zero value otherwise.

### GetFirstTryReviewPassOk

`func (o *ClusterFlow) GetFirstTryReviewPassOk() (*float32, bool)`

GetFirstTryReviewPassOk returns a tuple with the FirstTryReviewPass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstTryReviewPass

`func (o *ClusterFlow) SetFirstTryReviewPass(v float32)`

SetFirstTryReviewPass sets FirstTryReviewPass field to given value.


### SetFirstTryReviewPassNil

`func (o *ClusterFlow) SetFirstTryReviewPassNil(b bool)`

 SetFirstTryReviewPassNil sets the value for FirstTryReviewPass to be an explicit nil

### UnsetFirstTryReviewPass
`func (o *ClusterFlow) UnsetFirstTryReviewPass()`

UnsetFirstTryReviewPass ensures that no value is present for FirstTryReviewPass, not even an explicit nil
### GetSampleSize

`func (o *ClusterFlow) GetSampleSize() float32`

GetSampleSize returns the SampleSize field if non-nil, zero value otherwise.

### GetSampleSizeOk

`func (o *ClusterFlow) GetSampleSizeOk() (*float32, bool)`

GetSampleSizeOk returns a tuple with the SampleSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSampleSize

`func (o *ClusterFlow) SetSampleSize(v float32)`

SetSampleSize sets SampleSize field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


