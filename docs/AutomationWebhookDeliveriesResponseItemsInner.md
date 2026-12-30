# AutomationWebhookDeliveriesResponseItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeliveryId** | **NullableString** |  |
**HttpStatus** | **int32** |  |
**Id** | **string** |  |
**Reason** | **NullableString** |  |
**ReceivedAt** | **time.Time** |  |
**RunId** | **NullableString** |  |
**Status** | **string** |  |

## Methods

### NewAutomationWebhookDeliveriesResponseItemsInner

`func NewAutomationWebhookDeliveriesResponseItemsInner(deliveryId NullableString, httpStatus int32, id string, reason NullableString, receivedAt time.Time, runId NullableString, status string, ) *AutomationWebhookDeliveriesResponseItemsInner`

NewAutomationWebhookDeliveriesResponseItemsInner instantiates a new AutomationWebhookDeliveriesResponseItemsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationWebhookDeliveriesResponseItemsInnerWithDefaults

`func NewAutomationWebhookDeliveriesResponseItemsInnerWithDefaults() *AutomationWebhookDeliveriesResponseItemsInner`

NewAutomationWebhookDeliveriesResponseItemsInnerWithDefaults instantiates a new AutomationWebhookDeliveriesResponseItemsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDeliveryId

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetDeliveryId() string`

GetDeliveryId returns the DeliveryId field if non-nil, zero value otherwise.

### GetDeliveryIdOk

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetDeliveryIdOk() (*string, bool)`

GetDeliveryIdOk returns a tuple with the DeliveryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryId

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetDeliveryId(v string)`

SetDeliveryId sets DeliveryId field to given value.


### SetDeliveryIdNil

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetDeliveryIdNil(b bool)`

 SetDeliveryIdNil sets the value for DeliveryId to be an explicit nil

### UnsetDeliveryId
`func (o *AutomationWebhookDeliveriesResponseItemsInner) UnsetDeliveryId()`

UnsetDeliveryId ensures that no value is present for DeliveryId, not even an explicit nil
### GetHttpStatus

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetHttpStatus() int32`

GetHttpStatus returns the HttpStatus field if non-nil, zero value otherwise.

### GetHttpStatusOk

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetHttpStatusOk() (*int32, bool)`

GetHttpStatusOk returns a tuple with the HttpStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHttpStatus

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetHttpStatus(v int32)`

SetHttpStatus sets HttpStatus field to given value.


### GetId

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetId(v string)`

SetId sets Id field to given value.


### GetReason

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetReason(v string)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *AutomationWebhookDeliveriesResponseItemsInner) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil
### GetReceivedAt

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetReceivedAt() time.Time`

GetReceivedAt returns the ReceivedAt field if non-nil, zero value otherwise.

### GetReceivedAtOk

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetReceivedAtOk() (*time.Time, bool)`

GetReceivedAtOk returns a tuple with the ReceivedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReceivedAt

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetReceivedAt(v time.Time)`

SetReceivedAt sets ReceivedAt field to given value.


### GetRunId

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetRunId() string`

GetRunId returns the RunId field if non-nil, zero value otherwise.

### GetRunIdOk

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetRunIdOk() (*string, bool)`

GetRunIdOk returns a tuple with the RunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunId

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetRunId(v string)`

SetRunId sets RunId field to given value.


### SetRunIdNil

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetRunIdNil(b bool)`

 SetRunIdNil sets the value for RunId to be an explicit nil

### UnsetRunId
`func (o *AutomationWebhookDeliveriesResponseItemsInner) UnsetRunId()`

UnsetRunId ensures that no value is present for RunId, not even an explicit nil
### GetStatus

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AutomationWebhookDeliveriesResponseItemsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AutomationWebhookDeliveriesResponseItemsInner) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


