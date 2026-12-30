# CycleSlotChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CurrentQuantity** | **int32** |  |
**MonthlyUnitCents** | **int32** |  |
**Plan** | **string** |  |
**Quantity** | **int32** | Desired total number of extra monthly slots. Set zero to stop renewing. |
**RenewalQuantity** | **int32** |  |
**SuccessUrl** | Pointer to **string** |  | [optional]

## Methods

### NewCycleSlotChange

`func NewCycleSlotChange(currentQuantity int32, monthlyUnitCents int32, plan string, quantity int32, renewalQuantity int32, ) *CycleSlotChange`

NewCycleSlotChange instantiates a new CycleSlotChange object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCycleSlotChangeWithDefaults

`func NewCycleSlotChangeWithDefaults() *CycleSlotChange`

NewCycleSlotChangeWithDefaults instantiates a new CycleSlotChange object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCurrentQuantity

`func (o *CycleSlotChange) GetCurrentQuantity() int32`

GetCurrentQuantity returns the CurrentQuantity field if non-nil, zero value otherwise.

### GetCurrentQuantityOk

`func (o *CycleSlotChange) GetCurrentQuantityOk() (*int32, bool)`

GetCurrentQuantityOk returns a tuple with the CurrentQuantity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentQuantity

`func (o *CycleSlotChange) SetCurrentQuantity(v int32)`

SetCurrentQuantity sets CurrentQuantity field to given value.


### GetMonthlyUnitCents

`func (o *CycleSlotChange) GetMonthlyUnitCents() int32`

GetMonthlyUnitCents returns the MonthlyUnitCents field if non-nil, zero value otherwise.

### GetMonthlyUnitCentsOk

`func (o *CycleSlotChange) GetMonthlyUnitCentsOk() (*int32, bool)`

GetMonthlyUnitCentsOk returns a tuple with the MonthlyUnitCents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyUnitCents

`func (o *CycleSlotChange) SetMonthlyUnitCents(v int32)`

SetMonthlyUnitCents sets MonthlyUnitCents field to given value.


### GetPlan

`func (o *CycleSlotChange) GetPlan() string`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *CycleSlotChange) GetPlanOk() (*string, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *CycleSlotChange) SetPlan(v string)`

SetPlan sets Plan field to given value.


### GetQuantity

`func (o *CycleSlotChange) GetQuantity() int32`

GetQuantity returns the Quantity field if non-nil, zero value otherwise.

### GetQuantityOk

`func (o *CycleSlotChange) GetQuantityOk() (*int32, bool)`

GetQuantityOk returns a tuple with the Quantity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuantity

`func (o *CycleSlotChange) SetQuantity(v int32)`

SetQuantity sets Quantity field to given value.


### GetRenewalQuantity

`func (o *CycleSlotChange) GetRenewalQuantity() int32`

GetRenewalQuantity returns the RenewalQuantity field if non-nil, zero value otherwise.

### GetRenewalQuantityOk

`func (o *CycleSlotChange) GetRenewalQuantityOk() (*int32, bool)`

GetRenewalQuantityOk returns a tuple with the RenewalQuantity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenewalQuantity

`func (o *CycleSlotChange) SetRenewalQuantity(v int32)`

SetRenewalQuantity sets RenewalQuantity field to given value.


### GetSuccessUrl

`func (o *CycleSlotChange) GetSuccessUrl() string`

GetSuccessUrl returns the SuccessUrl field if non-nil, zero value otherwise.

### GetSuccessUrlOk

`func (o *CycleSlotChange) GetSuccessUrlOk() (*string, bool)`

GetSuccessUrlOk returns a tuple with the SuccessUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessUrl

`func (o *CycleSlotChange) SetSuccessUrl(v string)`

SetSuccessUrl sets SuccessUrl field to given value.

### HasSuccessUrl

`func (o *CycleSlotChange) HasSuccessUrl() bool`

HasSuccessUrl returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


