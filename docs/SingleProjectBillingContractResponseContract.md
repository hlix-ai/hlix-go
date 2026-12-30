# SingleProjectBillingContractResponseContract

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
**ProjectAgentBilling** | [**NullableSingleProjectBillingContractResponseContractProjectAgentBilling**](SingleProjectBillingContractResponseContractProjectAgentBilling.md) |  |
**ProjectId** | **string** |  |
**ProjectRateTiers** | [**[]ClientPortalTimeResponseContractRateTiersInner**](ClientPortalTimeResponseContractRateTiersInner.md) |  |
**RateTiers** | [**[]ClientPortalTimeResponseContractRateTiersInner**](ClientPortalTimeResponseContractRateTiersInner.md) |  |
**RolloverCapSeconds** | **NullableInt32** |  |
**RoundingDirection** | **string** |  |
**RoundingIncrementSec** | **int32** |  |
**ShowDetailedTimeEntries** | **bool** |  |
**ShowTeamMembers** | **bool** |  |
**Timezone** | **string** |  |

## Methods

### NewSingleProjectBillingContractResponseContract

`func NewSingleProjectBillingContractResponseContract(currency string, effectiveFromMs int32, effectiveToMs NullableInt32, fixedFeeMicros int64, hourlyRateMicros int64, id string, includedSeconds int32, mode string, monthlyCapSeconds NullableInt32, overageRateMicros int64, projectAgentBilling NullableSingleProjectBillingContractResponseContractProjectAgentBilling, projectId string, projectRateTiers []ClientPortalTimeResponseContractRateTiersInner, rateTiers []ClientPortalTimeResponseContractRateTiersInner, rolloverCapSeconds NullableInt32, roundingDirection string, roundingIncrementSec int32, showDetailedTimeEntries bool, showTeamMembers bool, timezone string, ) *SingleProjectBillingContractResponseContract`

NewSingleProjectBillingContractResponseContract instantiates a new SingleProjectBillingContractResponseContract object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewSingleProjectBillingContractResponseContractWithDefaults

`func NewSingleProjectBillingContractResponseContractWithDefaults() *SingleProjectBillingContractResponseContract`

NewSingleProjectBillingContractResponseContractWithDefaults instantiates a new SingleProjectBillingContractResponseContract object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentBilling

`func (o *SingleProjectBillingContractResponseContract) GetAgentBilling() SingleProjectBillingContractResponseContractAgentBilling`

GetAgentBilling returns the AgentBilling field if non-nil, zero value otherwise.

### GetAgentBillingOk

`func (o *SingleProjectBillingContractResponseContract) GetAgentBillingOk() (*SingleProjectBillingContractResponseContractAgentBilling, bool)`

GetAgentBillingOk returns a tuple with the AgentBilling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentBilling

`func (o *SingleProjectBillingContractResponseContract) SetAgentBilling(v SingleProjectBillingContractResponseContractAgentBilling)`

SetAgentBilling sets AgentBilling field to given value.

### HasAgentBilling

`func (o *SingleProjectBillingContractResponseContract) HasAgentBilling() bool`

HasAgentBilling returns a boolean if a field has been set.

### GetCurrency

