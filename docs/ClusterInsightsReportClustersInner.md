# ClusterInsightsReportClustersInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutonomousCycles** | **int32** |  |
**AutonomyRate** | **NullableFloat32** |  |
**BuiltIn** | **bool** |  |
**CampaignsOnly** | **bool** |  |
**Closed** | **int32** |  |
**ClusterId** | **string** |  |
**CostMicros** | **int64** |  |
**CostPerMergedCycleMicros** | **NullableInt64** |  |
**MachinesMicros** | **int64** |  |
**MedianTimeToMergeMs** | **NullableInt32** |  |
**Merged** | **int32** |  |
**MergedPerWeek** | **NullableFloat32** |  |
**ModelsMicros** | **int64** |  |
**Name** | **string** |  |
**ReviewedCycles** | **int32** |  |
**ReworkCycles** | **int32** |  |
**ReworkRate** | **NullableFloat32** |  |

## Methods

### NewClusterInsightsReportClustersInner

`func NewClusterInsightsReportClustersInner(autonomousCycles int32, autonomyRate NullableFloat32, builtIn bool, campaignsOnly bool, closed int32, clusterId string, costMicros int64, costPerMergedCycleMicros NullableInt64, machinesMicros int64, medianTimeToMergeMs NullableInt32, merged int32, mergedPerWeek NullableFloat32, modelsMicros int64, name string, reviewedCycles int32, reworkCycles int32, reworkRate NullableFloat32, ) *ClusterInsightsReportClustersInner`

NewClusterInsightsReportClustersInner instantiates a new ClusterInsightsReportClustersInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterInsightsReportClustersInnerWithDefaults

`func NewClusterInsightsReportClustersInnerWithDefaults() *ClusterInsightsReportClustersInner`

NewClusterInsightsReportClustersInnerWithDefaults instantiates a new ClusterInsightsReportClustersInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutonomousCycles

`func (o *ClusterInsightsReportClustersInner) GetAutonomousCycles() int32`

GetAutonomousCycles returns the AutonomousCycles field if non-nil, zero value otherwise.

### GetAutonomousCyclesOk

`func (o *ClusterInsightsReportClustersInner) GetAutonomousCyclesOk() (*int32, bool)`

GetAutonomousCyclesOk returns a tuple with the AutonomousCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomousCycles

`func (o *ClusterInsightsReportClustersInner) SetAutonomousCycles(v int32)`

SetAutonomousCycles sets AutonomousCycles field to given value.


### GetAutonomyRate

`func (o *ClusterInsightsReportClustersInner) GetAutonomyRate() float32`

GetAutonomyRate returns the AutonomyRate field if non-nil, zero value otherwise.

### GetAutonomyRateOk

`func (o *ClusterInsightsReportClustersInner) GetAutonomyRateOk() (*float32, bool)`

GetAutonomyRateOk returns a tuple with the AutonomyRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomyRate

`func (o *ClusterInsightsReportClustersInner) SetAutonomyRate(v float32)`

SetAutonomyRate sets AutonomyRate field to given value.


### SetAutonomyRateNil

`func (o *ClusterInsightsReportClustersInner) SetAutonomyRateNil(b bool)`

 SetAutonomyRateNil sets the value for AutonomyRate to be an explicit nil

### UnsetAutonomyRate
`func (o *ClusterInsightsReportClustersInner) UnsetAutonomyRate()`

UnsetAutonomyRate ensures that no value is present for AutonomyRate, not even an explicit nil
### GetBuiltIn

`func (o *ClusterInsightsReportClustersInner) GetBuiltIn() bool`

GetBuiltIn returns the BuiltIn field if non-nil, zero value otherwise.

### GetBuiltInOk

`func (o *ClusterInsightsReportClustersInner) GetBuiltInOk() (*bool, bool)`

GetBuiltInOk returns a tuple with the BuiltIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuiltIn

`func (o *ClusterInsightsReportClustersInner) SetBuiltIn(v bool)`

SetBuiltIn sets BuiltIn field to given value.


### GetCampaignsOnly

`func (o *ClusterInsightsReportClustersInner) GetCampaignsOnly() bool`

GetCampaignsOnly returns the CampaignsOnly field if non-nil, zero value otherwise.

### GetCampaignsOnlyOk

`func (o *ClusterInsightsReportClustersInner) GetCampaignsOnlyOk() (*bool, bool)`

GetCampaignsOnlyOk returns a tuple with the CampaignsOnly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaignsOnly

