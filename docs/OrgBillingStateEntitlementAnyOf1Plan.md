# OrgBillingStateEntitlementAnyOf1Plan

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreditMicros** | **int64** |  |
**CyclesAtOnce** | **NullableInt32** |  |
**ExpiresAt** | **NullableString** |  |
**ExpiringMicros** | **int64** |  |
**MonthlyCreditMicros** | Pointer to **int64** |  | [optional]
**MonthlyPriceCents** | Pointer to **int32** |  | [optional]
**Name** | **NullableString** |  |
**PeriodEnd** | **NullableString** |  |
**Slots** | Pointer to [**OrgBillingStateEntitlementAnyOf1PlanSlots**](OrgBillingStateEntitlementAnyOf1PlanSlots.md) |  | [optional]
**Slug** | **NullableString** |  |
**Status** | **NullableString** |  |

## Methods

### NewOrgBillingStateEntitlementAnyOf1Plan

`func NewOrgBillingStateEntitlementAnyOf1Plan(creditMicros int64, cyclesAtOnce NullableInt32, expiresAt NullableString, expiringMicros int64, name NullableString, periodEnd NullableString, slug NullableString, status NullableString, ) *OrgBillingStateEntitlementAnyOf1Plan`

NewOrgBillingStateEntitlementAnyOf1Plan instantiates a new OrgBillingStateEntitlementAnyOf1Plan object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOrgBillingStateEntitlementAnyOf1PlanWithDefaults

`func NewOrgBillingStateEntitlementAnyOf1PlanWithDefaults() *OrgBillingStateEntitlementAnyOf1Plan`

NewOrgBillingStateEntitlementAnyOf1PlanWithDefaults instantiates a new OrgBillingStateEntitlementAnyOf1Plan object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCreditMicros

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetCreditMicros() int64`

GetCreditMicros returns the CreditMicros field if non-nil, zero value otherwise.

### GetCreditMicrosOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetCreditMicrosOk() (*int64, bool)`

GetCreditMicrosOk returns a tuple with the CreditMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreditMicros

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetCreditMicros(v int64)`

SetCreditMicros sets CreditMicros field to given value.


### GetCyclesAtOnce

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetCyclesAtOnce() int32`

GetCyclesAtOnce returns the CyclesAtOnce field if non-nil, zero value otherwise.

### GetCyclesAtOnceOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetCyclesAtOnceOk() (*int32, bool)`

GetCyclesAtOnceOk returns a tuple with the CyclesAtOnce field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCyclesAtOnce

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetCyclesAtOnce(v int32)`

SetCyclesAtOnce sets CyclesAtOnce field to given value.


### SetCyclesAtOnceNil

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetCyclesAtOnceNil(b bool)`

 SetCyclesAtOnceNil sets the value for CyclesAtOnce to be an explicit nil

### UnsetCyclesAtOnce
`func (o *OrgBillingStateEntitlementAnyOf1Plan) UnsetCyclesAtOnce()`

UnsetCyclesAtOnce ensures that no value is present for CyclesAtOnce, not even an explicit nil
### GetExpiresAt

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetExpiresAt() string`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetExpiresAtOk() (*string, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetExpiresAt(v string)`

SetExpiresAt sets ExpiresAt field to given value.


### SetExpiresAtNil

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetExpiresAtNil(b bool)`

 SetExpiresAtNil sets the value for ExpiresAt to be an explicit nil

### UnsetExpiresAt
`func (o *OrgBillingStateEntitlementAnyOf1Plan) UnsetExpiresAt()`

UnsetExpiresAt ensures that no value is present for ExpiresAt, not even an explicit nil
### GetExpiringMicros

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetExpiringMicros() int64`

GetExpiringMicros returns the ExpiringMicros field if non-nil, zero value otherwise.

### GetExpiringMicrosOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetExpiringMicrosOk() (*int64, bool)`

GetExpiringMicrosOk returns a tuple with the ExpiringMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiringMicros

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetExpiringMicros(v int64)`

SetExpiringMicros sets ExpiringMicros field to given value.


### GetMonthlyCreditMicros

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetMonthlyCreditMicros() int64`

GetMonthlyCreditMicros returns the MonthlyCreditMicros field if non-nil, zero value otherwise.

### GetMonthlyCreditMicrosOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetMonthlyCreditMicrosOk() (*int64, bool)`

GetMonthlyCreditMicrosOk returns a tuple with the MonthlyCreditMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyCreditMicros

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetMonthlyCreditMicros(v int64)`

SetMonthlyCreditMicros sets MonthlyCreditMicros field to given value.

### HasMonthlyCreditMicros

`func (o *OrgBillingStateEntitlementAnyOf1Plan) HasMonthlyCreditMicros() bool`

HasMonthlyCreditMicros returns a boolean if a field has been set.

### GetMonthlyPriceCents

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetMonthlyPriceCents() int32`

GetMonthlyPriceCents returns the MonthlyPriceCents field if non-nil, zero value otherwise.

### GetMonthlyPriceCentsOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetMonthlyPriceCentsOk() (*int32, bool)`

GetMonthlyPriceCentsOk returns a tuple with the MonthlyPriceCents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyPriceCents

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetMonthlyPriceCents(v int32)`

SetMonthlyPriceCents sets MonthlyPriceCents field to given value.

### HasMonthlyPriceCents

`func (o *OrgBillingStateEntitlementAnyOf1Plan) HasMonthlyPriceCents() bool`

HasMonthlyPriceCents returns a boolean if a field has been set.

### GetName

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *OrgBillingStateEntitlementAnyOf1Plan) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetPeriodEnd

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetPeriodEnd() string`

GetPeriodEnd returns the PeriodEnd field if non-nil, zero value otherwise.

### GetPeriodEndOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetPeriodEndOk() (*string, bool)`

GetPeriodEndOk returns a tuple with the PeriodEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriodEnd

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetPeriodEnd(v string)`

SetPeriodEnd sets PeriodEnd field to given value.


### SetPeriodEndNil

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetPeriodEndNil(b bool)`

 SetPeriodEndNil sets the value for PeriodEnd to be an explicit nil

### UnsetPeriodEnd
`func (o *OrgBillingStateEntitlementAnyOf1Plan) UnsetPeriodEnd()`

UnsetPeriodEnd ensures that no value is present for PeriodEnd, not even an explicit nil
### GetSlots

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetSlots() OrgBillingStateEntitlementAnyOf1PlanSlots`

GetSlots returns the Slots field if non-nil, zero value otherwise.

### GetSlotsOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetSlotsOk() (*OrgBillingStateEntitlementAnyOf1PlanSlots, bool)`

GetSlotsOk returns a tuple with the Slots field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlots

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetSlots(v OrgBillingStateEntitlementAnyOf1PlanSlots)`

SetSlots sets Slots field to given value.

### HasSlots

`func (o *OrgBillingStateEntitlementAnyOf1Plan) HasSlots() bool`

HasSlots returns a boolean if a field has been set.

### GetSlug

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetSlug(v string)`

SetSlug sets Slug field to given value.


### SetSlugNil

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetSlugNil(b bool)`

 SetSlugNil sets the value for Slug to be an explicit nil

### UnsetSlug
`func (o *OrgBillingStateEntitlementAnyOf1Plan) UnsetSlug()`

UnsetSlug ensures that no value is present for Slug, not even an explicit nil
### GetStatus

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *OrgBillingStateEntitlementAnyOf1Plan) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetStatus(v string)`

SetStatus sets Status field to given value.


### SetStatusNil

`func (o *OrgBillingStateEntitlementAnyOf1Plan) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *OrgBillingStateEntitlementAnyOf1Plan) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


