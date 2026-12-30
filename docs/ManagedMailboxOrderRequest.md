# ManagedMailboxOrderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Contact** | [**ManagedMailboxOrderRequestContact**](ManagedMailboxOrderRequestContact.md) |  |
**Draft** | Pointer to [**ManagedMailboxOrderRequestDraft**](ManagedMailboxOrderRequestDraft.md) |  | [optional]
**IdempotencyKey** | **string** |  |
**QuoteId** | **string** |  |

## Methods

### NewManagedMailboxOrderRequest

`func NewManagedMailboxOrderRequest(contact ManagedMailboxOrderRequestContact, idempotencyKey string, quoteId string, ) *ManagedMailboxOrderRequest`

NewManagedMailboxOrderRequest instantiates a new ManagedMailboxOrderRequest object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewManagedMailboxOrderRequestWithDefaults

`func NewManagedMailboxOrderRequestWithDefaults() *ManagedMailboxOrderRequest`

NewManagedMailboxOrderRequestWithDefaults instantiates a new ManagedMailboxOrderRequest object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetContact

`func (o *ManagedMailboxOrderRequest) GetContact() ManagedMailboxOrderRequestContact`

GetContact returns the Contact field if non-nil, zero value otherwise.

### GetContactOk

`func (o *ManagedMailboxOrderRequest) GetContactOk() (*ManagedMailboxOrderRequestContact, bool)`

GetContactOk returns a tuple with the Contact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContact

`func (o *ManagedMailboxOrderRequest) SetContact(v ManagedMailboxOrderRequestContact)`

SetContact sets Contact field to given value.


### GetDraft

`func (o *ManagedMailboxOrderRequest) GetDraft() ManagedMailboxOrderRequestDraft`

GetDraft returns the Draft field if non-nil, zero value otherwise.

### GetDraftOk

`func (o *ManagedMailboxOrderRequest) GetDraftOk() (*ManagedMailboxOrderRequestDraft, bool)`

GetDraftOk returns a tuple with the Draft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraft

`func (o *ManagedMailboxOrderRequest) SetDraft(v ManagedMailboxOrderRequestDraft)`

SetDraft sets Draft field to given value.

### HasDraft

`func (o *ManagedMailboxOrderRequest) HasDraft() bool`

HasDraft returns a boolean if a field has been set.

### GetIdempotencyKey

`func (o *ManagedMailboxOrderRequest) GetIdempotencyKey() string`

GetIdempotencyKey returns the IdempotencyKey field if non-nil, zero value otherwise.

### GetIdempotencyKeyOk

`func (o *ManagedMailboxOrderRequest) GetIdempotencyKeyOk() (*string, bool)`

GetIdempotencyKeyOk returns a tuple with the IdempotencyKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdempotencyKey

`func (o *ManagedMailboxOrderRequest) SetIdempotencyKey(v string)`

SetIdempotencyKey sets IdempotencyKey field to given value.


### GetQuoteId

`func (o *ManagedMailboxOrderRequest) GetQuoteId() string`

GetQuoteId returns the QuoteId field if non-nil, zero value otherwise.

### GetQuoteIdOk

`func (o *ManagedMailboxOrderRequest) GetQuoteIdOk() (*string, bool)`

GetQuoteIdOk returns a tuple with the QuoteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuoteId

`func (o *ManagedMailboxOrderRequest) SetQuoteId(v string)`

SetQuoteId sets QuoteId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


