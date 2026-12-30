# ClientPortalTimeResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BillingPeriod** | [**ClientPortalTimeResponseBillingPeriod**](ClientPortalTimeResponseBillingPeriod.md) |  |
**BillingSummary** | [**NullableClientPortalTimeResponseBillingSummary**](ClientPortalTimeResponseBillingSummary.md) |  |
**CompanyName** | **string** |  |
**Contract** | [**NullableClientPortalTimeResponseContract**](ClientPortalTimeResponseContract.md) |  |
**Currency** | **string** |  |
**Days** | [**[]ClientPortalTimeResponseDaysInner**](ClientPortalTimeResponseDaysInner.md) |  |
**HoursSplit** | Pointer to [**ClientPortalTimeResponseHoursSplit**](ClientPortalTimeResponseHoursSplit.md) |  | [optional]
**OrganizationId** | **string** |  |
**PeriodEndUtc** | **string** |  |
**PeriodStartUtc** | **string** |  |
**PlanName** | **string** |  |
**ProjectId** | **NullableString** |  |
**ProjectName** | **string** |  |
**Projects** | [**[]ClientPortalTimeResponseProjectsInner**](ClientPortalTimeResponseProjectsInner.md) |  |
**Settings** | [**ClientPortalTimeResponseSettings**](ClientPortalTimeResponseSettings.md) |  |
**Timezone** | **string** |  |
**TotalBillableSec** | **int32** |  |
**TotalEntries** | **int32** |  |
**TotalNonBillableSec** | **int32** |  |
**TotalTrackedSec** | **int32** |  |
**Usage** | [**ClientPortalTimeResponseUsage**](ClientPortalTimeResponseUsage.md) |  |

## Methods

### NewClientPortalTimeResponse

`func NewClientPortalTimeResponse(billingPeriod ClientPortalTimeResponseBillingPeriod, billingSummary NullableClientPortalTimeResponseBillingSummary, companyName string, contract NullableClientPortalTimeResponseContract, currency string, days []ClientPortalTimeResponseDaysInner, organizationId string, periodEndUtc string, periodStartUtc string, planName string, projectId NullableString, projectName string, projects []ClientPortalTimeResponseProjectsInner, settings ClientPortalTimeResponseSettings, timezone string, totalBillableSec int32, totalEntries int32, totalNonBillableSec int32, totalTrackedSec int32, usage ClientPortalTimeResponseUsage, ) *ClientPortalTimeResponse`

NewClientPortalTimeResponse instantiates a new ClientPortalTimeResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientPortalTimeResponseWithDefaults

`func NewClientPortalTimeResponseWithDefaults() *ClientPortalTimeResponse`

NewClientPortalTimeResponseWithDefaults instantiates a new ClientPortalTimeResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBillingPeriod

`func (o *ClientPortalTimeResponse) GetBillingPeriod() ClientPortalTimeResponseBillingPeriod`

GetBillingPeriod returns the BillingPeriod field if non-nil, zero value otherwise.

### GetBillingPeriodOk

`func (o *ClientPortalTimeResponse) GetBillingPeriodOk() (*ClientPortalTimeResponseBillingPeriod, bool)`

GetBillingPeriodOk returns a tuple with the BillingPeriod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillingPeriod

`func (o *ClientPortalTimeResponse) SetBillingPeriod(v ClientPortalTimeResponseBillingPeriod)`

SetBillingPeriod sets BillingPeriod field to given value.


### GetBillingSummary

`func (o *ClientPortalTimeResponse) GetBillingSummary() ClientPortalTimeResponseBillingSummary`

GetBillingSummary returns the BillingSummary field if non-nil, zero value otherwise.

### GetBillingSummaryOk

`func (o *ClientPortalTimeResponse) GetBillingSummaryOk() (*ClientPortalTimeResponseBillingSummary, bool)`

GetBillingSummaryOk returns a tuple with the BillingSummary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillingSummary

`func (o *ClientPortalTimeResponse) SetBillingSummary(v ClientPortalTimeResponseBillingSummary)`

SetBillingSummary sets BillingSummary field to given value.


### SetBillingSummaryNil

`func (o *ClientPortalTimeResponse) SetBillingSummaryNil(b bool)`

 SetBillingSummaryNil sets the value for BillingSummary to be an explicit nil

### UnsetBillingSummary
`func (o *ClientPortalTimeResponse) UnsetBillingSummary()`