`func (o *SingleProjectBillingContractResponseContract) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *SingleProjectBillingContractResponseContract) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *SingleProjectBillingContractResponseContract) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetEffectiveFromMs

`func (o *SingleProjectBillingContractResponseContract) GetEffectiveFromMs() int32`

GetEffectiveFromMs returns the EffectiveFromMs field if non-nil, zero value otherwise.

### GetEffectiveFromMsOk

`func (o *SingleProjectBillingContractResponseContract) GetEffectiveFromMsOk() (*int32, bool)`

GetEffectiveFromMsOk returns a tuple with the EffectiveFromMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveFromMs

`func (o *SingleProjectBillingContractResponseContract) SetEffectiveFromMs(v int32)`

SetEffectiveFromMs sets EffectiveFromMs field to given value.


### GetEffectiveToMs

`func (o *SingleProjectBillingContractResponseContract) GetEffectiveToMs() int32`

GetEffectiveToMs returns the EffectiveToMs field if non-nil, zero value otherwise.

### GetEffectiveToMsOk

`func (o *SingleProjectBillingContractResponseContract) GetEffectiveToMsOk() (*int32, bool)`

GetEffectiveToMsOk returns a tuple with the EffectiveToMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveToMs

`func (o *SingleProjectBillingContractResponseContract) SetEffectiveToMs(v int32)`

SetEffectiveToMs sets EffectiveToMs field to given value.


### SetEffectiveToMsNil

`func (o *SingleProjectBillingContractResponseContract) SetEffectiveToMsNil(b bool)`

 SetEffectiveToMsNil sets the value for EffectiveToMs to be an explicit nil

### UnsetEffectiveToMs
`func (o *SingleProjectBillingContractResponseContract) UnsetEffectiveToMs()`

UnsetEffectiveToMs ensures that no value is present for EffectiveToMs, not even an explicit nil
### GetFixedFeeMicros

`func (o *SingleProjectBillingContractResponseContract) GetFixedFeeMicros() int64`

GetFixedFeeMicros returns the FixedFeeMicros field if non-nil, zero value otherwise.

### GetFixedFeeMicrosOk

`func (o *SingleProjectBillingContractResponseContract) GetFixedFeeMicrosOk() (*int64, bool)`

GetFixedFeeMicrosOk returns a tuple with the FixedFeeMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedFeeMicros

`func (o *SingleProjectBillingContractResponseContract) SetFixedFeeMicros(v int64)`

SetFixedFeeMicros sets FixedFeeMicros field to given value.


### GetHourlyRateMicros

`func (o *SingleProjectBillingContractResponseContract) GetHourlyRateMicros() int64`

GetHourlyRateMicros returns the HourlyRateMicros field if non-nil, zero value otherwise.

### GetHourlyRateMicrosOk

`func (o *SingleProjectBillingContractResponseContract) GetHourlyRateMicrosOk() (*int64, bool)`

GetHourlyRateMicrosOk returns a tuple with the HourlyRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHourlyRateMicros

`func (o *SingleProjectBillingContractResponseContract) SetHourlyRateMicros(v int64)`

SetHourlyRateMicros sets HourlyRateMicros field to given value.


### GetId

`func (o *SingleProjectBillingContractResponseContract) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SingleProjectBillingContractResponseContract) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SingleProjectBillingContractResponseContract) SetId(v string)`

SetId sets Id field to given value.


### GetIncludedSeconds

`func (o *SingleProjectBillingContractResponseContract) GetIncludedSeconds() int32`

GetIncludedSeconds returns the IncludedSeconds field if non-nil, zero value otherwise.

### GetIncludedSecondsOk

`func (o *SingleProjectBillingContractResponseContract) GetIncludedSecondsOk() (*int32, bool)`

GetIncludedSecondsOk returns a tuple with the IncludedSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSeconds

`func (o *SingleProjectBillingContractResponseContract) SetIncludedSeconds(v int32)`

SetIncludedSeconds sets IncludedSeconds field to given value.


### GetMode

`func (o *SingleProjectBillingContractResponseContract) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *SingleProjectBillingContractResponseContract) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *SingleProjectBillingContractResponseContract) SetMode(v string)`

SetMode sets Mode field to given value.


### GetMonthlyCapSeconds

`func (o *SingleProjectBillingContractResponseContract) GetMonthlyCapSeconds() int32`

GetMonthlyCapSeconds returns the MonthlyCapSeconds field if non-nil, zero value otherwise.

### GetMonthlyCapSecondsOk

`func (o *SingleProjectBillingContractResponseContract) GetMonthlyCapSecondsOk() (*int32, bool)`

GetMonthlyCapSecondsOk returns a tuple with the MonthlyCapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyCapSeconds

`func (o *SingleProjectBillingContractResponseContract) SetMonthlyCapSeconds(v int32)`

SetMonthlyCapSeconds sets MonthlyCapSeconds field to given value.


### SetMonthlyCapSecondsNil

`func (o *SingleProjectBillingContractResponseContract) SetMonthlyCapSecondsNil(b bool)`

 SetMonthlyCapSecondsNil sets the value for MonthlyCapSeconds to be an explicit nil

### UnsetMonthlyCapSeconds
`func (o *SingleProjectBillingContractResponseContract) UnsetMonthlyCapSeconds()`

UnsetMonthlyCapSeconds ensures that no value is present for MonthlyCapSeconds, not even an explicit nil
### GetOverageRateMicros

`func (o *SingleProjectBillingContractResponseContract) GetOverageRateMicros() int64`

GetOverageRateMicros returns the OverageRateMicros field if non-nil, zero value otherwise.

### GetOverageRateMicrosOk

`func (o *SingleProjectBillingContractResponseContract) GetOverageRateMicrosOk() (*int64, bool)`

GetOverageRateMicrosOk returns a tuple with the OverageRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverageRateMicros

`func (o *SingleProjectBillingContractResponseContract) SetOverageRateMicros(v int64)`

SetOverageRateMicros sets OverageRateMicros field to given value.


### GetProjectAgentBilling

`func (o *SingleProjectBillingContractResponseContract) GetProjectAgentBilling() SingleProjectBillingContractResponseContractProjectAgentBilling`

GetProjectAgentBilling returns the ProjectAgentBilling field if non-nil, zero value otherwise.

### GetProjectAgentBillingOk

`func (o *SingleProjectBillingContractResponseContract) GetProjectAgentBillingOk() (*SingleProjectBillingContractResponseContractProjectAgentBilling, bool)`

GetProjectAgentBillingOk returns a tuple with the ProjectAgentBilling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectAgentBilling

`func (o *SingleProjectBillingContractResponseContract) SetProjectAgentBilling(v SingleProjectBillingContractResponseContractProjectAgentBilling)`

SetProjectAgentBilling sets ProjectAgentBilling field to given value.


### SetProjectAgentBillingNil

`func (o *SingleProjectBillingContractResponseContract) SetProjectAgentBillingNil(b bool)`

 SetProjectAgentBillingNil sets the value for ProjectAgentBilling to be an explicit nil

### UnsetProjectAgentBilling
`func (o *SingleProjectBillingContractResponseContract) UnsetProjectAgentBilling()`

UnsetProjectAgentBilling ensures that no value is present for ProjectAgentBilling, not even an explicit nil
### GetProjectId

`func (o *SingleProjectBillingContractResponseContract) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *SingleProjectBillingContractResponseContract) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *SingleProjectBillingContractResponseContract) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectRateTiers

