# UpsertProjectBillingContract

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Currency** | Pointer to **string** |  | [optional] [default to "USD"]
**EffectiveFromMs** | Pointer to **int32** |  | [optional] [default to 0]
**EffectiveToMs** | Pointer to **NullableInt32** |  | [optional]
**FixedFeeMicros** | Pointer to **int64** |  | [optional] [default to 0]
**HourlyRateMicros** | Pointer to **int64** |  | [optional] [default to 0]
**IncludedSeconds** | Pointer to **int32** |  | [optional] [default to 0]
**Mode** | **string** |  |
**MonthlyCapSeconds** | Pointer to **NullableInt32** |  | [optional]
**OverageRateMicros** | Pointer to **int64** |  | [optional] [default to 0]
**ProjectAgentBilling** | Pointer to [**NullableUpsertProjectBillingContractProjectAgentBilling**](UpsertProjectBillingContractProjectAgentBilling.md) |  | [optional]
**ProjectRateTiers** | Pointer to [**[]UpdateTimeSettingsDefaultRateTiersTiersInner**](UpdateTimeSettingsDefaultRateTiersTiersInner.md) |  | [optional]
**RolloverCapSeconds** | Pointer to **NullableInt32** |  | [optional]
**RoundingDirection** | Pointer to **string** |  | [optional] [default to "exact"]
**RoundingIncrementSec** | Pointer to **int32** |  | [optional] [default to 0]
**ShowDetailedTimeEntries** | Pointer to **bool** |  | [optional] [default to true]
**ShowTeamMembers** | Pointer to **bool** |  | [optional] [default to false]
**Timezone** | Pointer to **string** |  | [optional] [default to "UTC"]

## Methods

### NewUpsertProjectBillingContract

`func NewUpsertProjectBillingContract(mode string, ) *UpsertProjectBillingContract`

NewUpsertProjectBillingContract instantiates a new UpsertProjectBillingContract object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewUpsertProjectBillingContractWithDefaults

`func NewUpsertProjectBillingContractWithDefaults() *UpsertProjectBillingContract`

NewUpsertProjectBillingContractWithDefaults instantiates a new UpsertProjectBillingContract object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCurrency

`func (o *UpsertProjectBillingContract) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *UpsertProjectBillingContract) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *UpsertProjectBillingContract) SetCurrency(v string)`

SetCurrency sets Currency field to given value.

### HasCurrency

`func (o *UpsertProjectBillingContract) HasCurrency() bool`

HasCurrency returns a boolean if a field has been set.

### GetEffectiveFromMs

`func (o *UpsertProjectBillingContract) GetEffectiveFromMs() int32`

GetEffectiveFromMs returns the EffectiveFromMs field if non-nil, zero value otherwise.

### GetEffectiveFromMsOk

`func (o *UpsertProjectBillingContract) GetEffectiveFromMsOk() (*int32, bool)`

GetEffectiveFromMsOk returns a tuple with the EffectiveFromMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveFromMs

`func (o *UpsertProjectBillingContract) SetEffectiveFromMs(v int32)`

SetEffectiveFromMs sets EffectiveFromMs field to given value.

### HasEffectiveFromMs

`func (o *UpsertProjectBillingContract) HasEffectiveFromMs() bool`

HasEffectiveFromMs returns a boolean if a field has been set.

### GetEffectiveToMs

`func (o *UpsertProjectBillingContract) GetEffectiveToMs() int32`

GetEffectiveToMs returns the EffectiveToMs field if non-nil, zero value otherwise.

### GetEffectiveToMsOk

`func (o *UpsertProjectBillingContract) GetEffectiveToMsOk() (*int32, bool)`

GetEffectiveToMsOk returns a tuple with the EffectiveToMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveToMs

`func (o *UpsertProjectBillingContract) SetEffectiveToMs(v int32)`

SetEffectiveToMs sets EffectiveToMs field to given value.

### HasEffectiveToMs

`func (o *UpsertProjectBillingContract) HasEffectiveToMs() bool`

HasEffectiveToMs returns a boolean if a field has been set.

### SetEffectiveToMsNil

