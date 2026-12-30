# AutomationStartBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IdempotencyKey** | **string** |  |
**Payload** | Pointer to **map[string]interface{}** |  | [optional]

## Methods

### NewAutomationStartBody

`func NewAutomationStartBody(idempotencyKey string, ) *AutomationStartBody`

NewAutomationStartBody instantiates a new AutomationStartBody object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationStartBodyWithDefaults

`func NewAutomationStartBodyWithDefaults() *AutomationStartBody`

NewAutomationStartBodyWithDefaults instantiates a new AutomationStartBody object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetIdempotencyKey

`func (o *AutomationStartBody) GetIdempotencyKey() string`

GetIdempotencyKey returns the IdempotencyKey field if non-nil, zero value otherwise.

### GetIdempotencyKeyOk

`func (o *AutomationStartBody) GetIdempotencyKeyOk() (*string, bool)`

GetIdempotencyKeyOk returns a tuple with the IdempotencyKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdempotencyKey

`func (o *AutomationStartBody) SetIdempotencyKey(v string)`

SetIdempotencyKey sets IdempotencyKey field to given value.


### GetPayload

`func (o *AutomationStartBody) GetPayload() map[string]interface{}`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *AutomationStartBody) GetPayloadOk() (*map[string]interface{}, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *AutomationStartBody) SetPayload(v map[string]interface{})`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *AutomationStartBody) HasPayload() bool`

HasPayload returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


