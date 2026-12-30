# InvoiceLockResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BillableId** | **NullableString** |  |
**Currency** | **string** |  |
**Entries** | [**[]ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |
**EntryIds** | **[]string** |  |
**Evaluation** | [**InvoiceLockResponseEvaluation**](InvoiceLockResponseEvaluation.md) |  |
**IdempotentReplay** | **bool** |  |
**InvoiceAmountMicros** | **int64** |  |
**LockIntentId** | **string** |  |
**LockedBillableRef** | **string** |  |
**ProjectId** | **string** |  |
**RoundedBillableSec** | **int32** |  |
**SkippedAsUsage** | Pointer to [**[]ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  | [optional]

## Methods

### NewInvoiceLockResponse

`func NewInvoiceLockResponse(billableId NullableString, currency string, entries []ActiveTimersResponseTimersInner, entryIds []string, evaluation InvoiceLockResponseEvaluation, idempotentReplay bool, invoiceAmountMicros int64, lockIntentId string, lockedBillableRef string, projectId string, roundedBillableSec int32, ) *InvoiceLockResponse`

NewInvoiceLockResponse instantiates a new InvoiceLockResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewInvoiceLockResponseWithDefaults

`func NewInvoiceLockResponseWithDefaults() *InvoiceLockResponse`

NewInvoiceLockResponseWithDefaults instantiates a new InvoiceLockResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBillableId

`func (o *InvoiceLockResponse) GetBillableId() string`

GetBillableId returns the BillableId field if non-nil, zero value otherwise.

### GetBillableIdOk

`func (o *InvoiceLockResponse) GetBillableIdOk() (*string, bool)`

GetBillableIdOk returns a tuple with the BillableId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillableId

`func (o *InvoiceLockResponse) SetBillableId(v string)`

SetBillableId sets BillableId field to given value.


### SetBillableIdNil

`func (o *InvoiceLockResponse) SetBillableIdNil(b bool)`

 SetBillableIdNil sets the value for BillableId to be an explicit nil

### UnsetBillableId
`func (o *InvoiceLockResponse) UnsetBillableId()`

UnsetBillableId ensures that no value is present for BillableId, not even an explicit nil
### GetCurrency

`func (o *InvoiceLockResponse) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *InvoiceLockResponse) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *InvoiceLockResponse) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetEntries

`func (o *InvoiceLockResponse) GetEntries() []ActiveTimersResponseTimersInner`

GetEntries returns the Entries field if non-nil, zero value otherwise.

### GetEntriesOk

`func (o *InvoiceLockResponse) GetEntriesOk() (*[]ActiveTimersResponseTimersInner, bool)`

GetEntriesOk returns a tuple with the Entries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntries

`func (o *InvoiceLockResponse) SetEntries(v []ActiveTimersResponseTimersInner)`

SetEntries sets Entries field to given value.


### GetEntryIds

`func (o *InvoiceLockResponse) GetEntryIds() []string`

GetEntryIds returns the EntryIds field if non-nil, zero value otherwise.

### GetEntryIdsOk

`func (o *InvoiceLockResponse) GetEntryIdsOk() (*[]string, bool)`

GetEntryIdsOk returns a tuple with the EntryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntryIds

`func (o *InvoiceLockResponse) SetEntryIds(v []string)`

SetEntryIds sets EntryIds field to given value.


### GetEvaluation

`func (o *InvoiceLockResponse) GetEvaluation() InvoiceLockResponseEvaluation`

GetEvaluation returns the Evaluation field if non-nil, zero value otherwise.

### GetEvaluationOk

`func (o *InvoiceLockResponse) GetEvaluationOk() (*InvoiceLockResponseEvaluation, bool)`

GetEvaluationOk returns a tuple with the Evaluation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvaluation

`func (o *InvoiceLockResponse) SetEvaluation(v InvoiceLockResponseEvaluation)`

SetEvaluation sets Evaluation field to given value.


### GetIdempotentReplay

`func (o *InvoiceLockResponse) GetIdempotentReplay() bool`

GetIdempotentReplay returns the IdempotentReplay field if non-nil, zero value otherwise.

### GetIdempotentReplayOk

`func (o *InvoiceLockResponse) GetIdempotentReplayOk() (*bool, bool)`

GetIdempotentReplayOk returns a tuple with the IdempotentReplay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdempotentReplay

`func (o *InvoiceLockResponse) SetIdempotentReplay(v bool)`

SetIdempotentReplay sets IdempotentReplay field to given value.


### GetInvoiceAmountMicros

`func (o *InvoiceLockResponse) GetInvoiceAmountMicros() int64`

GetInvoiceAmountMicros returns the InvoiceAmountMicros field if non-nil, zero value otherwise.

### GetInvoiceAmountMicrosOk

`func (o *InvoiceLockResponse) GetInvoiceAmountMicrosOk() (*int64, bool)`

GetInvoiceAmountMicrosOk returns a tuple with the InvoiceAmountMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvoiceAmountMicros

`func (o *InvoiceLockResponse) SetInvoiceAmountMicros(v int64)`

SetInvoiceAmountMicros sets InvoiceAmountMicros field to given value.


### GetLockIntentId

`func (o *InvoiceLockResponse) GetLockIntentId() string`

GetLockIntentId returns the LockIntentId field if non-nil, zero value otherwise.

### GetLockIntentIdOk

`func (o *InvoiceLockResponse) GetLockIntentIdOk() (*string, bool)`

GetLockIntentIdOk returns a tuple with the LockIntentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockIntentId

`func (o *InvoiceLockResponse) SetLockIntentId(v string)`

SetLockIntentId sets LockIntentId field to given value.


### GetLockedBillableRef

`func (o *InvoiceLockResponse) GetLockedBillableRef() string`

GetLockedBillableRef returns the LockedBillableRef field if non-nil, zero value otherwise.

### GetLockedBillableRefOk

`func (o *InvoiceLockResponse) GetLockedBillableRefOk() (*string, bool)`

GetLockedBillableRefOk returns a tuple with the LockedBillableRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockedBillableRef

`func (o *InvoiceLockResponse) SetLockedBillableRef(v string)`

SetLockedBillableRef sets LockedBillableRef field to given value.


### GetProjectId

`func (o *InvoiceLockResponse) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *InvoiceLockResponse) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *InvoiceLockResponse) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRoundedBillableSec

