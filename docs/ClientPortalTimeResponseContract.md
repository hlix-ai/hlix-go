# ClientPortalTimeResponseContract

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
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

### NewClientPortalTimeResponseContract

`func NewClientPortalTimeResponseContract(currency string, effectiveFromMs int32, effectiveToMs NullableInt32, fixedFeeMicros int64, hourlyRateMicros int64, id string, includedSeconds int32, mode string, monthlyCapSeconds NullableInt32, overageRateMicros int64, projectId string, rolloverCapSeconds NullableInt32, roundingDirection string, roundingIncrementSec int32, timezone string, ) *ClientPortalTimeResponseContract`

NewClientPortalTimeResponseContract instantiates a new ClientPortalTimeResponseContract object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientPortalTimeResponseContractWithDefaults

`func NewClientPortalTimeResponseContractWithDefaults() *ClientPortalTimeResponseContract`

NewClientPortalTimeResponseContractWithDefaults instantiates a new ClientPortalTimeResponseContract object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCurrency

`func (o *ClientPortalTimeResponseContract) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *ClientPortalTimeResponseContract) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *ClientPortalTimeResponseContract) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetEffectiveFromMs

`func (o *ClientPortalTimeResponseContract) GetEffectiveFromMs() int32`

GetEffectiveFromMs returns the EffectiveFromMs field if non-nil, zero value otherwise.

### GetEffectiveFromMsOk

`func (o *ClientPortalTimeResponseContract) GetEffectiveFromMsOk() (*int32, bool)`

GetEffectiveFromMsOk returns a tuple with the EffectiveFromMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveFromMs

`func (o *ClientPortalTimeResponseContract) SetEffectiveFromMs(v int32)`

SetEffectiveFromMs sets EffectiveFromMs field to given value.


### GetEffectiveToMs

`func (o *ClientPortalTimeResponseContract) GetEffectiveToMs() int32`

GetEffectiveToMs returns the EffectiveToMs field if non-nil, zero value otherwise.

### GetEffectiveToMsOk

`func (o *ClientPortalTimeResponseContract) GetEffectiveToMsOk() (*int32, bool)`

GetEffectiveToMsOk returns a tuple with the EffectiveToMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveToMs

`func (o *ClientPortalTimeResponseContract) SetEffectiveToMs(v int32)`

SetEffectiveToMs sets EffectiveToMs field to given value.


### SetEffectiveToMsNil

`func (o *ClientPortalTimeResponseContract) SetEffectiveToMsNil(b bool)`

 SetEffectiveToMsNil sets the value for EffectiveToMs to be an explicit nil

### UnsetEffectiveToMs
`func (o *ClientPortalTimeResponseContract) UnsetEffectiveToMs()`

UnsetEffectiveToMs ensures that no value is present for EffectiveToMs, not even an explicit nil
### GetFixedFeeMicros

`func (o *ClientPortalTimeResponseContract) GetFixedFeeMicros() int64`

GetFixedFeeMicros returns the FixedFeeMicros field if non-nil, zero value otherwise.

### GetFixedFeeMicrosOk

`func (o *ClientPortalTimeResponseContract) GetFixedFeeMicrosOk() (*int64, bool)`

GetFixedFeeMicrosOk returns a tuple with the FixedFeeMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedFeeMicros

`func (o *ClientPortalTimeResponseContract) SetFixedFeeMicros(v int64)`

SetFixedFeeMicros sets FixedFeeMicros field to given value.


### GetHourlyRateMicros

`func (o *ClientPortalTimeResponseContract) GetHourlyRateMicros() int64`

GetHourlyRateMicros returns the HourlyRateMicros field if non-nil, zero value otherwise.

### GetHourlyRateMicrosOk

`func (o *ClientPortalTimeResponseContract) GetHourlyRateMicrosOk() (*int64, bool)`

GetHourlyRateMicrosOk returns a tuple with the HourlyRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHourlyRateMicros

`func (o *ClientPortalTimeResponseContract) SetHourlyRateMicros(v int64)`

SetHourlyRateMicros sets HourlyRateMicros field to given value.


### GetId

`func (o *ClientPortalTimeResponseContract) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClientPortalTimeResponseContract) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClientPortalTimeResponseContract) SetId(v string)`

SetId sets Id field to given value.


### GetIncludedSeconds

`func (o *ClientPortalTimeResponseContract) GetIncludedSeconds() int32`

GetIncludedSeconds returns the IncludedSeconds field if non-nil, zero value otherwise.

### GetIncludedSecondsOk

`func (o *ClientPortalTimeResponseContract) GetIncludedSecondsOk() (*int32, bool)`

GetIncludedSecondsOk returns a tuple with the IncludedSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSeconds

`func (o *ClientPortalTimeResponseContract) SetIncludedSeconds(v int32)`

SetIncludedSeconds sets IncludedSeconds field to given value.


### GetMode

`func (o *ClientPortalTimeResponseContract) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *ClientPortalTimeResponseContract) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *ClientPortalTimeResponseContract) SetMode(v string)`

SetMode sets Mode field to given value.


### GetMonthlyCapSeconds

`func (o *ClientPortalTimeResponseContract) GetMonthlyCapSeconds() int32`

GetMonthlyCapSeconds returns the MonthlyCapSeconds field if non-nil, zero value otherwise.

### GetMonthlyCapSecondsOk

`func (o *ClientPortalTimeResponseContract) GetMonthlyCapSecondsOk() (*int32, bool)`

GetMonthlyCapSecondsOk returns a tuple with the MonthlyCapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyCapSeconds

`func (o *ClientPortalTimeResponseContract) SetMonthlyCapSeconds(v int32)`

SetMonthlyCapSeconds sets MonthlyCapSeconds field to given value.


### SetMonthlyCapSecondsNil

`func (o *ClientPortalTimeResponseContract) SetMonthlyCapSecondsNil(b bool)`

 SetMonthlyCapSecondsNil sets the value for MonthlyCapSeconds to be an explicit nil

### UnsetMonthlyCapSeconds
`func (o *ClientPortalTimeResponseContract) UnsetMonthlyCapSeconds()`

UnsetMonthlyCapSeconds ensures that no value is present for MonthlyCapSeconds, not even an explicit nil
### GetOverageRateMicros

`func (o *ClientPortalTimeResponseContract) GetOverageRateMicros() int64`

GetOverageRateMicros returns the OverageRateMicros field if non-nil, zero value otherwise.

### GetOverageRateMicrosOk

`func (o *ClientPortalTimeResponseContract) GetOverageRateMicrosOk() (*int64, bool)`

GetOverageRateMicrosOk returns a tuple with the OverageRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverageRateMicros

`func (o *ClientPortalTimeResponseContract) SetOverageRateMicros(v int64)`

SetOverageRateMicros sets OverageRateMicros field to given value.


### GetProjectId

`func (o *ClientPortalTimeResponseContract) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClientPortalTimeResponseContract) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClientPortalTimeResponseContract) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRateTiers

