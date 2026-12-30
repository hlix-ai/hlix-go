# OrgBillingStateCredit

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FullMicros** | Pointer to **int64** |  | [optional]
**LeftMicros** | **int64** |  |
**LeftPercent** | Pointer to **int32** |  | [optional]
**PeriodStart** | **string** |  |
**PlanMicros** | **int64** |  |
**Prepaid** | Pointer to **bool** |  | [optional] [default to true]
**ResetsAt** | **NullableString** |  |
**RolloverMicros** | **int64** |  |
**Unlimited** | Pointer to **bool** |  | [optional] [default to true]
**UsedMicros** | **int64** |  |
**UsedPercent** | **int32** |  |

## Methods

### NewOrgBillingStateCredit

`func NewOrgBillingStateCredit(leftMicros int64, periodStart string, planMicros int64, resetsAt NullableString, rolloverMicros int64, usedMicros int64, usedPercent int32, ) *OrgBillingStateCredit`

NewOrgBillingStateCredit instantiates a new OrgBillingStateCredit object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOrgBillingStateCreditWithDefaults

`func NewOrgBillingStateCreditWithDefaults() *OrgBillingStateCredit`

NewOrgBillingStateCreditWithDefaults instantiates a new OrgBillingStateCredit object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetFullMicros

`func (o *OrgBillingStateCredit) GetFullMicros() int64`

GetFullMicros returns the FullMicros field if non-nil, zero value otherwise.

### GetFullMicrosOk

`func (o *OrgBillingStateCredit) GetFullMicrosOk() (*int64, bool)`

GetFullMicrosOk returns a tuple with the FullMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFullMicros

`func (o *OrgBillingStateCredit) SetFullMicros(v int64)`

SetFullMicros sets FullMicros field to given value.

### HasFullMicros

`func (o *OrgBillingStateCredit) HasFullMicros() bool`

HasFullMicros returns a boolean if a field has been set.

### GetLeftMicros

`func (o *OrgBillingStateCredit) GetLeftMicros() int64`

GetLeftMicros returns the LeftMicros field if non-nil, zero value otherwise.

### GetLeftMicrosOk

`func (o *OrgBillingStateCredit) GetLeftMicrosOk() (*int64, bool)`

GetLeftMicrosOk returns a tuple with the LeftMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeftMicros

`func (o *OrgBillingStateCredit) SetLeftMicros(v int64)`

SetLeftMicros sets LeftMicros field to given value.


### GetLeftPercent

`func (o *OrgBillingStateCredit) GetLeftPercent() int32`

GetLeftPercent returns the LeftPercent field if non-nil, zero value otherwise.

### GetLeftPercentOk

`func (o *OrgBillingStateCredit) GetLeftPercentOk() (*int32, bool)`

GetLeftPercentOk returns a tuple with the LeftPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeftPercent

`func (o *OrgBillingStateCredit) SetLeftPercent(v int32)`

SetLeftPercent sets LeftPercent field to given value.

### HasLeftPercent

`func (o *OrgBillingStateCredit) HasLeftPercent() bool`

HasLeftPercent returns a boolean if a field has been set.

### GetPeriodStart

`func (o *OrgBillingStateCredit) GetPeriodStart() string`

GetPeriodStart returns the PeriodStart field if non-nil, zero value otherwise.

### GetPeriodStartOk

`func (o *OrgBillingStateCredit) GetPeriodStartOk() (*string, bool)`

GetPeriodStartOk returns a tuple with the PeriodStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriodStart

`func (o *OrgBillingStateCredit) SetPeriodStart(v string)`

SetPeriodStart sets PeriodStart field to given value.


### GetPlanMicros

`func (o *OrgBillingStateCredit) GetPlanMicros() int64`

GetPlanMicros returns the PlanMicros field if non-nil, zero value otherwise.

### GetPlanMicrosOk

`func (o *OrgBillingStateCredit) GetPlanMicrosOk() (*int64, bool)`

