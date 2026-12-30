# TimeReportResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActiveTimers** | [**[]TimeReportResponseActiveTimersInner**](TimeReportResponseActiveTimersInner.md) |  |
**Buckets** | [**[]TimeReportResponseBucketsInner**](TimeReportResponseBucketsInner.md) |  |
**ContractsByProject** | [**map[string]TimeReportResponseContractsByProjectValue**](TimeReportResponseContractsByProjectValue.md) |  |
**Currency** | **string** |  |
**Granularity** | **string** |  |
**GroupBy** | **string** |  |
**LockableEntryIdsByProject** | **map[string][]string** |  |
**Matrix** | [**[]TimeReportResponseMatrixInner**](TimeReportResponseMatrixInner.md) |  |
**OrganizationId** | **string** |  |
**PaidHours** | [**TimeReportResponsePaidHours**](TimeReportResponsePaidHours.md) |  |
**PeriodEndUtc** | **string** |  |
**PeriodStartUtc** | **string** |  |
**PersonalAgentSeconds** | Pointer to **int32** |  | [optional]
**ReadyToInvoiceMicros** | **int64** |  |
**Rows** | [**[]TimeReportResponseRowsInner**](TimeReportResponseRowsInner.md) |  |
**TotalAmountMicros** | **int64** |  |
**TotalBillableSec** | **int32** |  |
**TotalDrafts** | **int32** |  |
**TotalEntries** | **int32** |  |
**TotalNonBillableSec** | **int32** |  |

## Methods

### NewTimeReportResponse

`func NewTimeReportResponse(activeTimers []TimeReportResponseActiveTimersInner, buckets []TimeReportResponseBucketsInner, contractsByProject map[string]TimeReportResponseContractsByProjectValue, currency string, granularity string, groupBy string, lockableEntryIdsByProject map[string][]string, matrix []TimeReportResponseMatrixInner, organizationId string, paidHours TimeReportResponsePaidHours, periodEndUtc string, periodStartUtc string, readyToInvoiceMicros int64, rows []TimeReportResponseRowsInner, totalAmountMicros int64, totalBillableSec int32, totalDrafts int32, totalEntries int32, totalNonBillableSec int32, ) *TimeReportResponse`

NewTimeReportResponse instantiates a new TimeReportResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTimeReportResponseWithDefaults

`func NewTimeReportResponseWithDefaults() *TimeReportResponse`

NewTimeReportResponseWithDefaults instantiates a new TimeReportResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActiveTimers

`func (o *TimeReportResponse) GetActiveTimers() []TimeReportResponseActiveTimersInner`

GetActiveTimers returns the ActiveTimers field if non-nil, zero value otherwise.

### GetActiveTimersOk

`func (o *TimeReportResponse) GetActiveTimersOk() (*[]TimeReportResponseActiveTimersInner, bool)`

GetActiveTimersOk returns a tuple with the ActiveTimers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActiveTimers

`func (o *TimeReportResponse) SetActiveTimers(v []TimeReportResponseActiveTimersInner)`

SetActiveTimers sets ActiveTimers field to given value.


### GetBuckets

`func (o *TimeReportResponse) GetBuckets() []TimeReportResponseBucketsInner`

GetBuckets returns the Buckets field if non-nil, zero value otherwise.

### GetBucketsOk

`func (o *TimeReportResponse) GetBucketsOk() (*[]TimeReportResponseBucketsInner, bool)`

GetBucketsOk returns a tuple with the Buckets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuckets

`func (o *TimeReportResponse) SetBuckets(v []TimeReportResponseBucketsInner)`

SetBuckets sets Buckets field to given value.


### GetContractsByProject

`func (o *TimeReportResponse) GetContractsByProject() map[string]TimeReportResponseContractsByProjectValue`

GetContractsByProject returns the ContractsByProject field if non-nil, zero value otherwise.

### GetContractsByProjectOk

`func (o *TimeReportResponse) GetContractsByProjectOk() (*map[string]TimeReportResponseContractsByProjectValue, bool)`

GetContractsByProjectOk returns a tuple with the ContractsByProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractsByProject

`func (o *TimeReportResponse) SetContractsByProject(v map[string]TimeReportResponseContractsByProjectValue)`

SetContractsByProject sets ContractsByProject field to given value.


### GetCurrency