`func (o *ClientPortalTimeResponseContract) GetRateTiers() []ClientPortalTimeResponseContractRateTiersInner`

GetRateTiers returns the RateTiers field if non-nil, zero value otherwise.

### GetRateTiersOk

`func (o *ClientPortalTimeResponseContract) GetRateTiersOk() (*[]ClientPortalTimeResponseContractRateTiersInner, bool)`

GetRateTiersOk returns a tuple with the RateTiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateTiers

`func (o *ClientPortalTimeResponseContract) SetRateTiers(v []ClientPortalTimeResponseContractRateTiersInner)`

SetRateTiers sets RateTiers field to given value.

### HasRateTiers

`func (o *ClientPortalTimeResponseContract) HasRateTiers() bool`

HasRateTiers returns a boolean if a field has been set.

### GetRolloverCapSeconds

`func (o *ClientPortalTimeResponseContract) GetRolloverCapSeconds() int32`

GetRolloverCapSeconds returns the RolloverCapSeconds field if non-nil, zero value otherwise.

### GetRolloverCapSecondsOk

`func (o *ClientPortalTimeResponseContract) GetRolloverCapSecondsOk() (*int32, bool)`

GetRolloverCapSecondsOk returns a tuple with the RolloverCapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloverCapSeconds

`func (o *ClientPortalTimeResponseContract) SetRolloverCapSeconds(v int32)`

SetRolloverCapSeconds sets RolloverCapSeconds field to given value.


### SetRolloverCapSecondsNil

`func (o *ClientPortalTimeResponseContract) SetRolloverCapSecondsNil(b bool)`

 SetRolloverCapSecondsNil sets the value for RolloverCapSeconds to be an explicit nil

### UnsetRolloverCapSeconds
`func (o *ClientPortalTimeResponseContract) UnsetRolloverCapSeconds()`

UnsetRolloverCapSeconds ensures that no value is present for RolloverCapSeconds, not even an explicit nil
### GetRoundingDirection

`func (o *ClientPortalTimeResponseContract) GetRoundingDirection() string`

GetRoundingDirection returns the RoundingDirection field if non-nil, zero value otherwise.

### GetRoundingDirectionOk

`func (o *ClientPortalTimeResponseContract) GetRoundingDirectionOk() (*string, bool)`

GetRoundingDirectionOk returns a tuple with the RoundingDirection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundingDirection

`func (o *ClientPortalTimeResponseContract) SetRoundingDirection(v string)`

SetRoundingDirection sets RoundingDirection field to given value.


### GetRoundingIncrementSec

`func (o *ClientPortalTimeResponseContract) GetRoundingIncrementSec() int32`

GetRoundingIncrementSec returns the RoundingIncrementSec field if non-nil, zero value otherwise.

### GetRoundingIncrementSecOk

`func (o *ClientPortalTimeResponseContract) GetRoundingIncrementSecOk() (*int32, bool)`

GetRoundingIncrementSecOk returns a tuple with the RoundingIncrementSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundingIncrementSec

`func (o *ClientPortalTimeResponseContract) SetRoundingIncrementSec(v int32)`

SetRoundingIncrementSec sets RoundingIncrementSec field to given value.


### GetTimezone

`func (o *ClientPortalTimeResponseContract) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *ClientPortalTimeResponseContract) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *ClientPortalTimeResponseContract) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