`func (o *InvoiceLockResponse) GetRoundedBillableSec() int32`

GetRoundedBillableSec returns the RoundedBillableSec field if non-nil, zero value otherwise.

### GetRoundedBillableSecOk

`func (o *InvoiceLockResponse) GetRoundedBillableSecOk() (*int32, bool)`

GetRoundedBillableSecOk returns a tuple with the RoundedBillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundedBillableSec

`func (o *InvoiceLockResponse) SetRoundedBillableSec(v int32)`

SetRoundedBillableSec sets RoundedBillableSec field to given value.


### GetSkippedAsUsage

`func (o *InvoiceLockResponse) GetSkippedAsUsage() []ActiveTimersResponseTimersInner`

GetSkippedAsUsage returns the SkippedAsUsage field if non-nil, zero value otherwise.

### GetSkippedAsUsageOk

`func (o *InvoiceLockResponse) GetSkippedAsUsageOk() (*[]ActiveTimersResponseTimersInner, bool)`

GetSkippedAsUsageOk returns a tuple with the SkippedAsUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkippedAsUsage

`func (o *InvoiceLockResponse) SetSkippedAsUsage(v []ActiveTimersResponseTimersInner)`

SetSkippedAsUsage sets SkippedAsUsage field to given value.

### HasSkippedAsUsage

`func (o *InvoiceLockResponse) HasSkippedAsUsage() bool`

HasSkippedAsUsage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


