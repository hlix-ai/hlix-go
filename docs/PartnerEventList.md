# PartnerEventList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Events** | [**[]PartnerEventListEventsInner**](PartnerEventListEventsInner.md) |  |
**Next** | **NullableString** |  |

## Methods

### NewPartnerEventList

`func NewPartnerEventList(events []PartnerEventListEventsInner, next NullableString, ) *PartnerEventList`

NewPartnerEventList instantiates a new PartnerEventList object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerEventListWithDefaults

`func NewPartnerEventListWithDefaults() *PartnerEventList`

NewPartnerEventListWithDefaults instantiates a new PartnerEventList object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEvents

`func (o *PartnerEventList) GetEvents() []PartnerEventListEventsInner`

GetEvents returns the Events field if non-nil, zero value otherwise.

### GetEventsOk

`func (o *PartnerEventList) GetEventsOk() (*[]PartnerEventListEventsInner, bool)`

GetEventsOk returns a tuple with the Events field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvents

`func (o *PartnerEventList) SetEvents(v []PartnerEventListEventsInner)`

SetEvents sets Events field to given value.


### GetNext

`func (o *PartnerEventList) GetNext() string`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *PartnerEventList) GetNextOk() (*string, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *PartnerEventList) SetNext(v string)`

SetNext sets Next field to given value.


### SetNextNil

`func (o *PartnerEventList) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *PartnerEventList) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