`func (o *TimeReportResponse) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *TimeReportResponse) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *TimeReportResponse) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetGranularity

`func (o *TimeReportResponse) GetGranularity() string`

GetGranularity returns the Granularity field if non-nil, zero value otherwise.

### GetGranularityOk

`func (o *TimeReportResponse) GetGranularityOk() (*string, bool)`

GetGranularityOk returns a tuple with the Granularity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularity

`func (o *TimeReportResponse) SetGranularity(v string)`

SetGranularity sets Granularity field to given value.


### GetGroupBy

`func (o *TimeReportResponse) GetGroupBy() string`

GetGroupBy returns the GroupBy field if non-nil, zero value otherwise.

### GetGroupByOk

`func (o *TimeReportResponse) GetGroupByOk() (*string, bool)`

GetGroupByOk returns a tuple with the GroupBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupBy

`func (o *TimeReportResponse) SetGroupBy(v string)`

SetGroupBy sets GroupBy field to given value.


### GetLockableEntryIdsByProject

`func (o *TimeReportResponse) GetLockableEntryIdsByProject() map[string][]string`

GetLockableEntryIdsByProject returns the LockableEntryIdsByProject field if non-nil, zero value otherwise.

### GetLockableEntryIdsByProjectOk

`func (o *TimeReportResponse) GetLockableEntryIdsByProjectOk() (*map[string][]string, bool)`

GetLockableEntryIdsByProjectOk returns a tuple with the LockableEntryIdsByProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockableEntryIdsByProject

`func (o *TimeReportResponse) SetLockableEntryIdsByProject(v map[string][]string)`

SetLockableEntryIdsByProject sets LockableEntryIdsByProject field to given value.


### GetMatrix

`func (o *TimeReportResponse) GetMatrix() []TimeReportResponseMatrixInner`

GetMatrix returns the Matrix field if non-nil, zero value otherwise.

### GetMatrixOk

`func (o *TimeReportResponse) GetMatrixOk() (*[]TimeReportResponseMatrixInner, bool)`

GetMatrixOk returns a tuple with the Matrix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatrix

`func (o *TimeReportResponse) SetMatrix(v []TimeReportResponseMatrixInner)`

SetMatrix sets Matrix field to given value.


### GetOrganizationId

`func (o *TimeReportResponse) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *TimeReportResponse) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *TimeReportResponse) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetPaidHours

`func (o *TimeReportResponse) GetPaidHours() TimeReportResponsePaidHours`

GetPaidHours returns the PaidHours field if non-nil, zero value otherwise.

### GetPaidHoursOk

`func (o *TimeReportResponse) GetPaidHoursOk() (*TimeReportResponsePaidHours, bool)`

GetPaidHoursOk returns a tuple with the PaidHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaidHours

`func (o *TimeReportResponse) SetPaidHours(v TimeReportResponsePaidHours)`

SetPaidHours sets PaidHours field to given value.


### GetPeriodEndUtc

`func (o *TimeReportResponse) GetPeriodEndUtc() string`

GetPeriodEndUtc returns the PeriodEndUtc field if non-nil, zero value otherwise.

### GetPeriodEndUtcOk

`func (o *TimeReportResponse) GetPeriodEndUtcOk() (*string, bool)`

GetPeriodEndUtcOk returns a tuple with the PeriodEndUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriodEndUtc

`func (o *TimeReportResponse) SetPeriodEndUtc(v string)`

SetPeriodEndUtc sets PeriodEndUtc field to given value.


### GetPeriodStartUtc

`func (o *TimeReportResponse) GetPeriodStartUtc() string`

GetPeriodStartUtc returns the PeriodStartUtc field if non-nil, zero value otherwise.

### GetPeriodStartUtcOk

`func (o *TimeReportResponse) GetPeriodStartUtcOk() (*string, bool)`

GetPeriodStartUtcOk returns a tuple with the PeriodStartUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriodStartUtc

`func (o *TimeReportResponse) SetPeriodStartUtc(v string)`

SetPeriodStartUtc sets PeriodStartUtc field to given value.


### GetPersonalAgentSeconds

`func (o *TimeReportResponse) GetPersonalAgentSeconds() int32`

GetPersonalAgentSeconds returns the PersonalAgentSeconds field if non-nil, zero value otherwise.

### GetPersonalAgentSecondsOk

`func (o *TimeReportResponse) GetPersonalAgentSecondsOk() (*int32, bool)`

