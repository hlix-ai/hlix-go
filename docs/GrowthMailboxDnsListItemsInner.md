# GrowthMailboxDnsListItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Dkim** | [**GrowthMailboxDnsDkim**](GrowthMailboxDnsDkim.md) |  |
**Dmarc** | [**GrowthMailboxDnsDmarc**](GrowthMailboxDnsDmarc.md) |  |
**Domain** | **string** |  |
**MailboxId** | **string** |  |
**Spf** | [**GrowthMailboxDnsSpf**](GrowthMailboxDnsSpf.md) |  |

## Methods

### NewGrowthMailboxDnsListItemsInner

`func NewGrowthMailboxDnsListItemsInner(dkim GrowthMailboxDnsDkim, dmarc GrowthMailboxDnsDmarc, domain string, mailboxId string, spf GrowthMailboxDnsSpf, ) *GrowthMailboxDnsListItemsInner`

NewGrowthMailboxDnsListItemsInner instantiates a new GrowthMailboxDnsListItemsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewGrowthMailboxDnsListItemsInnerWithDefaults

`func NewGrowthMailboxDnsListItemsInnerWithDefaults() *GrowthMailboxDnsListItemsInner`

NewGrowthMailboxDnsListItemsInnerWithDefaults instantiates a new GrowthMailboxDnsListItemsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDkim

`func (o *GrowthMailboxDnsListItemsInner) GetDkim() GrowthMailboxDnsDkim`

GetDkim returns the Dkim field if non-nil, zero value otherwise.

### GetDkimOk

`func (o *GrowthMailboxDnsListItemsInner) GetDkimOk() (*GrowthMailboxDnsDkim, bool)`

GetDkimOk returns a tuple with the Dkim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDkim

`func (o *GrowthMailboxDnsListItemsInner) SetDkim(v GrowthMailboxDnsDkim)`

SetDkim sets Dkim field to given value.


### GetDmarc

`func (o *GrowthMailboxDnsListItemsInner) GetDmarc() GrowthMailboxDnsDmarc`

GetDmarc returns the Dmarc field if non-nil, zero value otherwise.

### GetDmarcOk

`func (o *GrowthMailboxDnsListItemsInner) GetDmarcOk() (*GrowthMailboxDnsDmarc, bool)`

GetDmarcOk returns a tuple with the Dmarc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDmarc

`func (o *GrowthMailboxDnsListItemsInner) SetDmarc(v GrowthMailboxDnsDmarc)`

SetDmarc sets Dmarc field to given value.


### GetDomain

`func (o *GrowthMailboxDnsListItemsInner) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *GrowthMailboxDnsListItemsInner) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *GrowthMailboxDnsListItemsInner) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetMailboxId

`func (o *GrowthMailboxDnsListItemsInner) GetMailboxId() string`

GetMailboxId returns the MailboxId field if non-nil, zero value otherwise.

### GetMailboxIdOk

`func (o *GrowthMailboxDnsListItemsInner) GetMailboxIdOk() (*string, bool)`

GetMailboxIdOk returns a tuple with the MailboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMailboxId

`func (o *GrowthMailboxDnsListItemsInner) SetMailboxId(v string)`

SetMailboxId sets MailboxId field to given value.


### GetSpf

`func (o *GrowthMailboxDnsListItemsInner) GetSpf() GrowthMailboxDnsSpf`

GetSpf returns the Spf field if non-nil, zero value otherwise.

### GetSpfOk

`func (o *GrowthMailboxDnsListItemsInner) GetSpfOk() (*GrowthMailboxDnsSpf, bool)`

GetSpfOk returns a tuple with the Spf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpf

`func (o *GrowthMailboxDnsListItemsInner) SetSpf(v GrowthMailboxDnsSpf)`

SetSpf sets Spf field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