`func (o *UpsertProjectBillingContract) SetEffectiveToMsNil(b bool)`

 SetEffectiveToMsNil sets the value for EffectiveToMs to be an explicit nil

### UnsetEffectiveToMs
`func (o *UpsertProjectBillingContract) UnsetEffectiveToMs()`

UnsetEffectiveToMs ensures that no value is present for EffectiveToMs, not even an explicit nil
### GetFixedFeeMicros

`func (o *UpsertProjectBillingContract) GetFixedFeeMicros() int64`

GetFixedFeeMicros returns the FixedFeeMicros field if non-nil, zero value otherwise.

### GetFixedFeeMicrosOk

`func (o *UpsertProjectBillingContract) GetFixedFeeMicrosOk() (*int64, bool)`

GetFixedFeeMicrosOk returns a tuple with the FixedFeeMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedFeeMicros

`func (o *UpsertProjectBillingContract) SetFixedFeeMicros(v int64)`

SetFixedFeeMicros sets FixedFeeMicros field to given value.

### HasFixedFeeMicros

`func (o *UpsertProjectBillingContract) HasFixedFeeMicros() bool`

HasFixedFeeMicros returns a boolean if a field has been set.

### GetHourlyRateMicros

`func (o *UpsertProjectBillingContract) GetHourlyRateMicros() int64`

GetHourlyRateMicros returns the HourlyRateMicros field if non-nil, zero value otherwise.

### GetHourlyRateMicrosOk

`func (o *UpsertProjectBillingContract) GetHourlyRateMicrosOk() (*int64, bool)`

GetHourlyRateMicrosOk returns a tuple with the HourlyRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHourlyRateMicros

`func (o *UpsertProjectBillingContract) SetHourlyRateMicros(v int64)`

SetHourlyRateMicros sets HourlyRateMicros field to given value.

### HasHourlyRateMicros

`func (o *UpsertProjectBillingContract) HasHourlyRateMicros() bool`

HasHourlyRateMicros returns a boolean if a field has been set.

### GetIncludedSeconds

`func (o *UpsertProjectBillingContract) GetIncludedSeconds() int32`

GetIncludedSeconds returns the IncludedSeconds field if non-nil, zero value otherwise.

### GetIncludedSecondsOk

`func (o *UpsertProjectBillingContract) GetIncludedSecondsOk() (*int32, bool)`

GetIncludedSecondsOk returns a tuple with the IncludedSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSeconds

`func (o *UpsertProjectBillingContract) SetIncludedSeconds(v int32)`

SetIncludedSeconds sets IncludedSeconds field to given value.

### HasIncludedSeconds

`func (o *UpsertProjectBillingContract) HasIncludedSeconds() bool`

HasIncludedSeconds returns a boolean if a field has been set.

### GetMode

`func (o *UpsertProjectBillingContract) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *UpsertProjectBillingContract) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *UpsertProjectBillingContract) SetMode(v string)`

SetMode sets Mode field to given value.


### GetMonthlyCapSeconds

`func (o *UpsertProjectBillingContract) GetMonthlyCapSeconds() int32`

GetMonthlyCapSeconds returns the MonthlyCapSeconds field if non-nil, zero value otherwise.

### GetMonthlyCapSecondsOk

`func (o *UpsertProjectBillingContract) GetMonthlyCapSecondsOk() (*int32, bool)`

GetMonthlyCapSecondsOk returns a tuple with the MonthlyCapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyCapSeconds

`func (o *UpsertProjectBillingContract) SetMonthlyCapSeconds(v int32)`

SetMonthlyCapSeconds sets MonthlyCapSeconds field to given value.

### HasMonthlyCapSeconds

`func (o *UpsertProjectBillingContract) HasMonthlyCapSeconds() bool`

HasMonthlyCapSeconds returns a boolean if a field has been set.

### SetMonthlyCapSecondsNil

`func (o *UpsertProjectBillingContract) SetMonthlyCapSecondsNil(b bool)`

 SetMonthlyCapSecondsNil sets the value for MonthlyCapSeconds to be an explicit nil

### UnsetMonthlyCapSeconds
`func (o *UpsertProjectBillingContract) UnsetMonthlyCapSeconds()`

UnsetMonthlyCapSeconds ensures that no value is present for MonthlyCapSeconds, not even an explicit nil
### GetOverageRateMicros

