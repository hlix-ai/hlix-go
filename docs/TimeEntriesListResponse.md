# TimeEntriesListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Entries** | [**[]ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewTimeEntriesListResponse

`func NewTimeEntriesListResponse(entries []ActiveTimersResponseTimersInner, nextCursor NullableString, ) *TimeEntriesListResponse`

NewTimeEntriesListResponse instantiates a new TimeEntriesListResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTimeEntriesListResponseWithDefaults

`func NewTimeEntriesListResponseWithDefaults() *TimeEntriesListResponse`

NewTimeEntriesListResponseWithDefaults instantiates a new TimeEntriesListResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEntries

`func (o *TimeEntriesListResponse) GetEntries() []ActiveTimersResponseTimersInner`

GetEntries returns the Entries field if non-nil, zero value otherwise.

### GetEntriesOk

`func (o *TimeEntriesListResponse) GetEntriesOk() (*[]ActiveTimersResponseTimersInner, bool)`

GetEntriesOk returns a tuple with the Entries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntries

`func (o *TimeEntriesListResponse) SetEntries(v []ActiveTimersResponseTimersInner)`

SetEntries sets Entries field to given value.


### GetNextCursor

`func (o *TimeEntriesListResponse) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *TimeEntriesListResponse) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *TimeEntriesListResponse) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *TimeEntriesListResponse) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *TimeEntriesListResponse) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