GetPersonalAgentSecondsOk returns a tuple with the PersonalAgentSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAgentSeconds

`func (o *TimeReportResponse) SetPersonalAgentSeconds(v int32)`

SetPersonalAgentSeconds sets PersonalAgentSeconds field to given value.

### HasPersonalAgentSeconds

`func (o *TimeReportResponse) HasPersonalAgentSeconds() bool`

HasPersonalAgentSeconds returns a boolean if a field has been set.

### GetReadyToInvoiceMicros

`func (o *TimeReportResponse) GetReadyToInvoiceMicros() int64`

GetReadyToInvoiceMicros returns the ReadyToInvoiceMicros field if non-nil, zero value otherwise.

### GetReadyToInvoiceMicrosOk

`func (o *TimeReportResponse) GetReadyToInvoiceMicrosOk() (*int64, bool)`

GetReadyToInvoiceMicrosOk returns a tuple with the ReadyToInvoiceMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadyToInvoiceMicros

`func (o *TimeReportResponse) SetReadyToInvoiceMicros(v int64)`

SetReadyToInvoiceMicros sets ReadyToInvoiceMicros field to given value.


### GetRows

`func (o *TimeReportResponse) GetRows() []TimeReportResponseRowsInner`

GetRows returns the Rows field if non-nil, zero value otherwise.

### GetRowsOk

`func (o *TimeReportResponse) GetRowsOk() (*[]TimeReportResponseRowsInner, bool)`

GetRowsOk returns a tuple with the Rows field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRows

`func (o *TimeReportResponse) SetRows(v []TimeReportResponseRowsInner)`

SetRows sets Rows field to given value.


### GetTotalAmountMicros

`func (o *TimeReportResponse) GetTotalAmountMicros() int64`

GetTotalAmountMicros returns the TotalAmountMicros field if non-nil, zero value otherwise.

### GetTotalAmountMicrosOk

`func (o *TimeReportResponse) GetTotalAmountMicrosOk() (*int64, bool)`

GetTotalAmountMicrosOk returns a tuple with the TotalAmountMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalAmountMicros

`func (o *TimeReportResponse) SetTotalAmountMicros(v int64)`

SetTotalAmountMicros sets TotalAmountMicros field to given value.


### GetTotalBillableSec

`func (o *TimeReportResponse) GetTotalBillableSec() int32`

GetTotalBillableSec returns the TotalBillableSec field if non-nil, zero value otherwise.

### GetTotalBillableSecOk

`func (o *TimeReportResponse) GetTotalBillableSecOk() (*int32, bool)`

GetTotalBillableSecOk returns a tuple with the TotalBillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalBillableSec

`func (o *TimeReportResponse) SetTotalBillableSec(v int32)`

SetTotalBillableSec sets TotalBillableSec field to given value.


### GetTotalDrafts

`func (o *TimeReportResponse) GetTotalDrafts() int32`

GetTotalDrafts returns the TotalDrafts field if non-nil, zero value otherwise.

### GetTotalDraftsOk

`func (o *TimeReportResponse) GetTotalDraftsOk() (*int32, bool)`

GetTotalDraftsOk returns a tuple with the TotalDrafts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDrafts

`func (o *TimeReportResponse) SetTotalDrafts(v int32)`

SetTotalDrafts sets TotalDrafts field to given value.


### GetTotalEntries

`func (o *TimeReportResponse) GetTotalEntries() int32`

GetTotalEntries returns the TotalEntries field if non-nil, zero value otherwise.

### GetTotalEntriesOk

`func (o *TimeReportResponse) GetTotalEntriesOk() (*int32, bool)`

GetTotalEntriesOk returns a tuple with the TotalEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalEntries

`func (o *TimeReportResponse) SetTotalEntries(v int32)`

SetTotalEntries sets TotalEntries field to given value.


### GetTotalNonBillableSec

`func (o *TimeReportResponse) GetTotalNonBillableSec() int32`

GetTotalNonBillableSec returns the TotalNonBillableSec field if non-nil, zero value otherwise.

### GetTotalNonBillableSecOk

`func (o *TimeReportResponse) GetTotalNonBillableSecOk() (*int32, bool)`

GetTotalNonBillableSecOk returns a tuple with the TotalNonBillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalNonBillableSec

`func (o *TimeReportResponse) SetTotalNonBillableSec(v int32)`

SetTotalNonBillableSec sets TotalNonBillableSec field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


