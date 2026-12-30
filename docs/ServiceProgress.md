# ServiceProgress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AmountMicros** | **NullableInt64** |  |
**Delivery** | [**NullablePartnerAppRequestProgressDelivery**](PartnerAppRequestProgressDelivery.md) |  |
**Id** | **string** |  |
**Payment** | **string** |  |
**Status** | **string** |  |
**Transaction** | **NullableString** |  |

## Methods

### NewServiceProgress

`func NewServiceProgress(amountMicros NullableInt64, delivery NullablePartnerAppRequestProgressDelivery, id string, payment string, status string, transaction NullableString, ) *ServiceProgress`

NewServiceProgress instantiates a new ServiceProgress object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewServiceProgressWithDefaults

`func NewServiceProgressWithDefaults() *ServiceProgress`

NewServiceProgressWithDefaults instantiates a new ServiceProgress object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAmountMicros

`func (o *ServiceProgress) GetAmountMicros() int64`

GetAmountMicros returns the AmountMicros field if non-nil, zero value otherwise.

### GetAmountMicrosOk

`func (o *ServiceProgress) GetAmountMicrosOk() (*int64, bool)`

GetAmountMicrosOk returns a tuple with the AmountMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmountMicros

`func (o *ServiceProgress) SetAmountMicros(v int64)`

SetAmountMicros sets AmountMicros field to given value.


### SetAmountMicrosNil

`func (o *ServiceProgress) SetAmountMicrosNil(b bool)`

 SetAmountMicrosNil sets the value for AmountMicros to be an explicit nil

### UnsetAmountMicros
`func (o *ServiceProgress) UnsetAmountMicros()`

UnsetAmountMicros ensures that no value is present for AmountMicros, not even an explicit nil
### GetDelivery

`func (o *ServiceProgress) GetDelivery() PartnerAppRequestProgressDelivery`

GetDelivery returns the Delivery field if non-nil, zero value otherwise.

### GetDeliveryOk

`func (o *ServiceProgress) GetDeliveryOk() (*PartnerAppRequestProgressDelivery, bool)`

GetDeliveryOk returns a tuple with the Delivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivery

`func (o *ServiceProgress) SetDelivery(v PartnerAppRequestProgressDelivery)`

SetDelivery sets Delivery field to given value.


### SetDeliveryNil

`func (o *ServiceProgress) SetDeliveryNil(b bool)`

 SetDeliveryNil sets the value for Delivery to be an explicit nil

### UnsetDelivery
`func (o *ServiceProgress) UnsetDelivery()`

UnsetDelivery ensures that no value is present for Delivery, not even an explicit nil
### GetId

`func (o *ServiceProgress) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ServiceProgress) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ServiceProgress) SetId(v string)`

SetId sets Id field to given value.


### GetPayment

`func (o *ServiceProgress) GetPayment() string`

GetPayment returns the Payment field if non-nil, zero value otherwise.

### GetPaymentOk

`func (o *ServiceProgress) GetPaymentOk() (*string, bool)`

GetPaymentOk returns a tuple with the Payment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayment

`func (o *ServiceProgress) SetPayment(v string)`

SetPayment sets Payment field to given value.


### GetStatus

`func (o *ServiceProgress) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ServiceProgress) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ServiceProgress) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTransaction

`func (o *ServiceProgress) GetTransaction() string`

GetTransaction returns the Transaction field if non-nil, zero value otherwise.

### GetTransactionOk

`func (o *ServiceProgress) GetTransactionOk() (*string, bool)`

GetTransactionOk returns a tuple with the Transaction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransaction

`func (o *ServiceProgress) SetTransaction(v string)`

SetTransaction sets Transaction field to given value.


### SetTransactionNil

`func (o *ServiceProgress) SetTransactionNil(b bool)`

 SetTransactionNil sets the value for Transaction to be an explicit nil

### UnsetTransaction
`func (o *ServiceProgress) UnsetTransaction()`

UnsetTransaction ensures that no value is present for Transaction, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


