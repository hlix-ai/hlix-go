# StopAllTimersResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DroppedEntryIds** | **[]string** |  |
**Entries** | [**[]ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |

## Methods

### NewStopAllTimersResponse

`func NewStopAllTimersResponse(droppedEntryIds []string, entries []ActiveTimersResponseTimersInner, ) *StopAllTimersResponse`

NewStopAllTimersResponse instantiates a new StopAllTimersResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewStopAllTimersResponseWithDefaults

`func NewStopAllTimersResponseWithDefaults() *StopAllTimersResponse`

NewStopAllTimersResponseWithDefaults instantiates a new StopAllTimersResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDroppedEntryIds

`func (o *StopAllTimersResponse) GetDroppedEntryIds() []string`

GetDroppedEntryIds returns the DroppedEntryIds field if non-nil, zero value otherwise.

### GetDroppedEntryIdsOk

`func (o *StopAllTimersResponse) GetDroppedEntryIdsOk() (*[]string, bool)`

GetDroppedEntryIdsOk returns a tuple with the DroppedEntryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDroppedEntryIds

`func (o *StopAllTimersResponse) SetDroppedEntryIds(v []string)`

SetDroppedEntryIds sets DroppedEntryIds field to given value.


### GetEntries

`func (o *StopAllTimersResponse) GetEntries() []ActiveTimersResponseTimersInner`

GetEntries returns the Entries field if non-nil, zero value otherwise.

### GetEntriesOk

`func (o *StopAllTimersResponse) GetEntriesOk() (*[]ActiveTimersResponseTimersInner, bool)`

GetEntriesOk returns a tuple with the Entries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntries

`func (o *StopAllTimersResponse) SetEntries(v []ActiveTimersResponseTimersInner)`

SetEntries sets Entries field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


