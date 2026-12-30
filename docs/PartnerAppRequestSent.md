# PartnerAppRequestSent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Availability** | **string** |  |
**ConnectionId** | **string** |  |
**Id** | **string** |  |
**Offer** | [**NullablePartnerAppRequestProgressOffer**](PartnerAppRequestProgressOffer.md) |  |
**State** | **string** |  |
**Status** | **string** |  |

## Methods

### NewPartnerAppRequestSent

`func NewPartnerAppRequestSent(availability string, connectionId string, id string, offer NullablePartnerAppRequestProgressOffer, state string, status string, ) *PartnerAppRequestSent`

NewPartnerAppRequestSent instantiates a new PartnerAppRequestSent object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerAppRequestSentWithDefaults

`func NewPartnerAppRequestSentWithDefaults() *PartnerAppRequestSent`

NewPartnerAppRequestSentWithDefaults instantiates a new PartnerAppRequestSent object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAvailability

`func (o *PartnerAppRequestSent) GetAvailability() string`

GetAvailability returns the Availability field if non-nil, zero value otherwise.

### GetAvailabilityOk

`func (o *PartnerAppRequestSent) GetAvailabilityOk() (*string, bool)`

GetAvailabilityOk returns a tuple with the Availability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailability

`func (o *PartnerAppRequestSent) SetAvailability(v string)`

SetAvailability sets Availability field to given value.


### GetConnectionId

`func (o *PartnerAppRequestSent) GetConnectionId() string`

GetConnectionId returns the ConnectionId field if non-nil, zero value otherwise.

### GetConnectionIdOk

`func (o *PartnerAppRequestSent) GetConnectionIdOk() (*string, bool)`

GetConnectionIdOk returns a tuple with the ConnectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionId

`func (o *PartnerAppRequestSent) SetConnectionId(v string)`

SetConnectionId sets ConnectionId field to given value.


### GetId

`func (o *PartnerAppRequestSent) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PartnerAppRequestSent) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PartnerAppRequestSent) SetId(v string)`

SetId sets Id field to given value.


### GetOffer

`func (o *PartnerAppRequestSent) GetOffer() PartnerAppRequestProgressOffer`

GetOffer returns the Offer field if non-nil, zero value otherwise.

### GetOfferOk

`func (o *PartnerAppRequestSent) GetOfferOk() (*PartnerAppRequestProgressOffer, bool)`

GetOfferOk returns a tuple with the Offer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffer

`func (o *PartnerAppRequestSent) SetOffer(v PartnerAppRequestProgressOffer)`

SetOffer sets Offer field to given value.


### SetOfferNil

`func (o *PartnerAppRequestSent) SetOfferNil(b bool)`

 SetOfferNil sets the value for Offer to be an explicit nil

### UnsetOffer
`func (o *PartnerAppRequestSent) UnsetOffer()`

UnsetOffer ensures that no value is present for Offer, not even an explicit nil
### GetState

`func (o *PartnerAppRequestSent) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *PartnerAppRequestSent) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *PartnerAppRequestSent) SetState(v string)`

SetState sets State field to given value.


### GetStatus

`func (o *PartnerAppRequestSent) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PartnerAppRequestSent) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PartnerAppRequestSent) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


