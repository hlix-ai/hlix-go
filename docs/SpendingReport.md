# SpendingReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ByDay** | [**[]SpendingReportByDayInner**](SpendingReportByDayInner.md) |  |
**ByProject** | [**[]SpendingReportByProjectInner**](SpendingReportByProjectInner.md) |  |
**Credit** | [**NullableSpendingReportCredit**](SpendingReportCredit.md) |  |
**GeneratedAt** | **string** |  |
**Period** | [**AgencyBillingReportPeriod**](AgencyBillingReportPeriod.md) |  |
**ProjectId** | **NullableString** |  |
**Totals** | [**SpendingReportTotals**](SpendingReportTotals.md) |  |

## Methods

### NewSpendingReport

`func NewSpendingReport(byDay []SpendingReportByDayInner, byProject []SpendingReportByProjectInner, credit NullableSpendingReportCredit, generatedAt string, period AgencyBillingReportPeriod, projectId NullableString, totals SpendingReportTotals, ) *SpendingReport`

NewSpendingReport instantiates a new SpendingReport object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewSpendingReportWithDefaults

`func NewSpendingReportWithDefaults() *SpendingReport`

NewSpendingReportWithDefaults instantiates a new SpendingReport object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetByDay

`func (o *SpendingReport) GetByDay() []SpendingReportByDayInner`

GetByDay returns the ByDay field if non-nil, zero value otherwise.

### GetByDayOk

`func (o *SpendingReport) GetByDayOk() (*[]SpendingReportByDayInner, bool)`

GetByDayOk returns a tuple with the ByDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByDay

`func (o *SpendingReport) SetByDay(v []SpendingReportByDayInner)`

SetByDay sets ByDay field to given value.


### GetByProject

`func (o *SpendingReport) GetByProject() []SpendingReportByProjectInner`

GetByProject returns the ByProject field if non-nil, zero value otherwise.

### GetByProjectOk

`func (o *SpendingReport) GetByProjectOk() (*[]SpendingReportByProjectInner, bool)`

GetByProjectOk returns a tuple with the ByProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByProject

`func (o *SpendingReport) SetByProject(v []SpendingReportByProjectInner)`

SetByProject sets ByProject field to given value.


### GetCredit

`func (o *SpendingReport) GetCredit() SpendingReportCredit`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *SpendingReport) GetCreditOk() (*SpendingReportCredit, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *SpendingReport) SetCredit(v SpendingReportCredit)`

SetCredit sets Credit field to given value.


### SetCreditNil

`func (o *SpendingReport) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *SpendingReport) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetGeneratedAt

`func (o *SpendingReport) GetGeneratedAt() string`

GetGeneratedAt returns the GeneratedAt field if non-nil, zero value otherwise.

### GetGeneratedAtOk

`func (o *SpendingReport) GetGeneratedAtOk() (*string, bool)`

GetGeneratedAtOk returns a tuple with the GeneratedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneratedAt

`func (o *SpendingReport) SetGeneratedAt(v string)`

SetGeneratedAt sets GeneratedAt field to given value.


### GetPeriod

`func (o *SpendingReport) GetPeriod() AgencyBillingReportPeriod`

GetPeriod returns the Period field if non-nil, zero value otherwise.

### GetPeriodOk

`func (o *SpendingReport) GetPeriodOk() (*AgencyBillingReportPeriod, bool)`

GetPeriodOk returns a tuple with the Period field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriod

`func (o *SpendingReport) SetPeriod(v AgencyBillingReportPeriod)`

SetPeriod sets Period field to given value.


### GetProjectId

`func (o *SpendingReport) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *SpendingReport) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *SpendingReport) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *SpendingReport) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *SpendingReport) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetTotals

`func (o *SpendingReport) GetTotals() SpendingReportTotals`

GetTotals returns the Totals field if non-nil, zero value otherwise.

### GetTotalsOk

`func (o *SpendingReport) GetTotalsOk() (*SpendingReportTotals, bool)`

GetTotalsOk returns a tuple with the Totals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotals

`func (o *SpendingReport) SetTotals(v SpendingReportTotals)`

SetTotals sets Totals field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