`func (o *ClusterInsightsReportClustersInner) SetCampaignsOnly(v bool)`

SetCampaignsOnly sets CampaignsOnly field to given value.


### GetClosed

`func (o *ClusterInsightsReportClustersInner) GetClosed() int32`

GetClosed returns the Closed field if non-nil, zero value otherwise.

### GetClosedOk

`func (o *ClusterInsightsReportClustersInner) GetClosedOk() (*int32, bool)`

GetClosedOk returns a tuple with the Closed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosed

`func (o *ClusterInsightsReportClustersInner) SetClosed(v int32)`

SetClosed sets Closed field to given value.


### GetClusterId

`func (o *ClusterInsightsReportClustersInner) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *ClusterInsightsReportClustersInner) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *ClusterInsightsReportClustersInner) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetCostMicros

`func (o *ClusterInsightsReportClustersInner) GetCostMicros() int64`

GetCostMicros returns the CostMicros field if non-nil, zero value otherwise.

### GetCostMicrosOk

`func (o *ClusterInsightsReportClustersInner) GetCostMicrosOk() (*int64, bool)`

GetCostMicrosOk returns a tuple with the CostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostMicros

`func (o *ClusterInsightsReportClustersInner) SetCostMicros(v int64)`

SetCostMicros sets CostMicros field to given value.


### GetCostPerMergedCycleMicros

`func (o *ClusterInsightsReportClustersInner) GetCostPerMergedCycleMicros() int64`

GetCostPerMergedCycleMicros returns the CostPerMergedCycleMicros field if non-nil, zero value otherwise.

### GetCostPerMergedCycleMicrosOk

`func (o *ClusterInsightsReportClustersInner) GetCostPerMergedCycleMicrosOk() (*int64, bool)`

GetCostPerMergedCycleMicrosOk returns a tuple with the CostPerMergedCycleMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostPerMergedCycleMicros

`func (o *ClusterInsightsReportClustersInner) SetCostPerMergedCycleMicros(v int64)`

SetCostPerMergedCycleMicros sets CostPerMergedCycleMicros field to given value.


### SetCostPerMergedCycleMicrosNil

`func (o *ClusterInsightsReportClustersInner) SetCostPerMergedCycleMicrosNil(b bool)`

 SetCostPerMergedCycleMicrosNil sets the value for CostPerMergedCycleMicros to be an explicit nil

### UnsetCostPerMergedCycleMicros
`func (o *ClusterInsightsReportClustersInner) UnsetCostPerMergedCycleMicros()`

UnsetCostPerMergedCycleMicros ensures that no value is present for CostPerMergedCycleMicros, not even an explicit nil
### GetMachinesMicros

`func (o *ClusterInsightsReportClustersInner) GetMachinesMicros() int64`

GetMachinesMicros returns the MachinesMicros field if non-nil, zero value otherwise.

### GetMachinesMicrosOk

`func (o *ClusterInsightsReportClustersInner) GetMachinesMicrosOk() (*int64, bool)`

GetMachinesMicrosOk returns a tuple with the MachinesMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachinesMicros

`func (o *ClusterInsightsReportClustersInner) SetMachinesMicros(v int64)`

SetMachinesMicros sets MachinesMicros field to given value.


### GetMedianTimeToMergeMs

`func (o *ClusterInsightsReportClustersInner) GetMedianTimeToMergeMs() int32`

GetMedianTimeToMergeMs returns the MedianTimeToMergeMs field if non-nil, zero value otherwise.

### GetMedianTimeToMergeMsOk

`func (o *ClusterInsightsReportClustersInner) GetMedianTimeToMergeMsOk() (*int32, bool)`

GetMedianTimeToMergeMsOk returns a tuple with the MedianTimeToMergeMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedianTimeToMergeMs

`func (o *ClusterInsightsReportClustersInner) SetMedianTimeToMergeMs(v int32)`

SetMedianTimeToMergeMs sets MedianTimeToMergeMs field to given value.


### SetMedianTimeToMergeMsNil

`func (o *ClusterInsightsReportClustersInner) SetMedianTimeToMergeMsNil(b bool)`

 SetMedianTimeToMergeMsNil sets the value for MedianTimeToMergeMs to be an explicit nil

### UnsetMedianTimeToMergeMs
`func (o *ClusterInsightsReportClustersInner) UnsetMedianTimeToMergeMs()`

UnsetMedianTimeToMergeMs ensures that no value is present for MedianTimeToMergeMs, not even an explicit nil
### GetMerged

`func (o *ClusterInsightsReportClustersInner) GetMerged() int32`

GetMerged returns the Merged field if non-nil, zero value otherwise.

### GetMergedOk

`func (o *ClusterInsightsReportClustersInner) GetMergedOk() (*int32, bool)`

GetMergedOk returns a tuple with the Merged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMerged

`func (o *ClusterInsightsReportClustersInner) SetMerged(v int32)`

SetMerged sets Merged field to given value.


### GetMergedPerWeek

`func (o *ClusterInsightsReportClustersInner) GetMergedPerWeek() float32`

GetMergedPerWeek returns the MergedPerWeek field if non-nil, zero value otherwise.

### GetMergedPerWeekOk

`func (o *ClusterInsightsReportClustersInner) GetMergedPerWeekOk() (*float32, bool)`

GetMergedPerWeekOk returns a tuple with the MergedPerWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMergedPerWeek

`func (o *ClusterInsightsReportClustersInner) SetMergedPerWeek(v float32)`

SetMergedPerWeek sets MergedPerWeek field to given value.


### SetMergedPerWeekNil

`func (o *ClusterInsightsReportClustersInner) SetMergedPerWeekNil(b bool)`

 SetMergedPerWeekNil sets the value for MergedPerWeek to be an explicit nil

### UnsetMergedPerWeek
`func (o *ClusterInsightsReportClustersInner) UnsetMergedPerWeek()`

UnsetMergedPerWeek ensures that no value is present for MergedPerWeek, not even an explicit nil
### GetModelsMicros

`func (o *ClusterInsightsReportClustersInner) GetModelsMicros() int64`

GetModelsMicros returns the ModelsMicros field if non-nil, zero value otherwise.

### GetModelsMicrosOk

`func (o *ClusterInsightsReportClustersInner) GetModelsMicrosOk() (*int64, bool)`

GetModelsMicrosOk returns a tuple with the ModelsMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelsMicros

`func (o *ClusterInsightsReportClustersInner) SetModelsMicros(v int64)`

SetModelsMicros sets ModelsMicros field to given value.


### GetName

`func (o *ClusterInsightsReportClustersInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterInsightsReportClustersInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterInsightsReportClustersInner) SetName(v string)`

SetName sets Name field to given value.


### GetReviewedCycles

`func (o *ClusterInsightsReportClustersInner) GetReviewedCycles() int32`

GetReviewedCycles returns the ReviewedCycles field if non-nil, zero value otherwise.

### GetReviewedCyclesOk

`func (o *ClusterInsightsReportClustersInner) GetReviewedCyclesOk() (*int32, bool)`

GetReviewedCyclesOk returns a tuple with the ReviewedCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewedCycles

`func (o *ClusterInsightsReportClustersInner) SetReviewedCycles(v int32)`

SetReviewedCycles sets ReviewedCycles field to given value.


### GetReworkCycles

`func (o *ClusterInsightsReportClustersInner) GetReworkCycles() int32`

GetReworkCycles returns the ReworkCycles field if non-nil, zero value otherwise.

### GetReworkCyclesOk

`func (o *ClusterInsightsReportClustersInner) GetReworkCyclesOk() (*int32, bool)`

GetReworkCyclesOk returns a tuple with the ReworkCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReworkCycles

`func (o *ClusterInsightsReportClustersInner) SetReworkCycles(v int32)`

SetReworkCycles sets ReworkCycles field to given value.


### GetReworkRate

`func (o *ClusterInsightsReportClustersInner) GetReworkRate() float32`

GetReworkRate returns the ReworkRate field if non-nil, zero value otherwise.

### GetReworkRateOk

`func (o *ClusterInsightsReportClustersInner) GetReworkRateOk() (*float32, bool)`

GetReworkRateOk returns a tuple with the ReworkRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReworkRate

`func (o *ClusterInsightsReportClustersInner) SetReworkRate(v float32)`

SetReworkRate sets ReworkRate field to given value.


### SetReworkRateNil

`func (o *ClusterInsightsReportClustersInner) SetReworkRateNil(b bool)`

 SetReworkRateNil sets the value for ReworkRate to be an explicit nil

### UnsetReworkRate
`func (o *ClusterInsightsReportClustersInner) UnsetReworkRate()`

UnsetReworkRate ensures that no value is present for ReworkRate, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


