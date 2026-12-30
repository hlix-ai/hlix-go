# ClusterInsightsReportDeliveryNow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutonomousCycles** | **int32** |  |
**AutonomyRate** | **NullableFloat32** |  |
**Closed** | **int32** |  |
**CostPerMergedCycleMicros** | **NullableInt64** |  |
**MedianTimeToMergeMs** | **NullableInt32** |  |
**Merged** | **int32** |  |
**MergedPerWeek** | **NullableFloat32** |  |
**ReviewedCycles** | **int32** |  |
**ReworkCycles** | **int32** |  |
**ReworkRate** | **NullableFloat32** |  |

## Methods

### NewClusterInsightsReportDeliveryNow

`func NewClusterInsightsReportDeliveryNow(autonomousCycles int32, autonomyRate NullableFloat32, closed int32, costPerMergedCycleMicros NullableInt64, medianTimeToMergeMs NullableInt32, merged int32, mergedPerWeek NullableFloat32, reviewedCycles int32, reworkCycles int32, reworkRate NullableFloat32, ) *ClusterInsightsReportDeliveryNow`

NewClusterInsightsReportDeliveryNow instantiates a new ClusterInsightsReportDeliveryNow object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterInsightsReportDeliveryNowWithDefaults

`func NewClusterInsightsReportDeliveryNowWithDefaults() *ClusterInsightsReportDeliveryNow`

NewClusterInsightsReportDeliveryNowWithDefaults instantiates a new ClusterInsightsReportDeliveryNow object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutonomousCycles

`func (o *ClusterInsightsReportDeliveryNow) GetAutonomousCycles() int32`

GetAutonomousCycles returns the AutonomousCycles field if non-nil, zero value otherwise.

### GetAutonomousCyclesOk

`func (o *ClusterInsightsReportDeliveryNow) GetAutonomousCyclesOk() (*int32, bool)`

GetAutonomousCyclesOk returns a tuple with the AutonomousCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomousCycles

`func (o *ClusterInsightsReportDeliveryNow) SetAutonomousCycles(v int32)`

SetAutonomousCycles sets AutonomousCycles field to given value.


### GetAutonomyRate

`func (o *ClusterInsightsReportDeliveryNow) GetAutonomyRate() float32`

GetAutonomyRate returns the AutonomyRate field if non-nil, zero value otherwise.

### GetAutonomyRateOk

`func (o *ClusterInsightsReportDeliveryNow) GetAutonomyRateOk() (*float32, bool)`

GetAutonomyRateOk returns a tuple with the AutonomyRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomyRate

`func (o *ClusterInsightsReportDeliveryNow) SetAutonomyRate(v float32)`

SetAutonomyRate sets AutonomyRate field to given value.


### SetAutonomyRateNil

`func (o *ClusterInsightsReportDeliveryNow) SetAutonomyRateNil(b bool)`

 SetAutonomyRateNil sets the value for AutonomyRate to be an explicit nil

### UnsetAutonomyRate
`func (o *ClusterInsightsReportDeliveryNow) UnsetAutonomyRate()`

UnsetAutonomyRate ensures that no value is present for AutonomyRate, not even an explicit nil
### GetClosed

`func (o *ClusterInsightsReportDeliveryNow) GetClosed() int32`

GetClosed returns the Closed field if non-nil, zero value otherwise.

### GetClosedOk

`func (o *ClusterInsightsReportDeliveryNow) GetClosedOk() (*int32, bool)`

GetClosedOk returns a tuple with the Closed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosed

`func (o *ClusterInsightsReportDeliveryNow) SetClosed(v int32)`

SetClosed sets Closed field to given value.


### GetCostPerMergedCycleMicros

`func (o *ClusterInsightsReportDeliveryNow) GetCostPerMergedCycleMicros() int64`

GetCostPerMergedCycleMicros returns the CostPerMergedCycleMicros field if non-nil, zero value otherwise.

### GetCostPerMergedCycleMicrosOk

`func (o *ClusterInsightsReportDeliveryNow) GetCostPerMergedCycleMicrosOk() (*int64, bool)`

GetCostPerMergedCycleMicrosOk returns a tuple with the CostPerMergedCycleMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostPerMergedCycleMicros

`func (o *ClusterInsightsReportDeliveryNow) SetCostPerMergedCycleMicros(v int64)`

SetCostPerMergedCycleMicros sets CostPerMergedCycleMicros field to given value.


### SetCostPerMergedCycleMicrosNil

`func (o *ClusterInsightsReportDeliveryNow) SetCostPerMergedCycleMicrosNil(b bool)`

 SetCostPerMergedCycleMicrosNil sets the value for CostPerMergedCycleMicros to be an explicit nil

### UnsetCostPerMergedCycleMicros
`func (o *ClusterInsightsReportDeliveryNow) UnsetCostPerMergedCycleMicros()`

UnsetCostPerMergedCycleMicros ensures that no value is present for CostPerMergedCycleMicros, not even an explicit nil
### GetMedianTimeToMergeMs

