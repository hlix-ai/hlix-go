# StartTimerResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DroppedEntryIds** | **[]string** |  |
**Entry** | [**ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |
**StoppedPrevious** | [**NullableStartTimerResponseStoppedPrevious**](StartTimerResponseStoppedPrevious.md) |  |
**StoppedTimers** | [**[]ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |

## Methods

### NewStartTimerResponse

`func NewStartTimerResponse(droppedEntryIds []string, entry ActiveTimersResponseTimersInner, stoppedPrevious NullableStartTimerResponseStoppedPrevious, stoppedTimers []ActiveTimersResponseTimersInner, ) *StartTimerResponse`

NewStartTimerResponse instantiates a new StartTimerResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewStartTimerResponseWithDefaults

`func NewStartTimerResponseWithDefaults() *StartTimerResponse`

NewStartTimerResponseWithDefaults instantiates a new StartTimerResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDroppedEntryIds

`func (o *StartTimerResponse) GetDroppedEntryIds() []string`

GetDroppedEntryIds returns the DroppedEntryIds field if non-nil, zero value otherwise.

### GetDroppedEntryIdsOk

`func (o *StartTimerResponse) GetDroppedEntryIdsOk() (*[]string, bool)`

GetDroppedEntryIdsOk returns a tuple with the DroppedEntryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDroppedEntryIds

`func (o *StartTimerResponse) SetDroppedEntryIds(v []string)`

SetDroppedEntryIds sets DroppedEntryIds field to given value.


### GetEntry

`func (o *StartTimerResponse) GetEntry() ActiveTimersResponseTimersInner`

GetEntry returns the Entry field if non-nil, zero value otherwise.

### GetEntryOk

`func (o *StartTimerResponse) GetEntryOk() (*ActiveTimersResponseTimersInner, bool)`

GetEntryOk returns a tuple with the Entry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntry

`func (o *StartTimerResponse) SetEntry(v ActiveTimersResponseTimersInner)`

SetEntry sets Entry field to given value.


### GetStoppedPrevious

`func (o *StartTimerResponse) GetStoppedPrevious() StartTimerResponseStoppedPrevious`

GetStoppedPrevious returns the StoppedPrevious field if non-nil, zero value otherwise.

### GetStoppedPreviousOk

`func (o *StartTimerResponse) GetStoppedPreviousOk() (*StartTimerResponseStoppedPrevious, bool)`

GetStoppedPreviousOk returns a tuple with the StoppedPrevious field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStoppedPrevious

`func (o *StartTimerResponse) SetStoppedPrevious(v StartTimerResponseStoppedPrevious)`

SetStoppedPrevious sets StoppedPrevious field to given value.


### SetStoppedPreviousNil

`func (o *StartTimerResponse) SetStoppedPreviousNil(b bool)`

 SetStoppedPreviousNil sets the value for StoppedPrevious to be an explicit nil

### UnsetStoppedPrevious
`func (o *StartTimerResponse) UnsetStoppedPrevious()`

UnsetStoppedPrevious ensures that no value is present for StoppedPrevious, not even an explicit nil
### GetStoppedTimers

`func (o *StartTimerResponse) GetStoppedTimers() []ActiveTimersResponseTimersInner`

GetStoppedTimers returns the StoppedTimers field if non-nil, zero value otherwise.

### GetStoppedTimersOk

`func (o *StartTimerResponse) GetStoppedTimersOk() (*[]ActiveTimersResponseTimersInner, bool)`

GetStoppedTimersOk returns a tuple with the StoppedTimers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStoppedTimers

`func (o *StartTimerResponse) SetStoppedTimers(v []ActiveTimersResponseTimersInner)`

SetStoppedTimers sets StoppedTimers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


