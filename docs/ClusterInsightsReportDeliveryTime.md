# ClusterInsightsReportDeliveryTime

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentMs** | **int32** |  |
**Cycles** | **int32** |  |
**MedianTotalMs** | **NullableInt32** |  |
**PersonMs** | **int32** |  |
**Stages** | [**[]ClusterInsightsReportDeliveryTimeStagesInner**](ClusterInsightsReportDeliveryTimeStagesInner.md) |  |
**WaitingMs** | **int32** |  |

## Methods

### NewClusterInsightsReportDeliveryTime

`func NewClusterInsightsReportDeliveryTime(agentMs int32, cycles int32, medianTotalMs NullableInt32, personMs int32, stages []ClusterInsightsReportDeliveryTimeStagesInner, waitingMs int32, ) *ClusterInsightsReportDeliveryTime`

NewClusterInsightsReportDeliveryTime instantiates a new ClusterInsightsReportDeliveryTime object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterInsightsReportDeliveryTimeWithDefaults

`func NewClusterInsightsReportDeliveryTimeWithDefaults() *ClusterInsightsReportDeliveryTime`

NewClusterInsightsReportDeliveryTimeWithDefaults instantiates a new ClusterInsightsReportDeliveryTime object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentMs

`func (o *ClusterInsightsReportDeliveryTime) GetAgentMs() int32`

GetAgentMs returns the AgentMs field if non-nil, zero value otherwise.

### GetAgentMsOk

`func (o *ClusterInsightsReportDeliveryTime) GetAgentMsOk() (*int32, bool)`

GetAgentMsOk returns a tuple with the AgentMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentMs

`func (o *ClusterInsightsReportDeliveryTime) SetAgentMs(v int32)`

SetAgentMs sets AgentMs field to given value.


### GetCycles

`func (o *ClusterInsightsReportDeliveryTime) GetCycles() int32`

GetCycles returns the Cycles field if non-nil, zero value otherwise.

### GetCyclesOk

`func (o *ClusterInsightsReportDeliveryTime) GetCyclesOk() (*int32, bool)`

GetCyclesOk returns a tuple with the Cycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycles

`func (o *ClusterInsightsReportDeliveryTime) SetCycles(v int32)`

SetCycles sets Cycles field to given value.


### GetMedianTotalMs

`func (o *ClusterInsightsReportDeliveryTime) GetMedianTotalMs() int32`

GetMedianTotalMs returns the MedianTotalMs field if non-nil, zero value otherwise.

### GetMedianTotalMsOk

`func (o *ClusterInsightsReportDeliveryTime) GetMedianTotalMsOk() (*int32, bool)`

GetMedianTotalMsOk returns a tuple with the MedianTotalMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedianTotalMs

`func (o *ClusterInsightsReportDeliveryTime) SetMedianTotalMs(v int32)`

SetMedianTotalMs sets MedianTotalMs field to given value.


### SetMedianTotalMsNil

`func (o *ClusterInsightsReportDeliveryTime) SetMedianTotalMsNil(b bool)`

 SetMedianTotalMsNil sets the value for MedianTotalMs to be an explicit nil

### UnsetMedianTotalMs
`func (o *ClusterInsightsReportDeliveryTime) UnsetMedianTotalMs()`

UnsetMedianTotalMs ensures that no value is present for MedianTotalMs, not even an explicit nil
### GetPersonMs

`func (o *ClusterInsightsReportDeliveryTime) GetPersonMs() int32`

GetPersonMs returns the PersonMs field if non-nil, zero value otherwise.

### GetPersonMsOk

`func (o *ClusterInsightsReportDeliveryTime) GetPersonMsOk() (*int32, bool)`

GetPersonMsOk returns a tuple with the PersonMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonMs

`func (o *ClusterInsightsReportDeliveryTime) SetPersonMs(v int32)`

SetPersonMs sets PersonMs field to given value.


### GetStages

`func (o *ClusterInsightsReportDeliveryTime) GetStages() []ClusterInsightsReportDeliveryTimeStagesInner`

GetStages returns the Stages field if non-nil, zero value otherwise.

### GetStagesOk

`func (o *ClusterInsightsReportDeliveryTime) GetStagesOk() (*[]ClusterInsightsReportDeliveryTimeStagesInner, bool)`

GetStagesOk returns a tuple with the Stages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStages

`func (o *ClusterInsightsReportDeliveryTime) SetStages(v []ClusterInsightsReportDeliveryTimeStagesInner)`

SetStages sets Stages field to given value.


### GetWaitingMs

`func (o *ClusterInsightsReportDeliveryTime) GetWaitingMs() int32`

GetWaitingMs returns the WaitingMs field if non-nil, zero value otherwise.

### GetWaitingMsOk

`func (o *ClusterInsightsReportDeliveryTime) GetWaitingMsOk() (*int32, bool)`

GetWaitingMsOk returns a tuple with the WaitingMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaitingMs

`func (o *ClusterInsightsReportDeliveryTime) SetWaitingMs(v int32)`

SetWaitingMs sets WaitingMs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