`func (o *ClusterInsightsReportDeliveryNow) GetMedianTimeToMergeMs() int32`

GetMedianTimeToMergeMs returns the MedianTimeToMergeMs field if non-nil, zero value otherwise.

### GetMedianTimeToMergeMsOk

`func (o *ClusterInsightsReportDeliveryNow) GetMedianTimeToMergeMsOk() (*int32, bool)`

GetMedianTimeToMergeMsOk returns a tuple with the MedianTimeToMergeMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedianTimeToMergeMs

`func (o *ClusterInsightsReportDeliveryNow) SetMedianTimeToMergeMs(v int32)`

SetMedianTimeToMergeMs sets MedianTimeToMergeMs field to given value.


### SetMedianTimeToMergeMsNil

`func (o *ClusterInsightsReportDeliveryNow) SetMedianTimeToMergeMsNil(b bool)`

 SetMedianTimeToMergeMsNil sets the value for MedianTimeToMergeMs to be an explicit nil

### UnsetMedianTimeToMergeMs
`func (o *ClusterInsightsReportDeliveryNow) UnsetMedianTimeToMergeMs()`

UnsetMedianTimeToMergeMs ensures that no value is present for MedianTimeToMergeMs, not even an explicit nil
### GetMerged

`func (o *ClusterInsightsReportDeliveryNow) GetMerged() int32`

GetMerged returns the Merged field if non-nil, zero value otherwise.

### GetMergedOk

`func (o *ClusterInsightsReportDeliveryNow) GetMergedOk() (*int32, bool)`

GetMergedOk returns a tuple with the Merged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMerged

`func (o *ClusterInsightsReportDeliveryNow) SetMerged(v int32)`

SetMerged sets Merged field to given value.


### GetMergedPerWeek

`func (o *ClusterInsightsReportDeliveryNow) GetMergedPerWeek() float32`

GetMergedPerWeek returns the MergedPerWeek field if non-nil, zero value otherwise.

### GetMergedPerWeekOk

`func (o *ClusterInsightsReportDeliveryNow) GetMergedPerWeekOk() (*float32, bool)`

GetMergedPerWeekOk returns a tuple with the MergedPerWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMergedPerWeek

`func (o *ClusterInsightsReportDeliveryNow) SetMergedPerWeek(v float32)`

SetMergedPerWeek sets MergedPerWeek field to given value.


### SetMergedPerWeekNil

`func (o *ClusterInsightsReportDeliveryNow) SetMergedPerWeekNil(b bool)`

 SetMergedPerWeekNil sets the value for MergedPerWeek to be an explicit nil

### UnsetMergedPerWeek
`func (o *ClusterInsightsReportDeliveryNow) UnsetMergedPerWeek()`

UnsetMergedPerWeek ensures that no value is present for MergedPerWeek, not even an explicit nil
### GetReviewedCycles

`func (o *ClusterInsightsReportDeliveryNow) GetReviewedCycles() int32`

GetReviewedCycles returns the ReviewedCycles field if non-nil, zero value otherwise.

### GetReviewedCyclesOk

`func (o *ClusterInsightsReportDeliveryNow) GetReviewedCyclesOk() (*int32, bool)`

GetReviewedCyclesOk returns a tuple with the ReviewedCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewedCycles

`func (o *ClusterInsightsReportDeliveryNow) SetReviewedCycles(v int32)`

SetReviewedCycles sets ReviewedCycles field to given value.


### GetReworkCycles

`func (o *ClusterInsightsReportDeliveryNow) GetReworkCycles() int32`

GetReworkCycles returns the ReworkCycles field if non-nil, zero value otherwise.

### GetReworkCyclesOk

`func (o *ClusterInsightsReportDeliveryNow) GetReworkCyclesOk() (*int32, bool)`

GetReworkCyclesOk returns a tuple with the ReworkCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReworkCycles

`func (o *ClusterInsightsReportDeliveryNow) SetReworkCycles(v int32)`

SetReworkCycles sets ReworkCycles field to given value.


### GetReworkRate

`func (o *ClusterInsightsReportDeliveryNow) GetReworkRate() float32`

GetReworkRate returns the ReworkRate field if non-nil, zero value otherwise.

### GetReworkRateOk

`func (o *ClusterInsightsReportDeliveryNow) GetReworkRateOk() (*float32, bool)`

GetReworkRateOk returns a tuple with the ReworkRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReworkRate

`func (o *ClusterInsightsReportDeliveryNow) SetReworkRate(v float32)`

SetReworkRate sets ReworkRate field to given value.


### SetReworkRateNil

`func (o *ClusterInsightsReportDeliveryNow) SetReworkRateNil(b bool)`

 SetReworkRateNil sets the value for ReworkRate to be an explicit nil

### UnsetReworkRate
`func (o *ClusterInsightsReportDeliveryNow) UnsetReworkRate()`

UnsetReworkRate ensures that no value is present for ReworkRate, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