`func (o *UpsertProjectBillingContract) GetOverageRateMicros() int64`

GetOverageRateMicros returns the OverageRateMicros field if non-nil, zero value otherwise.

### GetOverageRateMicrosOk

`func (o *UpsertProjectBillingContract) GetOverageRateMicrosOk() (*int64, bool)`

GetOverageRateMicrosOk returns a tuple with the OverageRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverageRateMicros

`func (o *UpsertProjectBillingContract) SetOverageRateMicros(v int64)`

SetOverageRateMicros sets OverageRateMicros field to given value.

### HasOverageRateMicros

`func (o *UpsertProjectBillingContract) HasOverageRateMicros() bool`

HasOverageRateMicros returns a boolean if a field has been set.

### GetProjectAgentBilling

`func (o *UpsertProjectBillingContract) GetProjectAgentBilling() UpsertProjectBillingContractProjectAgentBilling`

GetProjectAgentBilling returns the ProjectAgentBilling field if non-nil, zero value otherwise.

### GetProjectAgentBillingOk

`func (o *UpsertProjectBillingContract) GetProjectAgentBillingOk() (*UpsertProjectBillingContractProjectAgentBilling, bool)`

GetProjectAgentBillingOk returns a tuple with the ProjectAgentBilling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectAgentBilling

`func (o *UpsertProjectBillingContract) SetProjectAgentBilling(v UpsertProjectBillingContractProjectAgentBilling)`

SetProjectAgentBilling sets ProjectAgentBilling field to given value.

### HasProjectAgentBilling

`func (o *UpsertProjectBillingContract) HasProjectAgentBilling() bool`

HasProjectAgentBilling returns a boolean if a field has been set.

### SetProjectAgentBillingNil

`func (o *UpsertProjectBillingContract) SetProjectAgentBillingNil(b bool)`

 SetProjectAgentBillingNil sets the value for ProjectAgentBilling to be an explicit nil

### UnsetProjectAgentBilling
`func (o *UpsertProjectBillingContract) UnsetProjectAgentBilling()`

UnsetProjectAgentBilling ensures that no value is present for ProjectAgentBilling, not even an explicit nil
### GetProjectRateTiers

`func (o *UpsertProjectBillingContract) GetProjectRateTiers() []UpdateTimeSettingsDefaultRateTiersTiersInner`

GetProjectRateTiers returns the ProjectRateTiers field if non-nil, zero value otherwise.

### GetProjectRateTiersOk

`func (o *UpsertProjectBillingContract) GetProjectRateTiersOk() (*[]UpdateTimeSettingsDefaultRateTiersTiersInner, bool)`

GetProjectRateTiersOk returns a tuple with the ProjectRateTiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectRateTiers

`func (o *UpsertProjectBillingContract) SetProjectRateTiers(v []UpdateTimeSettingsDefaultRateTiersTiersInner)`

SetProjectRateTiers sets ProjectRateTiers field to given value.

### HasProjectRateTiers

`func (o *UpsertProjectBillingContract) HasProjectRateTiers() bool`

HasProjectRateTiers returns a boolean if a field has been set.

### SetProjectRateTiersNil

`func (o *UpsertProjectBillingContract) SetProjectRateTiersNil(b bool)`

 SetProjectRateTiersNil sets the value for ProjectRateTiers to be an explicit nil

### UnsetProjectRateTiers
`func (o *UpsertProjectBillingContract) UnsetProjectRateTiers()`

UnsetProjectRateTiers ensures that no value is present for ProjectRateTiers, not even an explicit nil
### GetRolloverCapSeconds

`func (o *UpsertProjectBillingContract) GetRolloverCapSeconds() int32`

GetRolloverCapSeconds returns the RolloverCapSeconds field if non-nil, zero value otherwise.

### GetRolloverCapSecondsOk

`func (o *UpsertProjectBillingContract) GetRolloverCapSecondsOk() (*int32, bool)`

GetRolloverCapSecondsOk returns a tuple with the RolloverCapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloverCapSeconds

`func (o *UpsertProjectBillingContract) SetRolloverCapSeconds(v int32)`

