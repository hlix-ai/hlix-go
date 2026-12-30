# TimeReportResponseContractsByProjectValueContract

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentBilling** | Pointer to [**SingleProjectBillingContractResponseContractAgentBilling**](SingleProjectBillingContractResponseContractAgentBilling.md) |  | [optional]
**Currency** | **string** |  |
**EffectiveFromMs** | **int32** |  |
**EffectiveToMs** | **NullableInt32** |  |
**FixedFeeMicros** | **int64** |  |
**HourlyRateMicros** | **int64** |  |
**Id** | **string** |  |
**IncludedSeconds** | **int32** |  |
**Mode** | **string** |  |
**MonthlyCapSeconds** | **NullableInt32** |  |
**OverageRateMicros** | **int64** |  |
**ProjectId** | **string** |  |
**RateTiers** | Pointer to [**[]ClientPortalTimeResponseContractRateTiersInner**](ClientPortalTimeResponseContractRateTiersInner.md) |  | [optional]
**RolloverCapSeconds** | **NullableInt32** |  |
**RoundingDirection** | **string** |  |
**RoundingIncrementSec** | **int32** |  |
**Timezone** | **string** |  |

## Methods

### NewTimeReportResponseContractsByProjectValueContract

`func NewTimeReportResponseContractsByProjectValueContract(currency string, effectiveFromMs int32, effectiveToMs NullableInt32, fixedFeeMicros int64, hourlyRateMicros int64, id string, includedSeconds int32, mode string, monthlyCapSeconds NullableInt32, overageRateMicros int64, projectId string, rolloverCapSeconds NullableInt32, roundingDirection string, roundingIncrementSec int32, timezone string, ) *TimeReportResponseContractsByProjectValueContract`

NewTimeReportResponseContractsByProjectValueContract instantiates a new TimeReportResponseContractsByProjectValueContract object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTimeReportResponseContractsByProjectValueContractWithDefaults

`func NewTimeReportResponseContractsByProjectValueContractWithDefaults() *TimeReportResponseContractsByProjectValueContract`

NewTimeReportResponseContractsByProjectValueContractWithDefaults instantiates a new TimeReportResponseContractsByProjectValueContract object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentBilling

`func (o *TimeReportResponseContractsByProjectValueContract) GetAgentBilling() SingleProjectBillingContractResponseContractAgentBilling`

GetAgentBilling returns the AgentBilling field if non-nil, zero value otherwise.

### GetAgentBillingOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetAgentBillingOk() (*SingleProjectBillingContractResponseContractAgentBilling, bool)`

GetAgentBillingOk returns a tuple with the AgentBilling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentBilling

`func (o *TimeReportResponseContractsByProjectValueContract) SetAgentBilling(v SingleProjectBillingContractResponseContractAgentBilling)`

SetAgentBilling sets AgentBilling field to given value.

### HasAgentBilling

`func (o *TimeReportResponseContractsByProjectValueContract) HasAgentBilling() bool`

HasAgentBilling returns a boolean if a field has been set.

### GetCurrency

`func (o *TimeReportResponseContractsByProjectValueContract) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *TimeReportResponseContractsByProjectValueContract) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetEffectiveFromMs

`func (o *TimeReportResponseContractsByProjectValueContract) GetEffectiveFromMs() int32`

GetEffectiveFromMs returns the EffectiveFromMs field if non-nil, zero value otherwise.

### GetEffectiveFromMsOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetEffectiveFromMsOk() (*int32, bool)`

GetEffectiveFromMsOk returns a tuple with the EffectiveFromMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveFromMs

`func (o *TimeReportResponseContractsByProjectValueContract) SetEffectiveFromMs(v int32)`

SetEffectiveFromMs sets EffectiveFromMs field to given value.


### GetEffectiveToMs

`func (o *TimeReportResponseContractsByProjectValueContract) GetEffectiveToMs() int32`

GetEffectiveToMs returns the EffectiveToMs field if non-nil, zero value otherwise.

### GetEffectiveToMsOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetEffectiveToMsOk() (*int32, bool)`