`func (o *SingleProjectBillingContractResponseContract) GetProjectRateTiers() []ClientPortalTimeResponseContractRateTiersInner`

GetProjectRateTiers returns the ProjectRateTiers field if non-nil, zero value otherwise.

### GetProjectRateTiersOk

`func (o *SingleProjectBillingContractResponseContract) GetProjectRateTiersOk() (*[]ClientPortalTimeResponseContractRateTiersInner, bool)`

GetProjectRateTiersOk returns a tuple with the ProjectRateTiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectRateTiers

`func (o *SingleProjectBillingContractResponseContract) SetProjectRateTiers(v []ClientPortalTimeResponseContractRateTiersInner)`

SetProjectRateTiers sets ProjectRateTiers field to given value.


### SetProjectRateTiersNil

`func (o *SingleProjectBillingContractResponseContract) SetProjectRateTiersNil(b bool)`

 SetProjectRateTiersNil sets the value for ProjectRateTiers to be an explicit nil

### UnsetProjectRateTiers
`func (o *SingleProjectBillingContractResponseContract) UnsetProjectRateTiers()`

UnsetProjectRateTiers ensures that no value is present for ProjectRateTiers, not even an explicit nil
### GetRateTiers

`func (o *SingleProjectBillingContractResponseContract) GetRateTiers() []ClientPortalTimeResponseContractRateTiersInner`

GetRateTiers returns the RateTiers field if non-nil, zero value otherwise.

### GetRateTiersOk

`func (o *SingleProjectBillingContractResponseContract) GetRateTiersOk() (*[]ClientPortalTimeResponseContractRateTiersInner, bool)`

GetRateTiersOk returns a tuple with the RateTiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateTiers

