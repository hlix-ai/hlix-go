# OfferSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Currency** | **string** |  |
**DeliveryMinutes** | **int32** |  |
**Note** | Pointer to **string** |  | [optional] [default to ""]
**PriceMicros** | **int64** |  |
**ValidMinutes** | Pointer to **int32** |  | [optional] [default to 1440]

## Methods

### NewOfferSettings

`func NewOfferSettings(currency string, deliveryMinutes int32, priceMicros int64, ) *OfferSettings`

NewOfferSettings instantiates a new OfferSettings object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOfferSettingsWithDefaults

`func NewOfferSettingsWithDefaults() *OfferSettings`

NewOfferSettingsWithDefaults instantiates a new OfferSettings object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCurrency

`func (o *OfferSettings) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *OfferSettings) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *OfferSettings) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetDeliveryMinutes

`func (o *OfferSettings) GetDeliveryMinutes() int32`

GetDeliveryMinutes returns the DeliveryMinutes field if non-nil, zero value otherwise.

### GetDeliveryMinutesOk

`func (o *OfferSettings) GetDeliveryMinutesOk() (*int32, bool)`

GetDeliveryMinutesOk returns a tuple with the DeliveryMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryMinutes

`func (o *OfferSettings) SetDeliveryMinutes(v int32)`

SetDeliveryMinutes sets DeliveryMinutes field to given value.


### GetNote

`func (o *OfferSettings) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *OfferSettings) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *OfferSettings) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *OfferSettings) HasNote() bool`

HasNote returns a boolean if a field has been set.

### GetPriceMicros

`func (o *OfferSettings) GetPriceMicros() int64`

GetPriceMicros returns the PriceMicros field if non-nil, zero value otherwise.

### GetPriceMicrosOk

`func (o *OfferSettings) GetPriceMicrosOk() (*int64, bool)`

GetPriceMicrosOk returns a tuple with the PriceMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriceMicros

`func (o *OfferSettings) SetPriceMicros(v int64)`

SetPriceMicros sets PriceMicros field to given value.


### GetValidMinutes

`func (o *OfferSettings) GetValidMinutes() int32`

GetValidMinutes returns the ValidMinutes field if non-nil, zero value otherwise.

### GetValidMinutesOk

`func (o *OfferSettings) GetValidMinutesOk() (*int32, bool)`

GetValidMinutesOk returns a tuple with the ValidMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValidMinutes

`func (o *OfferSettings) SetValidMinutes(v int32)`

SetValidMinutes sets ValidMinutes field to given value.

### HasValidMinutes

`func (o *OfferSettings) HasValidMinutes() bool`

HasValidMinutes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


