# ListIdlePeriodsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IdleAction** | **string** |  |
**IdleEnabled** | **bool** |  |
**IdlePeriods** | [**[]ListIdlePeriodsResponseIdlePeriodsInner**](ListIdlePeriodsResponseIdlePeriodsInner.md) |  |
**IdleThresholdSeconds** | **int32** |  |

## Methods

### NewListIdlePeriodsResponse

`func NewListIdlePeriodsResponse(idleAction string, idleEnabled bool, idlePeriods []ListIdlePeriodsResponseIdlePeriodsInner, idleThresholdSeconds int32, ) *ListIdlePeriodsResponse`

NewListIdlePeriodsResponse instantiates a new ListIdlePeriodsResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewListIdlePeriodsResponseWithDefaults

`func NewListIdlePeriodsResponseWithDefaults() *ListIdlePeriodsResponse`

NewListIdlePeriodsResponseWithDefaults instantiates a new ListIdlePeriodsResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetIdleAction

`func (o *ListIdlePeriodsResponse) GetIdleAction() string`

GetIdleAction returns the IdleAction field if non-nil, zero value otherwise.

### GetIdleActionOk

`func (o *ListIdlePeriodsResponse) GetIdleActionOk() (*string, bool)`

GetIdleActionOk returns a tuple with the IdleAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleAction

`func (o *ListIdlePeriodsResponse) SetIdleAction(v string)`

SetIdleAction sets IdleAction field to given value.


### GetIdleEnabled

`func (o *ListIdlePeriodsResponse) GetIdleEnabled() bool`

GetIdleEnabled returns the IdleEnabled field if non-nil, zero value otherwise.

### GetIdleEnabledOk

`func (o *ListIdlePeriodsResponse) GetIdleEnabledOk() (*bool, bool)`

GetIdleEnabledOk returns a tuple with the IdleEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleEnabled

`func (o *ListIdlePeriodsResponse) SetIdleEnabled(v bool)`

SetIdleEnabled sets IdleEnabled field to given value.


### GetIdlePeriods

`func (o *ListIdlePeriodsResponse) GetIdlePeriods() []ListIdlePeriodsResponseIdlePeriodsInner`

GetIdlePeriods returns the IdlePeriods field if non-nil, zero value otherwise.

### GetIdlePeriodsOk

`func (o *ListIdlePeriodsResponse) GetIdlePeriodsOk() (*[]ListIdlePeriodsResponseIdlePeriodsInner, bool)`

GetIdlePeriodsOk returns a tuple with the IdlePeriods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdlePeriods

`func (o *ListIdlePeriodsResponse) SetIdlePeriods(v []ListIdlePeriodsResponseIdlePeriodsInner)`

SetIdlePeriods sets IdlePeriods field to given value.


### GetIdleThresholdSeconds

`func (o *ListIdlePeriodsResponse) GetIdleThresholdSeconds() int32`

GetIdleThresholdSeconds returns the IdleThresholdSeconds field if non-nil, zero value otherwise.

### GetIdleThresholdSecondsOk

`func (o *ListIdlePeriodsResponse) GetIdleThresholdSecondsOk() (*int32, bool)`

GetIdleThresholdSecondsOk returns a tuple with the IdleThresholdSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleThresholdSeconds

`func (o *ListIdlePeriodsResponse) SetIdleThresholdSeconds(v int32)`

SetIdleThresholdSeconds sets IdleThresholdSeconds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


