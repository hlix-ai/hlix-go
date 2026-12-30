# ClusterInsightsReportDeliveryBefore

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutonomousCycles** | **int32** |  |
**AutonomyRate** | **NullableFloat32** |  |
**Closed** | **int32** |  |
**CostPerMergedCycleMicros** | **NullableInt64** |  |
**MedianTimeToMergeMs** | **NullableInt32** |  |
**Merged** | **int32** |  |
**ReviewedCycles** | **int32** |  |
**ReworkCycles** | **int32** |  |
**ReworkRate** | **NullableFloat32** |  |

## Methods

### NewClusterInsightsReportDeliveryBefore

`func NewClusterInsightsReportDeliveryBefore(autonomousCycles int32, autonomyRate NullableFloat32, closed int32, costPerMergedCycleMicros NullableInt64, medianTimeToMergeMs NullableInt32, merged int32, reviewedCycles int32, reworkCycles int32, reworkRate NullableFloat32, ) *ClusterInsightsReportDeliveryBefore`

NewClusterInsightsReportDeliveryBefore instantiates a new ClusterInsightsReportDeliveryBefore object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterInsightsReportDeliveryBeforeWithDefaults

`func NewClusterInsightsReportDeliveryBeforeWithDefaults() *ClusterInsightsReportDeliveryBefore`

NewClusterInsightsReportDeliveryBeforeWithDefaults instantiates a new ClusterInsightsReportDeliveryBefore object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutonomousCycles

`func (o *ClusterInsightsReportDeliveryBefore) GetAutonomousCycles() int32`

GetAutonomousCycles returns the AutonomousCycles field if non-nil, zero value otherwise.

### GetAutonomousCyclesOk

`func (o *ClusterInsightsReportDeliveryBefore) GetAutonomousCyclesOk() (*int32, bool)`

GetAutonomousCyclesOk returns a tuple with the AutonomousCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomousCycles

`func (o *ClusterInsightsReportDeliveryBefore) SetAutonomousCycles(v int32)`

SetAutonomousCycles sets AutonomousCycles field to given value.


### GetAutonomyRate

`func (o *ClusterInsightsReportDeliveryBefore) GetAutonomyRate() float32`

GetAutonomyRate returns the AutonomyRate field if non-nil, zero value otherwise.

### GetAutonomyRateOk

`func (o *ClusterInsightsReportDeliveryBefore) GetAutonomyRateOk() (*float32, bool)`

GetAutonomyRateOk returns a tuple with the AutonomyRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomyRate

`func (o *ClusterInsightsReportDeliveryBefore) SetAutonomyRate(v float32)`

SetAutonomyRate sets AutonomyRate field to given value.


### SetAutonomyRateNil

`func (o *ClusterInsightsReportDeliveryBefore) SetAutonomyRateNil(b bool)`

 SetAutonomyRateNil sets the value for AutonomyRate to be an explicit nil

### UnsetAutonomyRate
`func (o *ClusterInsightsReportDeliveryBefore) UnsetAutonomyRate()`

UnsetAutonomyRate ensures that no value is present for AutonomyRate, not even an explicit nil
### GetClosed

`func (o *ClusterInsightsReportDeliveryBefore) GetClosed() int32`

GetClosed returns the Closed field if non-nil, zero value otherwise.

### GetClosedOk

`func (o *ClusterInsightsReportDeliveryBefore) GetClosedOk() (*int32, bool)`

GetClosedOk returns a tuple with the Closed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosed

`func (o *ClusterInsightsReportDeliveryBefore) SetClosed(v int32)`

SetClosed sets Closed field to given value.


### GetCostPerMergedCycleMicros

`func (o *ClusterInsightsReportDeliveryBefore) GetCostPerMergedCycleMicros() int64`

GetCostPerMergedCycleMicros returns the CostPerMergedCycleMicros field if non-nil, zero value otherwise.

### GetCostPerMergedCycleMicrosOk

`func (o *ClusterInsightsReportDeliveryBefore) GetCostPerMergedCycleMicrosOk() (*int64, bool)`

GetCostPerMergedCycleMicrosOk returns a tuple with the CostPerMergedCycleMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostPerMergedCycleMicros

`func (o *ClusterInsightsReportDeliveryBefore) SetCostPerMergedCycleMicros(v int64)`

SetCostPerMergedCycleMicros sets CostPerMergedCycleMicros field to given value.


### SetCostPerMergedCycleMicrosNil

