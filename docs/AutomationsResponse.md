# AutomationsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]AutomationDetailResponseAutomation**](AutomationDetailResponseAutomation.md) |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewAutomationsResponse

`func NewAutomationsResponse(items []AutomationDetailResponseAutomation, nextCursor NullableString, ) *AutomationsResponse`

NewAutomationsResponse instantiates a new AutomationsResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationsResponseWithDefaults

`func NewAutomationsResponseWithDefaults() *AutomationsResponse`

NewAutomationsResponseWithDefaults instantiates a new AutomationsResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *AutomationsResponse) GetItems() []AutomationDetailResponseAutomation`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *AutomationsResponse) GetItemsOk() (*[]AutomationDetailResponseAutomation, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *AutomationsResponse) SetItems(v []AutomationDetailResponseAutomation)`

SetItems sets Items field to given value.


### GetNextCursor

`func (o *AutomationsResponse) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *AutomationsResponse) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *AutomationsResponse) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *AutomationsResponse) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *AutomationsResponse) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


