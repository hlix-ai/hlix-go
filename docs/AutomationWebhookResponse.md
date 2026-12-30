# AutomationWebhookResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Deliveries** | [**[]AutomationWebhookDeliveriesResponseItemsInner**](AutomationWebhookDeliveriesResponseItemsInner.md) |  |
**Webhook** | [**NullableAutomationWebhookResponseWebhook**](AutomationWebhookResponseWebhook.md) |  |

## Methods

### NewAutomationWebhookResponse

`func NewAutomationWebhookResponse(deliveries []AutomationWebhookDeliveriesResponseItemsInner, webhook NullableAutomationWebhookResponseWebhook, ) *AutomationWebhookResponse`

NewAutomationWebhookResponse instantiates a new AutomationWebhookResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationWebhookResponseWithDefaults

`func NewAutomationWebhookResponseWithDefaults() *AutomationWebhookResponse`

NewAutomationWebhookResponseWithDefaults instantiates a new AutomationWebhookResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDeliveries

`func (o *AutomationWebhookResponse) GetDeliveries() []AutomationWebhookDeliveriesResponseItemsInner`

GetDeliveries returns the Deliveries field if non-nil, zero value otherwise.

### GetDeliveriesOk

`func (o *AutomationWebhookResponse) GetDeliveriesOk() (*[]AutomationWebhookDeliveriesResponseItemsInner, bool)`

GetDeliveriesOk returns a tuple with the Deliveries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveries

`func (o *AutomationWebhookResponse) SetDeliveries(v []AutomationWebhookDeliveriesResponseItemsInner)`

SetDeliveries sets Deliveries field to given value.


### GetWebhook

`func (o *AutomationWebhookResponse) GetWebhook() AutomationWebhookResponseWebhook`

GetWebhook returns the Webhook field if non-nil, zero value otherwise.

### GetWebhookOk

`func (o *AutomationWebhookResponse) GetWebhookOk() (*AutomationWebhookResponseWebhook, bool)`

GetWebhookOk returns a tuple with the Webhook field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhook

`func (o *AutomationWebhookResponse) SetWebhook(v AutomationWebhookResponseWebhook)`

SetWebhook sets Webhook field to given value.


### SetWebhookNil

`func (o *AutomationWebhookResponse) SetWebhookNil(b bool)`

 SetWebhookNil sets the value for Webhook to be an explicit nil

### UnsetWebhook
`func (o *AutomationWebhookResponse) UnsetWebhook()`

UnsetWebhook ensures that no value is present for Webhook, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