GetPlanMicrosOk returns a tuple with the PlanMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlanMicros

`func (o *OrgBillingStateCredit) SetPlanMicros(v int64)`

SetPlanMicros sets PlanMicros field to given value.


### GetPrepaid

`func (o *OrgBillingStateCredit) GetPrepaid() bool`

GetPrepaid returns the Prepaid field if non-nil, zero value otherwise.

### GetPrepaidOk

`func (o *OrgBillingStateCredit) GetPrepaidOk() (*bool, bool)`

GetPrepaidOk returns a tuple with the Prepaid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrepaid

`func (o *OrgBillingStateCredit) SetPrepaid(v bool)`

SetPrepaid sets Prepaid field to given value.

### HasPrepaid

`func (o *OrgBillingStateCredit) HasPrepaid() bool`

HasPrepaid returns a boolean if a field has been set.

### GetResetsAt

`func (o *OrgBillingStateCredit) GetResetsAt() string`

GetResetsAt returns the ResetsAt field if non-nil, zero value otherwise.

### GetResetsAtOk

`func (o *OrgBillingStateCredit) GetResetsAtOk() (*string, bool)`

GetResetsAtOk returns a tuple with the ResetsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResetsAt

`func (o *OrgBillingStateCredit) SetResetsAt(v string)`

SetResetsAt sets ResetsAt field to given value.


### SetResetsAtNil

`func (o *OrgBillingStateCredit) SetResetsAtNil(b bool)`

 SetResetsAtNil sets the value for ResetsAt to be an explicit nil

### UnsetResetsAt
`func (o *OrgBillingStateCredit) UnsetResetsAt()`

UnsetResetsAt ensures that no value is present for ResetsAt, not even an explicit nil
### GetRolloverMicros

`func (o *OrgBillingStateCredit) GetRolloverMicros() int64`

GetRolloverMicros returns the RolloverMicros field if non-nil, zero value otherwise.

### GetRolloverMicrosOk

`func (o *OrgBillingStateCredit) GetRolloverMicrosOk() (*int64, bool)`

GetRolloverMicrosOk returns a tuple with the RolloverMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloverMicros

`func (o *OrgBillingStateCredit) SetRolloverMicros(v int64)`

SetRolloverMicros sets RolloverMicros field to given value.


### GetUnlimited

`func (o *OrgBillingStateCredit) GetUnlimited() bool`

GetUnlimited returns the Unlimited field if non-nil, zero value otherwise.

### GetUnlimitedOk

`func (o *OrgBillingStateCredit) GetUnlimitedOk() (*bool, bool)`

GetUnlimitedOk returns a tuple with the Unlimited field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnlimited

`func (o *OrgBillingStateCredit) SetUnlimited(v bool)`

SetUnlimited sets Unlimited field to given value.

### HasUnlimited

`func (o *OrgBillingStateCredit) HasUnlimited() bool`

HasUnlimited returns a boolean if a field has been set.

### GetUsedMicros

`func (o *OrgBillingStateCredit) GetUsedMicros() int64`

GetUsedMicros returns the UsedMicros field if non-nil, zero value otherwise.

### GetUsedMicrosOk

`func (o *OrgBillingStateCredit) GetUsedMicrosOk() (*int64, bool)`

GetUsedMicrosOk returns a tuple with the UsedMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedMicros

`func (o *OrgBillingStateCredit) SetUsedMicros(v int64)`

SetUsedMicros sets UsedMicros field to given value.


### GetUsedPercent

`func (o *OrgBillingStateCredit) GetUsedPercent() int32`

GetUsedPercent returns the UsedPercent field if non-nil, zero value otherwise.

### GetUsedPercentOk

`func (o *OrgBillingStateCredit) GetUsedPercentOk() (*int32, bool)`

GetUsedPercentOk returns a tuple with the UsedPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedPercent

`func (o *OrgBillingStateCredit) SetUsedPercent(v int32)`

SetUsedPercent sets UsedPercent field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