GetEffectiveToMsOk returns a tuple with the EffectiveToMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveToMs

`func (o *TimeReportResponseContractsByProjectValueContract) SetEffectiveToMs(v int32)`

SetEffectiveToMs sets EffectiveToMs field to given value.


### SetEffectiveToMsNil

`func (o *TimeReportResponseContractsByProjectValueContract) SetEffectiveToMsNil(b bool)`

 SetEffectiveToMsNil sets the value for EffectiveToMs to be an explicit nil

### UnsetEffectiveToMs
`func (o *TimeReportResponseContractsByProjectValueContract) UnsetEffectiveToMs()`

UnsetEffectiveToMs ensures that no value is present for EffectiveToMs, not even an explicit nil
### GetFixedFeeMicros

`func (o *TimeReportResponseContractsByProjectValueContract) GetFixedFeeMicros() int64`

GetFixedFeeMicros returns the FixedFeeMicros field if non-nil, zero value otherwise.

### GetFixedFeeMicrosOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetFixedFeeMicrosOk() (*int64, bool)`

GetFixedFeeMicrosOk returns a tuple with the FixedFeeMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedFeeMicros

`func (o *TimeReportResponseContractsByProjectValueContract) SetFixedFeeMicros(v int64)`

SetFixedFeeMicros sets FixedFeeMicros field to given value.


### GetHourlyRateMicros

`func (o *TimeReportResponseContractsByProjectValueContract) GetHourlyRateMicros() int64`

GetHourlyRateMicros returns the HourlyRateMicros field if non-nil, zero value otherwise.

### GetHourlyRateMicrosOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetHourlyRateMicrosOk() (*int64, bool)`

GetHourlyRateMicrosOk returns a tuple with the HourlyRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHourlyRateMicros

`func (o *TimeReportResponseContractsByProjectValueContract) SetHourlyRateMicros(v int64)`

SetHourlyRateMicros sets HourlyRateMicros field to given value.


### GetId

`func (o *TimeReportResponseContractsByProjectValueContract) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *TimeReportResponseContractsByProjectValueContract) SetId(v string)`

SetId sets Id field to given value.


### GetIncludedSeconds

`func (o *TimeReportResponseContractsByProjectValueContract) GetIncludedSeconds() int32`

GetIncludedSeconds returns the IncludedSeconds field if non-nil, zero value otherwise.

### GetIncludedSecondsOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetIncludedSecondsOk() (*int32, bool)`

GetIncludedSecondsOk returns a tuple with the IncludedSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSeconds

`func (o *TimeReportResponseContractsByProjectValueContract) SetIncludedSeconds(v int32)`

SetIncludedSeconds sets IncludedSeconds field to given value.


### GetMode

`func (o *TimeReportResponseContractsByProjectValueContract) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *TimeReportResponseContractsByProjectValueContract) SetMode(v string)`

SetMode sets Mode field to given value.


### GetMonthlyCapSeconds

`func (o *TimeReportResponseContractsByProjectValueContract) GetMonthlyCapSeconds() int32`

GetMonthlyCapSeconds returns the MonthlyCapSeconds field if non-nil, zero value otherwise.

### GetMonthlyCapSecondsOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetMonthlyCapSecondsOk() (*int32, bool)`

GetMonthlyCapSecondsOk returns a tuple with the MonthlyCapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyCapSeconds

`func (o *TimeReportResponseContractsByProjectValueContract) SetMonthlyCapSeconds(v int32)`

SetMonthlyCapSeconds sets MonthlyCapSeconds field to given value.


### SetMonthlyCapSecondsNil

`func (o *TimeReportResponseContractsByProjectValueContract) SetMonthlyCapSecondsNil(b bool)`

 SetMonthlyCapSecondsNil sets the value for MonthlyCapSeconds to be an explicit nil

### UnsetMonthlyCapSeconds
`func (o *TimeReportResponseContractsByProjectValueContract) UnsetMonthlyCapSeconds()`

UnsetMonthlyCapSeconds ensures that no value is present for MonthlyCapSeconds, not even an explicit nil
### GetOverageRateMicros