UnsetBillingSummary ensures that no value is present for BillingSummary, not even an explicit nil
### GetCompanyName

`func (o *ClientPortalTimeResponse) GetCompanyName() string`

GetCompanyName returns the CompanyName field if non-nil, zero value otherwise.

### GetCompanyNameOk

`func (o *ClientPortalTimeResponse) GetCompanyNameOk() (*string, bool)`

GetCompanyNameOk returns a tuple with the CompanyName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompanyName

`func (o *ClientPortalTimeResponse) SetCompanyName(v string)`

SetCompanyName sets CompanyName field to given value.


### GetContract

`func (o *ClientPortalTimeResponse) GetContract() ClientPortalTimeResponseContract`

GetContract returns the Contract field if non-nil, zero value otherwise.

### GetContractOk

`func (o *ClientPortalTimeResponse) GetContractOk() (*ClientPortalTimeResponseContract, bool)`

GetContractOk returns a tuple with the Contract field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContract

`func (o *ClientPortalTimeResponse) SetContract(v ClientPortalTimeResponseContract)`

SetContract sets Contract field to given value.


### SetContractNil

`func (o *ClientPortalTimeResponse) SetContractNil(b bool)`

 SetContractNil sets the value for Contract to be an explicit nil

### UnsetContract
`func (o *ClientPortalTimeResponse) UnsetContract()`

UnsetContract ensures that no value is present for Contract, not even an explicit nil
### GetCurrency

`func (o *ClientPortalTimeResponse) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *ClientPortalTimeResponse) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *ClientPortalTimeResponse) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetDays

`func (o *ClientPortalTimeResponse) GetDays() []ClientPortalTimeResponseDaysInner`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *ClientPortalTimeResponse) GetDaysOk() (*[]ClientPortalTimeResponseDaysInner, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *ClientPortalTimeResponse) SetDays(v []ClientPortalTimeResponseDaysInner)`

SetDays sets Days field to given value.


### GetHoursSplit

`func (o *ClientPortalTimeResponse) GetHoursSplit() ClientPortalTimeResponseHoursSplit`

GetHoursSplit returns the HoursSplit field if non-nil, zero value otherwise.

### GetHoursSplitOk

`func (o *ClientPortalTimeResponse) GetHoursSplitOk() (*ClientPortalTimeResponseHoursSplit, bool)`

GetHoursSplitOk returns a tuple with the HoursSplit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHoursSplit

`func (o *ClientPortalTimeResponse) SetHoursSplit(v ClientPortalTimeResponseHoursSplit)`

SetHoursSplit sets HoursSplit field to given value.

### HasHoursSplit

`func (o *ClientPortalTimeResponse) HasHoursSplit() bool`

HasHoursSplit returns a boolean if a field has been set.

### GetOrganizationId

`func (o *ClientPortalTimeResponse) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ClientPortalTimeResponse) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ClientPortalTimeResponse) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetPeriodEndUtc

`func (o *ClientPortalTimeResponse) GetPeriodEndUtc() string`

GetPeriodEndUtc returns the PeriodEndUtc field if non-nil, zero value otherwise.

### GetPeriodEndUtcOk

`func (o *ClientPortalTimeResponse) GetPeriodEndUtcOk() (*string, bool)`

GetPeriodEndUtcOk returns a tuple with the PeriodEndUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriodEndUtc

`func (o *ClientPortalTimeResponse) SetPeriodEndUtc(v string)`

SetPeriodEndUtc sets PeriodEndUtc field to given value.


### GetPeriodStartUtc

`func (o *ClientPortalTimeResponse) GetPeriodStartUtc() string`

GetPeriodStartUtc returns the PeriodStartUtc field if non-nil, zero value otherwise.

### GetPeriodStartUtcOk

`func (o *ClientPortalTimeResponse) GetPeriodStartUtcOk() (*string, bool)`

GetPeriodStartUtcOk returns a tuple with the PeriodStartUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriodStartUtc

`func (o *ClientPortalTimeResponse) SetPeriodStartUtc(v string)`

SetPeriodStartUtc sets PeriodStartUtc field to given value.


### GetPlanName

`func (o *ClientPortalTimeResponse) GetPlanName() string`

GetPlanName returns the PlanName field if non-nil, zero value otherwise.

### GetPlanNameOk

`func (o *ClientPortalTimeResponse) GetPlanNameOk() (*string, bool)`

GetPlanNameOk returns a tuple with the PlanName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlanName

`func (o *ClientPortalTimeResponse) SetPlanName(v string)`

SetPlanName sets PlanName field to given value.


### GetProjectId

`func (o *ClientPortalTimeResponse) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClientPortalTimeResponse) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClientPortalTimeResponse) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *ClientPortalTimeResponse) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *ClientPortalTimeResponse) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetProjectName

