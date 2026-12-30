# StopTimerResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Dropped** | **bool** |  |
**DroppedEntryId** | Pointer to **string** |  | [optional]
**DroppedReason** | Pointer to **string** |  | [optional]
**Entry** | [**NullableStartTimerResponseStoppedPrevious**](StartTimerResponseStoppedPrevious.md) |  |

## Methods

### NewStopTimerResponse

`func NewStopTimerResponse(dropped bool, entry NullableStartTimerResponseStoppedPrevious, ) *StopTimerResponse`

NewStopTimerResponse instantiates a new StopTimerResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewStopTimerResponseWithDefaults

`func NewStopTimerResponseWithDefaults() *StopTimerResponse`

NewStopTimerResponseWithDefaults instantiates a new StopTimerResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDropped

`func (o *StopTimerResponse) GetDropped() bool`

GetDropped returns the Dropped field if non-nil, zero value otherwise.

### GetDroppedOk

`func (o *StopTimerResponse) GetDroppedOk() (*bool, bool)`

GetDroppedOk returns a tuple with the Dropped field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDropped

`func (o *StopTimerResponse) SetDropped(v bool)`

SetDropped sets Dropped field to given value.


### GetDroppedEntryId

`func (o *StopTimerResponse) GetDroppedEntryId() string`

GetDroppedEntryId returns the DroppedEntryId field if non-nil, zero value otherwise.

### GetDroppedEntryIdOk

`func (o *StopTimerResponse) GetDroppedEntryIdOk() (*string, bool)`

GetDroppedEntryIdOk returns a tuple with the DroppedEntryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDroppedEntryId

`func (o *StopTimerResponse) SetDroppedEntryId(v string)`

SetDroppedEntryId sets DroppedEntryId field to given value.

### HasDroppedEntryId

`func (o *StopTimerResponse) HasDroppedEntryId() bool`

HasDroppedEntryId returns a boolean if a field has been set.

### GetDroppedReason

`func (o *StopTimerResponse) GetDroppedReason() string`

GetDroppedReason returns the DroppedReason field if non-nil, zero value otherwise.

### GetDroppedReasonOk

`func (o *StopTimerResponse) GetDroppedReasonOk() (*string, bool)`

GetDroppedReasonOk returns a tuple with the DroppedReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDroppedReason

`func (o *StopTimerResponse) SetDroppedReason(v string)`

SetDroppedReason sets DroppedReason field to given value.

### HasDroppedReason

`func (o *StopTimerResponse) HasDroppedReason() bool`

HasDroppedReason returns a boolean if a field has been set.

### GetEntry

`func (o *StopTimerResponse) GetEntry() StartTimerResponseStoppedPrevious`

GetEntry returns the Entry field if non-nil, zero value otherwise.

### GetEntryOk

`func (o *StopTimerResponse) GetEntryOk() (*StartTimerResponseStoppedPrevious, bool)`

GetEntryOk returns a tuple with the Entry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntry

`func (o *StopTimerResponse) SetEntry(v StartTimerResponseStoppedPrevious)`

SetEntry sets Entry field to given value.


### SetEntryNil

`func (o *StopTimerResponse) SetEntryNil(b bool)`

 SetEntryNil sets the value for Entry to be an explicit nil

### UnsetEntry
`func (o *StopTimerResponse) UnsetEntry()`

UnsetEntry ensures that no value is present for Entry, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


