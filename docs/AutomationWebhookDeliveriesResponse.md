# AutomationWebhookDeliveriesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]AutomationWebhookDeliveriesResponseItemsInner**](AutomationWebhookDeliveriesResponseItemsInner.md) |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewAutomationWebhookDeliveriesResponse

`func NewAutomationWebhookDeliveriesResponse(items []AutomationWebhookDeliveriesResponseItemsInner, nextCursor NullableString, ) *AutomationWebhookDeliveriesResponse`

NewAutomationWebhookDeliveriesResponse instantiates a new AutomationWebhookDeliveriesResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationWebhookDeliveriesResponseWithDefaults

`func NewAutomationWebhookDeliveriesResponseWithDefaults() *AutomationWebhookDeliveriesResponse`

NewAutomationWebhookDeliveriesResponseWithDefaults instantiates a new AutomationWebhookDeliveriesResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *AutomationWebhookDeliveriesResponse) GetItems() []AutomationWebhookDeliveriesResponseItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *AutomationWebhookDeliveriesResponse) GetItemsOk() (*[]AutomationWebhookDeliveriesResponseItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *AutomationWebhookDeliveriesResponse) SetItems(v []AutomationWebhookDeliveriesResponseItemsInner)`

SetItems sets Items field to given value.


### GetNextCursor

`func (o *AutomationWebhookDeliveriesResponse) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *AutomationWebhookDeliveriesResponse) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *AutomationWebhookDeliveriesResponse) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *AutomationWebhookDeliveriesResponse) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *AutomationWebhookDeliveriesResponse) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