`func (o *ClientPortalTimeResponse) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *ClientPortalTimeResponse) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *ClientPortalTimeResponse) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetProjects

`func (o *ClientPortalTimeResponse) GetProjects() []ClientPortalTimeResponseProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ClientPortalTimeResponse) GetProjectsOk() (*[]ClientPortalTimeResponseProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ClientPortalTimeResponse) SetProjects(v []ClientPortalTimeResponseProjectsInner)`

SetProjects sets Projects field to given value.


### GetSettings

`func (o *ClientPortalTimeResponse) GetSettings() ClientPortalTimeResponseSettings`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *ClientPortalTimeResponse) GetSettingsOk() (*ClientPortalTimeResponseSettings, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *ClientPortalTimeResponse) SetSettings(v ClientPortalTimeResponseSettings)`

SetSettings sets Settings field to given value.


### GetTimezone

`func (o *ClientPortalTimeResponse) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *ClientPortalTimeResponse) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *ClientPortalTimeResponse) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### GetTotalBillableSec

`func (o *ClientPortalTimeResponse) GetTotalBillableSec() int32`

GetTotalBillableSec returns the TotalBillableSec field if non-nil, zero value otherwise.

### GetTotalBillableSecOk

`func (o *ClientPortalTimeResponse) GetTotalBillableSecOk() (*int32, bool)`

GetTotalBillableSecOk returns a tuple with the TotalBillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalBillableSec

`func (o *ClientPortalTimeResponse) SetTotalBillableSec(v int32)`

SetTotalBillableSec sets TotalBillableSec field to given value.


### GetTotalEntries

`func (o *ClientPortalTimeResponse) GetTotalEntries() int32`

GetTotalEntries returns the TotalEntries field if non-nil, zero value otherwise.

### GetTotalEntriesOk

`func (o *ClientPortalTimeResponse) GetTotalEntriesOk() (*int32, bool)`

GetTotalEntriesOk returns a tuple with the TotalEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalEntries

`func (o *ClientPortalTimeResponse) SetTotalEntries(v int32)`

SetTotalEntries sets TotalEntries field to given value.


### GetTotalNonBillableSec

`func (o *ClientPortalTimeResponse) GetTotalNonBillableSec() int32`

GetTotalNonBillableSec returns the TotalNonBillableSec field if non-nil, zero value otherwise.

### GetTotalNonBillableSecOk

`func (o *ClientPortalTimeResponse) GetTotalNonBillableSecOk() (*int32, bool)`

GetTotalNonBillableSecOk returns a tuple with the TotalNonBillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalNonBillableSec

`func (o *ClientPortalTimeResponse) SetTotalNonBillableSec(v int32)`

SetTotalNonBillableSec sets TotalNonBillableSec field to given value.


### GetTotalTrackedSec

`func (o *ClientPortalTimeResponse) GetTotalTrackedSec() int32`

GetTotalTrackedSec returns the TotalTrackedSec field if non-nil, zero value otherwise.

### GetTotalTrackedSecOk

`func (o *ClientPortalTimeResponse) GetTotalTrackedSecOk() (*int32, bool)`

GetTotalTrackedSecOk returns a tuple with the TotalTrackedSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalTrackedSec

`func (o *ClientPortalTimeResponse) SetTotalTrackedSec(v int32)`

SetTotalTrackedSec sets TotalTrackedSec field to given value.


### GetUsage

`func (o *ClientPortalTimeResponse) GetUsage() ClientPortalTimeResponseUsage`

GetUsage returns the Usage field if non-nil, zero value otherwise.

### GetUsageOk

`func (o *ClientPortalTimeResponse) GetUsageOk() (*ClientPortalTimeResponseUsage, bool)`

GetUsageOk returns a tuple with the Usage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsage

`func (o *ClientPortalTimeResponse) SetUsage(v ClientPortalTimeResponseUsage)`

SetUsage sets Usage field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


