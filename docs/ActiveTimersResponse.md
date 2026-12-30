# ActiveTimersResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Timers** | [**[]ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |

## Methods

### NewActiveTimersResponse

`func NewActiveTimersResponse(timers []ActiveTimersResponseTimersInner, ) *ActiveTimersResponse`

NewActiveTimersResponse instantiates a new ActiveTimersResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewActiveTimersResponseWithDefaults

`func NewActiveTimersResponseWithDefaults() *ActiveTimersResponse`

NewActiveTimersResponseWithDefaults instantiates a new ActiveTimersResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetTimers

`func (o *ActiveTimersResponse) GetTimers() []ActiveTimersResponseTimersInner`

GetTimers returns the Timers field if non-nil, zero value otherwise.

### GetTimersOk

`func (o *ActiveTimersResponse) GetTimersOk() (*[]ActiveTimersResponseTimersInner, bool)`

GetTimersOk returns a tuple with the Timers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimers

`func (o *ActiveTimersResponse) SetTimers(v []ActiveTimersResponseTimersInner)`

SetTimers sets Timers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


