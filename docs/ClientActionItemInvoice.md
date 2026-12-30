# ClientActionItemInvoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Currency** | **string** |  |
**MinorUnitExponent** | **int32** |  |
**Number** | **NullableString** |  |
**TotalMinorUnits** | **int32** |  |

## Methods

### NewClientActionItemInvoice

`func NewClientActionItemInvoice(currency string, minorUnitExponent int32, number NullableString, totalMinorUnits int32, ) *ClientActionItemInvoice`

NewClientActionItemInvoice instantiates a new ClientActionItemInvoice object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientActionItemInvoiceWithDefaults

`func NewClientActionItemInvoiceWithDefaults() *ClientActionItemInvoice`

NewClientActionItemInvoiceWithDefaults instantiates a new ClientActionItemInvoice object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCurrency

`func (o *ClientActionItemInvoice) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *ClientActionItemInvoice) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *ClientActionItemInvoice) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetMinorUnitExponent

`func (o *ClientActionItemInvoice) GetMinorUnitExponent() int32`

GetMinorUnitExponent returns the MinorUnitExponent field if non-nil, zero value otherwise.

### GetMinorUnitExponentOk

`func (o *ClientActionItemInvoice) GetMinorUnitExponentOk() (*int32, bool)`

GetMinorUnitExponentOk returns a tuple with the MinorUnitExponent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinorUnitExponent

`func (o *ClientActionItemInvoice) SetMinorUnitExponent(v int32)`

SetMinorUnitExponent sets MinorUnitExponent field to given value.


### GetNumber

`func (o *ClientActionItemInvoice) GetNumber() string`

GetNumber returns the Number field if non-nil, zero value otherwise.

### GetNumberOk

`func (o *ClientActionItemInvoice) GetNumberOk() (*string, bool)`

GetNumberOk returns a tuple with the Number field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumber

`func (o *ClientActionItemInvoice) SetNumber(v string)`

SetNumber sets Number field to given value.


### SetNumberNil

`func (o *ClientActionItemInvoice) SetNumberNil(b bool)`

 SetNumberNil sets the value for Number to be an explicit nil

### UnsetNumber
`func (o *ClientActionItemInvoice) UnsetNumber()`

UnsetNumber ensures that no value is present for Number, not even an explicit nil
### GetTotalMinorUnits

`func (o *ClientActionItemInvoice) GetTotalMinorUnits() int32`

GetTotalMinorUnits returns the TotalMinorUnits field if non-nil, zero value otherwise.

### GetTotalMinorUnitsOk

`func (o *ClientActionItemInvoice) GetTotalMinorUnitsOk() (*int32, bool)`

GetTotalMinorUnitsOk returns a tuple with the TotalMinorUnits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalMinorUnits

`func (o *ClientActionItemInvoice) SetTotalMinorUnits(v int32)`

SetTotalMinorUnits sets TotalMinorUnits field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


