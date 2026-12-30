# CycleRunActivity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Events** | [**[]CycleRunActivityEventsInner**](CycleRunActivityEventsInner.md) |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewCycleRunActivity

`func NewCycleRunActivity(events []CycleRunActivityEventsInner, nextCursor NullableString, ) *CycleRunActivity`

NewCycleRunActivity instantiates a new CycleRunActivity object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCycleRunActivityWithDefaults

`func NewCycleRunActivityWithDefaults() *CycleRunActivity`

NewCycleRunActivityWithDefaults instantiates a new CycleRunActivity object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEvents

`func (o *CycleRunActivity) GetEvents() []CycleRunActivityEventsInner`

GetEvents returns the Events field if non-nil, zero value otherwise.

### GetEventsOk

`func (o *CycleRunActivity) GetEventsOk() (*[]CycleRunActivityEventsInner, bool)`

GetEventsOk returns a tuple with the Events field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvents

`func (o *CycleRunActivity) SetEvents(v []CycleRunActivityEventsInner)`

SetEvents sets Events field to given value.


### GetNextCursor

`func (o *CycleRunActivity) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *CycleRunActivity) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *CycleRunActivity) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *CycleRunActivity) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *CycleRunActivity) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


