# AutomationRunsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]AutomationRunsResponseItemsInner**](AutomationRunsResponseItemsInner.md) |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewAutomationRunsResponse

`func NewAutomationRunsResponse(items []AutomationRunsResponseItemsInner, nextCursor NullableString, ) *AutomationRunsResponse`

NewAutomationRunsResponse instantiates a new AutomationRunsResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationRunsResponseWithDefaults

`func NewAutomationRunsResponseWithDefaults() *AutomationRunsResponse`

NewAutomationRunsResponseWithDefaults instantiates a new AutomationRunsResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *AutomationRunsResponse) GetItems() []AutomationRunsResponseItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *AutomationRunsResponse) GetItemsOk() (*[]AutomationRunsResponseItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *AutomationRunsResponse) SetItems(v []AutomationRunsResponseItemsInner)`

SetItems sets Items field to given value.


### GetNextCursor

`func (o *AutomationRunsResponse) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *AutomationRunsResponse) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *AutomationRunsResponse) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *AutomationRunsResponse) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *AutomationRunsResponse) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


