# ClusterInsightsReportProjectsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutonomousCycles** | **int32** |  |
**AutonomyRate** | **NullableFloat32** |  |
**CampaignsOnly** | **bool** |  |
**Closed** | **int32** |  |
**CostMicros** | **int64** |  |
**CostPerMergedCycleMicros** | **NullableInt64** |  |
**MedianTimeToMergeMs** | **NullableInt32** |  |
**Merged** | **int32** |  |
**MergedPerWeek** | **NullableFloat32** |  |
**Name** | **string** |  |
**ProjectId** | **string** |  |
**ReviewedCycles** | **int32** |  |
**ReworkCycles** | **int32** |  |
**ReworkRate** | **NullableFloat32** |  |

## Methods

### NewClusterInsightsReportProjectsInner

`func NewClusterInsightsReportProjectsInner(autonomousCycles int32, autonomyRate NullableFloat32, campaignsOnly bool, closed int32, costMicros int64, costPerMergedCycleMicros NullableInt64, medianTimeToMergeMs NullableInt32, merged int32, mergedPerWeek NullableFloat32, name string, projectId string, reviewedCycles int32, reworkCycles int32, reworkRate NullableFloat32, ) *ClusterInsightsReportProjectsInner`

NewClusterInsightsReportProjectsInner instantiates a new ClusterInsightsReportProjectsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterInsightsReportProjectsInnerWithDefaults

`func NewClusterInsightsReportProjectsInnerWithDefaults() *ClusterInsightsReportProjectsInner`

NewClusterInsightsReportProjectsInnerWithDefaults instantiates a new ClusterInsightsReportProjectsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutonomousCycles

`func (o *ClusterInsightsReportProjectsInner) GetAutonomousCycles() int32`

GetAutonomousCycles returns the AutonomousCycles field if non-nil, zero value otherwise.

### GetAutonomousCyclesOk

`func (o *ClusterInsightsReportProjectsInner) GetAutonomousCyclesOk() (*int32, bool)`

GetAutonomousCyclesOk returns a tuple with the AutonomousCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomousCycles

`func (o *ClusterInsightsReportProjectsInner) SetAutonomousCycles(v int32)`

SetAutonomousCycles sets AutonomousCycles field to given value.


### GetAutonomyRate

`func (o *ClusterInsightsReportProjectsInner) GetAutonomyRate() float32`

GetAutonomyRate returns the AutonomyRate field if non-nil, zero value otherwise.

### GetAutonomyRateOk

`func (o *ClusterInsightsReportProjectsInner) GetAutonomyRateOk() (*float32, bool)`

GetAutonomyRateOk returns a tuple with the AutonomyRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomyRate

`func (o *ClusterInsightsReportProjectsInner) SetAutonomyRate(v float32)`

SetAutonomyRate sets AutonomyRate field to given value.


### SetAutonomyRateNil

`func (o *ClusterInsightsReportProjectsInner) SetAutonomyRateNil(b bool)`

 SetAutonomyRateNil sets the value for AutonomyRate to be an explicit nil

### UnsetAutonomyRate
`func (o *ClusterInsightsReportProjectsInner) UnsetAutonomyRate()`

UnsetAutonomyRate ensures that no value is present for AutonomyRate, not even an explicit nil
### GetCampaignsOnly

`func (o *ClusterInsightsReportProjectsInner) GetCampaignsOnly() bool`

GetCampaignsOnly returns the CampaignsOnly field if non-nil, zero value otherwise.

### GetCampaignsOnlyOk

`func (o *ClusterInsightsReportProjectsInner) GetCampaignsOnlyOk() (*bool, bool)`

GetCampaignsOnlyOk returns a tuple with the CampaignsOnly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaignsOnly

`func (o *ClusterInsightsReportProjectsInner) SetCampaignsOnly(v bool)`

SetCampaignsOnly sets CampaignsOnly field to given value.


### GetClosed

`func (o *ClusterInsightsReportProjectsInner) GetClosed() int32`

GetClosed returns the Closed field if non-nil, zero value otherwise.

### GetClosedOk

`func (o *ClusterInsightsReportProjectsInner) GetClosedOk() (*int32, bool)`

GetClosedOk returns a tuple with the Closed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosed

`func (o *ClusterInsightsReportProjectsInner) SetClosed(v int32)`

SetClosed sets Closed field to given value.


### GetCostMicros

`func (o *ClusterInsightsReportProjectsInner) GetCostMicros() int64`

GetCostMicros returns the CostMicros field if non-nil, zero value otherwise.

### GetCostMicrosOk

`func (o *ClusterInsightsReportProjectsInner) GetCostMicrosOk() (*int64, bool)`

GetCostMicrosOk returns a tuple with the CostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostMicros

`func (o *ClusterInsightsReportProjectsInner) SetCostMicros(v int64)`

SetCostMicros sets CostMicros field to given value.


### GetCostPerMergedCycleMicros

`func (o *ClusterInsightsReportProjectsInner) GetCostPerMergedCycleMicros() int64`

GetCostPerMergedCycleMicros returns the CostPerMergedCycleMicros field if non-nil, zero value otherwise.

### GetCostPerMergedCycleMicrosOk

`func (o *ClusterInsightsReportProjectsInner) GetCostPerMergedCycleMicrosOk() (*int64, bool)`

GetCostPerMergedCycleMicrosOk returns a tuple with the CostPerMergedCycleMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostPerMergedCycleMicros

`func (o *ClusterInsightsReportProjectsInner) SetCostPerMergedCycleMicros(v int64)`

SetCostPerMergedCycleMicros sets CostPerMergedCycleMicros field to given value.


### SetCostPerMergedCycleMicrosNil

