# LockEntriesForInvoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreateZeroAmountBillable** | Pointer to **bool** |  | [optional] [default to false]
**Currency** | Pointer to **string** |  | [optional]
**Description** | Pointer to **string** |  | [optional]
**EntryIds** | **[]string** |  |
**FxRateMicros** | Pointer to **int64** |  | [optional] [default to 1000000]
**LockIntentId** | **string** |  |
**ProjectId** | **string** |  |
**TaxClass** | Pointer to **string** |  | [optional]

## Methods

### NewLockEntriesForInvoice

`func NewLockEntriesForInvoice(entryIds []string, lockIntentId string, projectId string, ) *LockEntriesForInvoice`

NewLockEntriesForInvoice instantiates a new LockEntriesForInvoice object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewLockEntriesForInvoiceWithDefaults

`func NewLockEntriesForInvoiceWithDefaults() *LockEntriesForInvoice`

NewLockEntriesForInvoiceWithDefaults instantiates a new LockEntriesForInvoice object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCreateZeroAmountBillable

`func (o *LockEntriesForInvoice) GetCreateZeroAmountBillable() bool`

GetCreateZeroAmountBillable returns the CreateZeroAmountBillable field if non-nil, zero value otherwise.

### GetCreateZeroAmountBillableOk

`func (o *LockEntriesForInvoice) GetCreateZeroAmountBillableOk() (*bool, bool)`

GetCreateZeroAmountBillableOk returns a tuple with the CreateZeroAmountBillable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreateZeroAmountBillable

`func (o *LockEntriesForInvoice) SetCreateZeroAmountBillable(v bool)`

SetCreateZeroAmountBillable sets CreateZeroAmountBillable field to given value.

### HasCreateZeroAmountBillable

`func (o *LockEntriesForInvoice) HasCreateZeroAmountBillable() bool`

HasCreateZeroAmountBillable returns a boolean if a field has been set.

### GetCurrency

`func (o *LockEntriesForInvoice) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *LockEntriesForInvoice) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *LockEntriesForInvoice) SetCurrency(v string)`

SetCurrency sets Currency field to given value.

### HasCurrency

`func (o *LockEntriesForInvoice) HasCurrency() bool`

HasCurrency returns a boolean if a field has been set.

### GetDescription

`func (o *LockEntriesForInvoice) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LockEntriesForInvoice) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LockEntriesForInvoice) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *LockEntriesForInvoice) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEntryIds

`func (o *LockEntriesForInvoice) GetEntryIds() []string`

GetEntryIds returns the EntryIds field if non-nil, zero value otherwise.

### GetEntryIdsOk

`func (o *LockEntriesForInvoice) GetEntryIdsOk() (*[]string, bool)`

GetEntryIdsOk returns a tuple with the EntryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntryIds

`func (o *LockEntriesForInvoice) SetEntryIds(v []string)`

SetEntryIds sets EntryIds field to given value.


### GetFxRateMicros

`func (o *LockEntriesForInvoice) GetFxRateMicros() int64`

GetFxRateMicros returns the FxRateMicros field if non-nil, zero value otherwise.

### GetFxRateMicrosOk

`func (o *LockEntriesForInvoice) GetFxRateMicrosOk() (*int64, bool)`

GetFxRateMicrosOk returns a tuple with the FxRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFxRateMicros

`func (o *LockEntriesForInvoice) SetFxRateMicros(v int64)`

SetFxRateMicros sets FxRateMicros field to given value.

### HasFxRateMicros

`func (o *LockEntriesForInvoice) HasFxRateMicros() bool`

HasFxRateMicros returns a boolean if a field has been set.

### GetLockIntentId

`func (o *LockEntriesForInvoice) GetLockIntentId() string`

GetLockIntentId returns the LockIntentId field if non-nil, zero value otherwise.

### GetLockIntentIdOk

`func (o *LockEntriesForInvoice) GetLockIntentIdOk() (*string, bool)`

GetLockIntentIdOk returns a tuple with the LockIntentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockIntentId

`func (o *LockEntriesForInvoice) SetLockIntentId(v string)`

SetLockIntentId sets LockIntentId field to given value.


### GetProjectId

`func (o *LockEntriesForInvoice) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *LockEntriesForInvoice) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *LockEntriesForInvoice) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetTaxClass

`func (o *LockEntriesForInvoice) GetTaxClass() string`

GetTaxClass returns the TaxClass field if non-nil, zero value otherwise.

### GetTaxClassOk

`func (o *LockEntriesForInvoice) GetTaxClassOk() (*string, bool)`

GetTaxClassOk returns a tuple with the TaxClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaxClass

`func (o *LockEntriesForInvoice) SetTaxClass(v string)`

SetTaxClass sets TaxClass field to given value.

### HasTaxClass

`func (o *LockEntriesForInvoice) HasTaxClass() bool`

HasTaxClass returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


