# RecordedTimeEntryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Entries** | [**[]ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |
**Entry** | [**ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |

## Methods

### NewRecordedTimeEntryResponse

`func NewRecordedTimeEntryResponse(entries []ActiveTimersResponseTimersInner, entry ActiveTimersResponseTimersInner, ) *RecordedTimeEntryResponse`

NewRecordedTimeEntryResponse instantiates a new RecordedTimeEntryResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewRecordedTimeEntryResponseWithDefaults

`func NewRecordedTimeEntryResponseWithDefaults() *RecordedTimeEntryResponse`

NewRecordedTimeEntryResponseWithDefaults instantiates a new RecordedTimeEntryResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEntries

`func (o *RecordedTimeEntryResponse) GetEntries() []ActiveTimersResponseTimersInner`

GetEntries returns the Entries field if non-nil, zero value otherwise.

### GetEntriesOk

`func (o *RecordedTimeEntryResponse) GetEntriesOk() (*[]ActiveTimersResponseTimersInner, bool)`

GetEntriesOk returns a tuple with the Entries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntries

`func (o *RecordedTimeEntryResponse) SetEntries(v []ActiveTimersResponseTimersInner)`

SetEntries sets Entries field to given value.


### GetEntry

`func (o *RecordedTimeEntryResponse) GetEntry() ActiveTimersResponseTimersInner`

GetEntry returns the Entry field if non-nil, zero value otherwise.

### GetEntryOk

`func (o *RecordedTimeEntryResponse) GetEntryOk() (*ActiveTimersResponseTimersInner, bool)`

GetEntryOk returns a tuple with the Entry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntry

`func (o *RecordedTimeEntryResponse) SetEntry(v ActiveTimersResponseTimersInner)`

SetEntry sets Entry field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