SetRolloverCapSeconds sets RolloverCapSeconds field to given value.

### HasRolloverCapSeconds

`func (o *UpsertProjectBillingContract) HasRolloverCapSeconds() bool`

HasRolloverCapSeconds returns a boolean if a field has been set.

### SetRolloverCapSecondsNil

`func (o *UpsertProjectBillingContract) SetRolloverCapSecondsNil(b bool)`

 SetRolloverCapSecondsNil sets the value for RolloverCapSeconds to be an explicit nil

### UnsetRolloverCapSeconds
`func (o *UpsertProjectBillingContract) UnsetRolloverCapSeconds()`

UnsetRolloverCapSeconds ensures that no value is present for RolloverCapSeconds, not even an explicit nil
### GetRoundingDirection

`func (o *UpsertProjectBillingContract) GetRoundingDirection() string`

GetRoundingDirection returns the RoundingDirection field if non-nil, zero value otherwise.

### GetRoundingDirectionOk

`func (o *UpsertProjectBillingContract) GetRoundingDirectionOk() (*string, bool)`

GetRoundingDirectionOk returns a tuple with the RoundingDirection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundingDirection

`func (o *UpsertProjectBillingContract) SetRoundingDirection(v string)`

SetRoundingDirection sets RoundingDirection field to given value.

### HasRoundingDirection

`func (o *UpsertProjectBillingContract) HasRoundingDirection() bool`

HasRoundingDirection returns a boolean if a field has been set.

### GetRoundingIncrementSec

`func (o *UpsertProjectBillingContract) GetRoundingIncrementSec() int32`

GetRoundingIncrementSec returns the RoundingIncrementSec field if non-nil, zero value otherwise.

### GetRoundingIncrementSecOk

`func (o *UpsertProjectBillingContract) GetRoundingIncrementSecOk() (*int32, bool)`

GetRoundingIncrementSecOk returns a tuple with the RoundingIncrementSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundingIncrementSec

`func (o *UpsertProjectBillingContract) SetRoundingIncrementSec(v int32)`

SetRoundingIncrementSec sets RoundingIncrementSec field to given value.

### HasRoundingIncrementSec

`func (o *UpsertProjectBillingContract) HasRoundingIncrementSec() bool`

HasRoundingIncrementSec returns a boolean if a field has been set.

### GetShowDetailedTimeEntries

`func (o *UpsertProjectBillingContract) GetShowDetailedTimeEntries() bool`

GetShowDetailedTimeEntries returns the ShowDetailedTimeEntries field if non-nil, zero value otherwise.

### GetShowDetailedTimeEntriesOk

`func (o *UpsertProjectBillingContract) GetShowDetailedTimeEntriesOk() (*bool, bool)`

GetShowDetailedTimeEntriesOk returns a tuple with the ShowDetailedTimeEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShowDetailedTimeEntries

`func (o *UpsertProjectBillingContract) SetShowDetailedTimeEntries(v bool)`

SetShowDetailedTimeEntries sets ShowDetailedTimeEntries field to given value.

### HasShowDetailedTimeEntries

`func (o *UpsertProjectBillingContract) HasShowDetailedTimeEntries() bool`

HasShowDetailedTimeEntries returns a boolean if a field has been set.

### GetShowTeamMembers

`func (o *UpsertProjectBillingContract) GetShowTeamMembers() bool`

GetShowTeamMembers returns the ShowTeamMembers field if non-nil, zero value otherwise.

### GetShowTeamMembersOk

`func (o *UpsertProjectBillingContract) GetShowTeamMembersOk() (*bool, bool)`

GetShowTeamMembersOk returns a tuple with the ShowTeamMembers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShowTeamMembers

`func (o *UpsertProjectBillingContract) SetShowTeamMembers(v bool)`

SetShowTeamMembers sets ShowTeamMembers field to given value.

### HasShowTeamMembers

`func (o *UpsertProjectBillingContract) HasShowTeamMembers() bool`

HasShowTeamMembers returns a boolean if a field has been set.

### GetTimezone

`func (o *UpsertProjectBillingContract) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *UpsertProjectBillingContract) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *UpsertProjectBillingContract) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *UpsertProjectBillingContract) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