`func (o *SingleProjectBillingContractResponseContract) SetRateTiers(v []ClientPortalTimeResponseContractRateTiersInner)`

SetRateTiers sets RateTiers field to given value.


### GetRolloverCapSeconds

`func (o *SingleProjectBillingContractResponseContract) GetRolloverCapSeconds() int32`

GetRolloverCapSeconds returns the RolloverCapSeconds field if non-nil, zero value otherwise.

### GetRolloverCapSecondsOk

`func (o *SingleProjectBillingContractResponseContract) GetRolloverCapSecondsOk() (*int32, bool)`

GetRolloverCapSecondsOk returns a tuple with the RolloverCapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloverCapSeconds

`func (o *SingleProjectBillingContractResponseContract) SetRolloverCapSeconds(v int32)`

SetRolloverCapSeconds sets RolloverCapSeconds field to given value.


### SetRolloverCapSecondsNil

`func (o *SingleProjectBillingContractResponseContract) SetRolloverCapSecondsNil(b bool)`

 SetRolloverCapSecondsNil sets the value for RolloverCapSeconds to be an explicit nil

### UnsetRolloverCapSeconds
`func (o *SingleProjectBillingContractResponseContract) UnsetRolloverCapSeconds()`

UnsetRolloverCapSeconds ensures that no value is present for RolloverCapSeconds, not even an explicit nil
### GetRoundingDirection

`func (o *SingleProjectBillingContractResponseContract) GetRoundingDirection() string`

GetRoundingDirection returns the RoundingDirection field if non-nil, zero value otherwise.

### GetRoundingDirectionOk

`func (o *SingleProjectBillingContractResponseContract) GetRoundingDirectionOk() (*string, bool)`

GetRoundingDirectionOk returns a tuple with the RoundingDirection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundingDirection

`func (o *SingleProjectBillingContractResponseContract) SetRoundingDirection(v string)`

SetRoundingDirection sets RoundingDirection field to given value.


### GetRoundingIncrementSec

`func (o *SingleProjectBillingContractResponseContract) GetRoundingIncrementSec() int32`

GetRoundingIncrementSec returns the RoundingIncrementSec field if non-nil, zero value otherwise.

### GetRoundingIncrementSecOk

`func (o *SingleProjectBillingContractResponseContract) GetRoundingIncrementSecOk() (*int32, bool)`

GetRoundingIncrementSecOk returns a tuple with the RoundingIncrementSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundingIncrementSec

`func (o *SingleProjectBillingContractResponseContract) SetRoundingIncrementSec(v int32)`

SetRoundingIncrementSec sets RoundingIncrementSec field to given value.


### GetShowDetailedTimeEntries

`func (o *SingleProjectBillingContractResponseContract) GetShowDetailedTimeEntries() bool`

GetShowDetailedTimeEntries returns the ShowDetailedTimeEntries field if non-nil, zero value otherwise.

### GetShowDetailedTimeEntriesOk

`func (o *SingleProjectBillingContractResponseContract) GetShowDetailedTimeEntriesOk() (*bool, bool)`

GetShowDetailedTimeEntriesOk returns a tuple with the ShowDetailedTimeEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShowDetailedTimeEntries

`func (o *SingleProjectBillingContractResponseContract) SetShowDetailedTimeEntries(v bool)`

SetShowDetailedTimeEntries sets ShowDetailedTimeEntries field to given value.


### GetShowTeamMembers

`func (o *SingleProjectBillingContractResponseContract) GetShowTeamMembers() bool`

GetShowTeamMembers returns the ShowTeamMembers field if non-nil, zero value otherwise.

### GetShowTeamMembersOk

`func (o *SingleProjectBillingContractResponseContract) GetShowTeamMembersOk() (*bool, bool)`

GetShowTeamMembersOk returns a tuple with the ShowTeamMembers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShowTeamMembers

`func (o *SingleProjectBillingContractResponseContract) SetShowTeamMembers(v bool)`

SetShowTeamMembers sets ShowTeamMembers field to given value.


### GetTimezone

`func (o *SingleProjectBillingContractResponseContract) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *SingleProjectBillingContractResponseContract) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *SingleProjectBillingContractResponseContract) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


