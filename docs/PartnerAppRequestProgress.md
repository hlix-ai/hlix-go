# PartnerAppRequestProgress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConnectionId** | **string** |  |
**Delivery** | [**NullablePartnerAppRequestProgressDelivery**](PartnerAppRequestProgressDelivery.md) |  |
**Held** | **bool** |  |
**Id** | **string** |  |
**Offer** | [**NullablePartnerAppRequestProgressOffer**](PartnerAppRequestProgressOffer.md) |  |
**State** | **string** |  |
**Status** | **string** |  |

## Methods

### NewPartnerAppRequestProgress

`func NewPartnerAppRequestProgress(connectionId string, delivery NullablePartnerAppRequestProgressDelivery, held bool, id string, offer NullablePartnerAppRequestProgressOffer, state string, status string, ) *PartnerAppRequestProgress`

NewPartnerAppRequestProgress instantiates a new PartnerAppRequestProgress object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerAppRequestProgressWithDefaults

`func NewPartnerAppRequestProgressWithDefaults() *PartnerAppRequestProgress`

NewPartnerAppRequestProgressWithDefaults instantiates a new PartnerAppRequestProgress object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetConnectionId

`func (o *PartnerAppRequestProgress) GetConnectionId() string`

GetConnectionId returns the ConnectionId field if non-nil, zero value otherwise.

### GetConnectionIdOk

`func (o *PartnerAppRequestProgress) GetConnectionIdOk() (*string, bool)`

GetConnectionIdOk returns a tuple with the ConnectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionId

`func (o *PartnerAppRequestProgress) SetConnectionId(v string)`

SetConnectionId sets ConnectionId field to given value.


### GetDelivery

`func (o *PartnerAppRequestProgress) GetDelivery() PartnerAppRequestProgressDelivery`

GetDelivery returns the Delivery field if non-nil, zero value otherwise.

### GetDeliveryOk

`func (o *PartnerAppRequestProgress) GetDeliveryOk() (*PartnerAppRequestProgressDelivery, bool)`

GetDeliveryOk returns a tuple with the Delivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivery

`func (o *PartnerAppRequestProgress) SetDelivery(v PartnerAppRequestProgressDelivery)`

SetDelivery sets Delivery field to given value.


### SetDeliveryNil

`func (o *PartnerAppRequestProgress) SetDeliveryNil(b bool)`

 SetDeliveryNil sets the value for Delivery to be an explicit nil

### UnsetDelivery
`func (o *PartnerAppRequestProgress) UnsetDelivery()`

UnsetDelivery ensures that no value is present for Delivery, not even an explicit nil
### GetHeld

`func (o *PartnerAppRequestProgress) GetHeld() bool`

GetHeld returns the Held field if non-nil, zero value otherwise.

### GetHeldOk

`func (o *PartnerAppRequestProgress) GetHeldOk() (*bool, bool)`

GetHeldOk returns a tuple with the Held field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeld

`func (o *PartnerAppRequestProgress) SetHeld(v bool)`

SetHeld sets Held field to given value.


### GetId

`func (o *PartnerAppRequestProgress) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PartnerAppRequestProgress) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PartnerAppRequestProgress) SetId(v string)`

SetId sets Id field to given value.


### GetOffer

`func (o *PartnerAppRequestProgress) GetOffer() PartnerAppRequestProgressOffer`

GetOffer returns the Offer field if non-nil, zero value otherwise.

### GetOfferOk

`func (o *PartnerAppRequestProgress) GetOfferOk() (*PartnerAppRequestProgressOffer, bool)`

GetOfferOk returns a tuple with the Offer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffer

`func (o *PartnerAppRequestProgress) SetOffer(v PartnerAppRequestProgressOffer)`

SetOffer sets Offer field to given value.


### SetOfferNil

`func (o *PartnerAppRequestProgress) SetOfferNil(b bool)`

 SetOfferNil sets the value for Offer to be an explicit nil

### UnsetOffer
`func (o *PartnerAppRequestProgress) UnsetOffer()`

UnsetOffer ensures that no value is present for Offer, not even an explicit nil
### GetState

`func (o *PartnerAppRequestProgress) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *PartnerAppRequestProgress) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *PartnerAppRequestProgress) SetState(v string)`

SetState sets State field to given value.


### GetStatus

`func (o *PartnerAppRequestProgress) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PartnerAppRequestProgress) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PartnerAppRequestProgress) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