`func (o *ClusterInsightsReportDeliveryBefore) SetCostPerMergedCycleMicrosNil(b bool)`

 SetCostPerMergedCycleMicrosNil sets the value for CostPerMergedCycleMicros to be an explicit nil

### UnsetCostPerMergedCycleMicros
`func (o *ClusterInsightsReportDeliveryBefore) UnsetCostPerMergedCycleMicros()`

UnsetCostPerMergedCycleMicros ensures that no value is present for CostPerMergedCycleMicros, not even an explicit nil
### GetMedianTimeToMergeMs

`func (o *ClusterInsightsReportDeliveryBefore) GetMedianTimeToMergeMs() int32`

GetMedianTimeToMergeMs returns the MedianTimeToMergeMs field if non-nil, zero value otherwise.

### GetMedianTimeToMergeMsOk

`func (o *ClusterInsightsReportDeliveryBefore) GetMedianTimeToMergeMsOk() (*int32, bool)`

GetMedianTimeToMergeMsOk returns a tuple with the MedianTimeToMergeMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedianTimeToMergeMs

`func (o *ClusterInsightsReportDeliveryBefore) SetMedianTimeToMergeMs(v int32)`

SetMedianTimeToMergeMs sets MedianTimeToMergeMs field to given value.


### SetMedianTimeToMergeMsNil

`func (o *ClusterInsightsReportDeliveryBefore) SetMedianTimeToMergeMsNil(b bool)`

 SetMedianTimeToMergeMsNil sets the value for MedianTimeToMergeMs to be an explicit nil

### UnsetMedianTimeToMergeMs
`func (o *ClusterInsightsReportDeliveryBefore) UnsetMedianTimeToMergeMs()`

UnsetMedianTimeToMergeMs ensures that no value is present for MedianTimeToMergeMs, not even an explicit nil
### GetMerged

`func (o *ClusterInsightsReportDeliveryBefore) GetMerged() int32`

GetMerged returns the Merged field if non-nil, zero value otherwise.

### GetMergedOk

`func (o *ClusterInsightsReportDeliveryBefore) GetMergedOk() (*int32, bool)`

GetMergedOk returns a tuple with the Merged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMerged

`func (o *ClusterInsightsReportDeliveryBefore) SetMerged(v int32)`

SetMerged sets Merged field to given value.


### GetReviewedCycles

`func (o *ClusterInsightsReportDeliveryBefore) GetReviewedCycles() int32`

GetReviewedCycles returns the ReviewedCycles field if non-nil, zero value otherwise.

### GetReviewedCyclesOk

`func (o *ClusterInsightsReportDeliveryBefore) GetReviewedCyclesOk() (*int32, bool)`

GetReviewedCyclesOk returns a tuple with the ReviewedCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewedCycles

`func (o *ClusterInsightsReportDeliveryBefore) SetReviewedCycles(v int32)`

SetReviewedCycles sets ReviewedCycles field to given value.


### GetReworkCycles

`func (o *ClusterInsightsReportDeliveryBefore) GetReworkCycles() int32`

GetReworkCycles returns the ReworkCycles field if non-nil, zero value otherwise.

### GetReworkCyclesOk

`func (o *ClusterInsightsReportDeliveryBefore) GetReworkCyclesOk() (*int32, bool)`

GetReworkCyclesOk returns a tuple with the ReworkCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReworkCycles

`func (o *ClusterInsightsReportDeliveryBefore) SetReworkCycles(v int32)`

SetReworkCycles sets ReworkCycles field to given value.


### GetReworkRate

`func (o *ClusterInsightsReportDeliveryBefore) GetReworkRate() float32`

GetReworkRate returns the ReworkRate field if non-nil, zero value otherwise.

### GetReworkRateOk

`func (o *ClusterInsightsReportDeliveryBefore) GetReworkRateOk() (*float32, bool)`

GetReworkRateOk returns a tuple with the ReworkRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReworkRate

`func (o *ClusterInsightsReportDeliveryBefore) SetReworkRate(v float32)`

SetReworkRate sets ReworkRate field to given value.


### SetReworkRateNil

`func (o *ClusterInsightsReportDeliveryBefore) SetReworkRateNil(b bool)`

 SetReworkRateNil sets the value for ReworkRate to be an explicit nil

### UnsetReworkRate
`func (o *ClusterInsightsReportDeliveryBefore) UnsetReworkRate()`

UnsetReworkRate ensures that no value is present for ReworkRate, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