`func (o *TimeReportResponseContractsByProjectValueContract) GetOverageRateMicros() int64`

GetOverageRateMicros returns the OverageRateMicros field if non-nil, zero value otherwise.

### GetOverageRateMicrosOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetOverageRateMicrosOk() (*int64, bool)`

GetOverageRateMicrosOk returns a tuple with the OverageRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverageRateMicros

`func (o *TimeReportResponseContractsByProjectValueContract) SetOverageRateMicros(v int64)`

SetOverageRateMicros sets OverageRateMicros field to given value.


### GetProjectId

`func (o *TimeReportResponseContractsByProjectValueContract) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *TimeReportResponseContractsByProjectValueContract) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRateTiers

`func (o *TimeReportResponseContractsByProjectValueContract) GetRateTiers() []ClientPortalTimeResponseContractRateTiersInner`

GetRateTiers returns the RateTiers field if non-nil, zero value otherwise.

### GetRateTiersOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetRateTiersOk() (*[]ClientPortalTimeResponseContractRateTiersInner, bool)`

GetRateTiersOk returns a tuple with the RateTiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateTiers

`func (o *TimeReportResponseContractsByProjectValueContract) SetRateTiers(v []ClientPortalTimeResponseContractRateTiersInner)`

SetRateTiers sets RateTiers field to given value.

### HasRateTiers

`func (o *TimeReportResponseContractsByProjectValueContract) HasRateTiers() bool`

HasRateTiers returns a boolean if a field has been set.

### GetRolloverCapSeconds

`func (o *TimeReportResponseContractsByProjectValueContract) GetRolloverCapSeconds() int32`

GetRolloverCapSeconds returns the RolloverCapSeconds field if non-nil, zero value otherwise.

### GetRolloverCapSecondsOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetRolloverCapSecondsOk() (*int32, bool)`

GetRolloverCapSecondsOk returns a tuple with the RolloverCapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloverCapSeconds

`func (o *TimeReportResponseContractsByProjectValueContract) SetRolloverCapSeconds(v int32)`

SetRolloverCapSeconds sets RolloverCapSeconds field to given value.


### SetRolloverCapSecondsNil

`func (o *TimeReportResponseContractsByProjectValueContract) SetRolloverCapSecondsNil(b bool)`

 SetRolloverCapSecondsNil sets the value for RolloverCapSeconds to be an explicit nil

### UnsetRolloverCapSeconds
`func (o *TimeReportResponseContractsByProjectValueContract) UnsetRolloverCapSeconds()`

UnsetRolloverCapSeconds ensures that no value is present for RolloverCapSeconds, not even an explicit nil
### GetRoundingDirection

`func (o *TimeReportResponseContractsByProjectValueContract) GetRoundingDirection() string`

GetRoundingDirection returns the RoundingDirection field if non-nil, zero value otherwise.

### GetRoundingDirectionOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetRoundingDirectionOk() (*string, bool)`

GetRoundingDirectionOk returns a tuple with the RoundingDirection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundingDirection

`func (o *TimeReportResponseContractsByProjectValueContract) SetRoundingDirection(v string)`

SetRoundingDirection sets RoundingDirection field to given value.


### GetRoundingIncrementSec

`func (o *TimeReportResponseContractsByProjectValueContract) GetRoundingIncrementSec() int32`

GetRoundingIncrementSec returns the RoundingIncrementSec field if non-nil, zero value otherwise.

### GetRoundingIncrementSecOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetRoundingIncrementSecOk() (*int32, bool)`

GetRoundingIncrementSecOk returns a tuple with the RoundingIncrementSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundingIncrementSec

`func (o *TimeReportResponseContractsByProjectValueContract) SetRoundingIncrementSec(v int32)`

SetRoundingIncrementSec sets RoundingIncrementSec field to given value.


### GetTimezone

`func (o *TimeReportResponseContractsByProjectValueContract) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *TimeReportResponseContractsByProjectValueContract) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *TimeReportResponseContractsByProjectValueContract) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