`func (o *ClusterInsightsReportProjectsInner) SetCostPerMergedCycleMicrosNil(b bool)`

 SetCostPerMergedCycleMicrosNil sets the value for CostPerMergedCycleMicros to be an explicit nil

### UnsetCostPerMergedCycleMicros
`func (o *ClusterInsightsReportProjectsInner) UnsetCostPerMergedCycleMicros()`

UnsetCostPerMergedCycleMicros ensures that no value is present for CostPerMergedCycleMicros, not even an explicit nil
### GetMedianTimeToMergeMs

`func (o *ClusterInsightsReportProjectsInner) GetMedianTimeToMergeMs() int32`

GetMedianTimeToMergeMs returns the MedianTimeToMergeMs field if non-nil, zero value otherwise.

### GetMedianTimeToMergeMsOk

`func (o *ClusterInsightsReportProjectsInner) GetMedianTimeToMergeMsOk() (*int32, bool)`

GetMedianTimeToMergeMsOk returns a tuple with the MedianTimeToMergeMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedianTimeToMergeMs

`func (o *ClusterInsightsReportProjectsInner) SetMedianTimeToMergeMs(v int32)`

SetMedianTimeToMergeMs sets MedianTimeToMergeMs field to given value.


### SetMedianTimeToMergeMsNil

`func (o *ClusterInsightsReportProjectsInner) SetMedianTimeToMergeMsNil(b bool)`

 SetMedianTimeToMergeMsNil sets the value for MedianTimeToMergeMs to be an explicit nil

### UnsetMedianTimeToMergeMs
`func (o *ClusterInsightsReportProjectsInner) UnsetMedianTimeToMergeMs()`

UnsetMedianTimeToMergeMs ensures that no value is present for MedianTimeToMergeMs, not even an explicit nil
### GetMerged

`func (o *ClusterInsightsReportProjectsInner) GetMerged() int32`

GetMerged returns the Merged field if non-nil, zero value otherwise.

### GetMergedOk

`func (o *ClusterInsightsReportProjectsInner) GetMergedOk() (*int32, bool)`

GetMergedOk returns a tuple with the Merged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMerged

`func (o *ClusterInsightsReportProjectsInner) SetMerged(v int32)`

SetMerged sets Merged field to given value.


### GetMergedPerWeek

`func (o *ClusterInsightsReportProjectsInner) GetMergedPerWeek() float32`

GetMergedPerWeek returns the MergedPerWeek field if non-nil, zero value otherwise.

### GetMergedPerWeekOk

`func (o *ClusterInsightsReportProjectsInner) GetMergedPerWeekOk() (*float32, bool)`

GetMergedPerWeekOk returns a tuple with the MergedPerWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMergedPerWeek

`func (o *ClusterInsightsReportProjectsInner) SetMergedPerWeek(v float32)`

SetMergedPerWeek sets MergedPerWeek field to given value.


### SetMergedPerWeekNil

`func (o *ClusterInsightsReportProjectsInner) SetMergedPerWeekNil(b bool)`

 SetMergedPerWeekNil sets the value for MergedPerWeek to be an explicit nil

### UnsetMergedPerWeek
`func (o *ClusterInsightsReportProjectsInner) UnsetMergedPerWeek()`

UnsetMergedPerWeek ensures that no value is present for MergedPerWeek, not even an explicit nil
### GetName

`func (o *ClusterInsightsReportProjectsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterInsightsReportProjectsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterInsightsReportProjectsInner) SetName(v string)`

SetName sets Name field to given value.


### GetProjectId

`func (o *ClusterInsightsReportProjectsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterInsightsReportProjectsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterInsightsReportProjectsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetReviewedCycles

`func (o *ClusterInsightsReportProjectsInner) GetReviewedCycles() int32`

GetReviewedCycles returns the ReviewedCycles field if non-nil, zero value otherwise.

### GetReviewedCyclesOk

`func (o *ClusterInsightsReportProjectsInner) GetReviewedCyclesOk() (*int32, bool)`

GetReviewedCyclesOk returns a tuple with the ReviewedCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewedCycles

`func (o *ClusterInsightsReportProjectsInner) SetReviewedCycles(v int32)`

SetReviewedCycles sets ReviewedCycles field to given value.


### GetReworkCycles

`func (o *ClusterInsightsReportProjectsInner) GetReworkCycles() int32`

GetReworkCycles returns the ReworkCycles field if non-nil, zero value otherwise.

### GetReworkCyclesOk

`func (o *ClusterInsightsReportProjectsInner) GetReworkCyclesOk() (*int32, bool)`

GetReworkCyclesOk returns a tuple with the ReworkCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReworkCycles

`func (o *ClusterInsightsReportProjectsInner) SetReworkCycles(v int32)`

SetReworkCycles sets ReworkCycles field to given value.


### GetReworkRate

`func (o *ClusterInsightsReportProjectsInner) GetReworkRate() float32`

GetReworkRate returns the ReworkRate field if non-nil, zero value otherwise.

### GetReworkRateOk

`func (o *ClusterInsightsReportProjectsInner) GetReworkRateOk() (*float32, bool)`

GetReworkRateOk returns a tuple with the ReworkRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReworkRate

`func (o *ClusterInsightsReportProjectsInner) SetReworkRate(v float32)`

SetReworkRate sets ReworkRate field to given value.


### SetReworkRateNil

`func (o *ClusterInsightsReportProjectsInner) SetReworkRateNil(b bool)`

 SetReworkRateNil sets the value for ReworkRate to be an explicit nil

### UnsetReworkRate
`func (o *ClusterInsightsReportProjectsInner) UnsetReworkRate()`

UnsetReworkRate ensures that no value is present for ReworkRate, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


