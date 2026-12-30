# PartnerStats

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConnectedAgents** | **int32** |  |
**EventsFailed** | **int32** |  |
**Limits** | [**PartnerStatsLimits**](PartnerStatsLimits.md) |  |
**Mode** | **string** |  |
**RequestsDelivered** | **int32** |  |
**RequestsSent** | **int32** |  |
**RequestsToday** | **int32** |  |

## Methods

### NewPartnerStats

`func NewPartnerStats(connectedAgents int32, eventsFailed int32, limits PartnerStatsLimits, mode string, requestsDelivered int32, requestsSent int32, requestsToday int32, ) *PartnerStats`

NewPartnerStats instantiates a new PartnerStats object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerStatsWithDefaults

`func NewPartnerStatsWithDefaults() *PartnerStats`

NewPartnerStatsWithDefaults instantiates a new PartnerStats object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetConnectedAgents

`func (o *PartnerStats) GetConnectedAgents() int32`

GetConnectedAgents returns the ConnectedAgents field if non-nil, zero value otherwise.

### GetConnectedAgentsOk

`func (o *PartnerStats) GetConnectedAgentsOk() (*int32, bool)`

GetConnectedAgentsOk returns a tuple with the ConnectedAgents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectedAgents

`func (o *PartnerStats) SetConnectedAgents(v int32)`

SetConnectedAgents sets ConnectedAgents field to given value.


### GetEventsFailed

`func (o *PartnerStats) GetEventsFailed() int32`

GetEventsFailed returns the EventsFailed field if non-nil, zero value otherwise.

### GetEventsFailedOk

`func (o *PartnerStats) GetEventsFailedOk() (*int32, bool)`

GetEventsFailedOk returns a tuple with the EventsFailed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventsFailed

`func (o *PartnerStats) SetEventsFailed(v int32)`

SetEventsFailed sets EventsFailed field to given value.


### GetLimits

`func (o *PartnerStats) GetLimits() PartnerStatsLimits`

GetLimits returns the Limits field if non-nil, zero value otherwise.

### GetLimitsOk

`func (o *PartnerStats) GetLimitsOk() (*PartnerStatsLimits, bool)`

GetLimitsOk returns a tuple with the Limits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimits

`func (o *PartnerStats) SetLimits(v PartnerStatsLimits)`

SetLimits sets Limits field to given value.


### GetMode

`func (o *PartnerStats) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *PartnerStats) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *PartnerStats) SetMode(v string)`

SetMode sets Mode field to given value.


### GetRequestsDelivered

`func (o *PartnerStats) GetRequestsDelivered() int32`

GetRequestsDelivered returns the RequestsDelivered field if non-nil, zero value otherwise.

### GetRequestsDeliveredOk

`func (o *PartnerStats) GetRequestsDeliveredOk() (*int32, bool)`

GetRequestsDeliveredOk returns a tuple with the RequestsDelivered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestsDelivered

`func (o *PartnerStats) SetRequestsDelivered(v int32)`

SetRequestsDelivered sets RequestsDelivered field to given value.


### GetRequestsSent

`func (o *PartnerStats) GetRequestsSent() int32`

GetRequestsSent returns the RequestsSent field if non-nil, zero value otherwise.

### GetRequestsSentOk

`func (o *PartnerStats) GetRequestsSentOk() (*int32, bool)`

GetRequestsSentOk returns a tuple with the RequestsSent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestsSent

`func (o *PartnerStats) SetRequestsSent(v int32)`

SetRequestsSent sets RequestsSent field to given value.


### GetRequestsToday

`func (o *PartnerStats) GetRequestsToday() int32`

GetRequestsToday returns the RequestsToday field if non-nil, zero value otherwise.

### GetRequestsTodayOk

`func (o *PartnerStats) GetRequestsTodayOk() (*int32, bool)`

GetRequestsTodayOk returns a tuple with the RequestsToday field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestsToday

`func (o *PartnerStats) SetRequestsToday(v int32)`

SetRequestsToday sets RequestsToday field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


