# OwnedOfferSettingsSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Currency** | **string** |  |
**DeliveryMinutes** | **int32** |  |
**Note** | Pointer to **string** |  | [optional] [default to ""]
**PriceMicros** | **int64** |  |
**ValidMinutes** | Pointer to **int32** |  | [optional] [default to 1440]

## Methods

### NewOwnedOfferSettingsSettings

`func NewOwnedOfferSettingsSettings(currency string, deliveryMinutes int32, priceMicros int64, ) *OwnedOfferSettingsSettings`

NewOwnedOfferSettingsSettings instantiates a new OwnedOfferSettingsSettings object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOwnedOfferSettingsSettingsWithDefaults

`func NewOwnedOfferSettingsSettingsWithDefaults() *OwnedOfferSettingsSettings`

NewOwnedOfferSettingsSettingsWithDefaults instantiates a new OwnedOfferSettingsSettings object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCurrency

`func (o *OwnedOfferSettingsSettings) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *OwnedOfferSettingsSettings) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *OwnedOfferSettingsSettings) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetDeliveryMinutes

`func (o *OwnedOfferSettingsSettings) GetDeliveryMinutes() int32`

GetDeliveryMinutes returns the DeliveryMinutes field if non-nil, zero value otherwise.

### GetDeliveryMinutesOk

`func (o *OwnedOfferSettingsSettings) GetDeliveryMinutesOk() (*int32, bool)`

GetDeliveryMinutesOk returns a tuple with the DeliveryMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryMinutes

`func (o *OwnedOfferSettingsSettings) SetDeliveryMinutes(v int32)`

SetDeliveryMinutes sets DeliveryMinutes field to given value.


### GetNote

`func (o *OwnedOfferSettingsSettings) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *OwnedOfferSettingsSettings) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *OwnedOfferSettingsSettings) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *OwnedOfferSettingsSettings) HasNote() bool`

HasNote returns a boolean if a field has been set.

### GetPriceMicros

`func (o *OwnedOfferSettingsSettings) GetPriceMicros() int64`

GetPriceMicros returns the PriceMicros field if non-nil, zero value otherwise.

### GetPriceMicrosOk

`func (o *OwnedOfferSettingsSettings) GetPriceMicrosOk() (*int64, bool)`

GetPriceMicrosOk returns a tuple with the PriceMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriceMicros

`func (o *OwnedOfferSettingsSettings) SetPriceMicros(v int64)`

SetPriceMicros sets PriceMicros field to given value.


### GetValidMinutes

`func (o *OwnedOfferSettingsSettings) GetValidMinutes() int32`

GetValidMinutes returns the ValidMinutes field if non-nil, zero value otherwise.

### GetValidMinutesOk

`func (o *OwnedOfferSettingsSettings) GetValidMinutesOk() (*int32, bool)`

GetValidMinutesOk returns a tuple with the ValidMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValidMinutes

`func (o *OwnedOfferSettingsSettings) SetValidMinutes(v int32)`

SetValidMinutes sets ValidMinutes field to given value.

### HasValidMinutes

`func (o *OwnedOfferSettingsSettings) HasValidMinutes() bool`

HasValidMinutes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


