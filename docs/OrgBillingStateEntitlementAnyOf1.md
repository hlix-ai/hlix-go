# OrgBillingStateEntitlementAnyOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Balance** | [**NullableOrgBillingStateEntitlementAnyOf1Balance**](OrgBillingStateEntitlementAnyOf1Balance.md) |  |
**Card** | **bool** |  |
**FreeCreditMicros** | **int64** |  |
**FreeCreditOffered** | Pointer to **bool** |  | [optional]
**Kind** | **string** |  |
**OrgCapOnlyMillicents** | **NullableFloat32** |  |
**Plan** | [**NullableOrgBillingStateEntitlementAnyOf1Plan**](OrgBillingStateEntitlementAnyOf1Plan.md) |  |
**ProjectLimit** | **int32** |  |

## Methods

### NewOrgBillingStateEntitlementAnyOf1

`func NewOrgBillingStateEntitlementAnyOf1(balance NullableOrgBillingStateEntitlementAnyOf1Balance, card bool, freeCreditMicros int64, kind string, orgCapOnlyMillicents NullableFloat32, plan NullableOrgBillingStateEntitlementAnyOf1Plan, projectLimit int32, ) *OrgBillingStateEntitlementAnyOf1`

NewOrgBillingStateEntitlementAnyOf1 instantiates a new OrgBillingStateEntitlementAnyOf1 object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOrgBillingStateEntitlementAnyOf1WithDefaults

`func NewOrgBillingStateEntitlementAnyOf1WithDefaults() *OrgBillingStateEntitlementAnyOf1`

NewOrgBillingStateEntitlementAnyOf1WithDefaults instantiates a new OrgBillingStateEntitlementAnyOf1 object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBalance

`func (o *OrgBillingStateEntitlementAnyOf1) GetBalance() OrgBillingStateEntitlementAnyOf1Balance`

GetBalance returns the Balance field if non-nil, zero value otherwise.

### GetBalanceOk

`func (o *OrgBillingStateEntitlementAnyOf1) GetBalanceOk() (*OrgBillingStateEntitlementAnyOf1Balance, bool)`

GetBalanceOk returns a tuple with the Balance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBalance

`func (o *OrgBillingStateEntitlementAnyOf1) SetBalance(v OrgBillingStateEntitlementAnyOf1Balance)`

SetBalance sets Balance field to given value.


### SetBalanceNil

`func (o *OrgBillingStateEntitlementAnyOf1) SetBalanceNil(b bool)`

 SetBalanceNil sets the value for Balance to be an explicit nil

### UnsetBalance
`func (o *OrgBillingStateEntitlementAnyOf1) UnsetBalance()`

UnsetBalance ensures that no value is present for Balance, not even an explicit nil
### GetCard

`func (o *OrgBillingStateEntitlementAnyOf1) GetCard() bool`

GetCard returns the Card field if non-nil, zero value otherwise.

### GetCardOk

`func (o *OrgBillingStateEntitlementAnyOf1) GetCardOk() (*bool, bool)`

GetCardOk returns a tuple with the Card field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCard

`func (o *OrgBillingStateEntitlementAnyOf1) SetCard(v bool)`

SetCard sets Card field to given value.


### GetFreeCreditMicros

`func (o *OrgBillingStateEntitlementAnyOf1) GetFreeCreditMicros() int64`

GetFreeCreditMicros returns the FreeCreditMicros field if non-nil, zero value otherwise.

### GetFreeCreditMicrosOk

`func (o *OrgBillingStateEntitlementAnyOf1) GetFreeCreditMicrosOk() (*int64, bool)`

GetFreeCreditMicrosOk returns a tuple with the FreeCreditMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreeCreditMicros

`func (o *OrgBillingStateEntitlementAnyOf1) SetFreeCreditMicros(v int64)`

SetFreeCreditMicros sets FreeCreditMicros field to given value.


### GetFreeCreditOffered

`func (o *OrgBillingStateEntitlementAnyOf1) GetFreeCreditOffered() bool`

GetFreeCreditOffered returns the FreeCreditOffered field if non-nil, zero value otherwise.

### GetFreeCreditOfferedOk

`func (o *OrgBillingStateEntitlementAnyOf1) GetFreeCreditOfferedOk() (*bool, bool)`

GetFreeCreditOfferedOk returns a tuple with the FreeCreditOffered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreeCreditOffered

`func (o *OrgBillingStateEntitlementAnyOf1) SetFreeCreditOffered(v bool)`

SetFreeCreditOffered sets FreeCreditOffered field to given value.

### HasFreeCreditOffered

`func (o *OrgBillingStateEntitlementAnyOf1) HasFreeCreditOffered() bool`

HasFreeCreditOffered returns a boolean if a field has been set.

### GetKind

`func (o *OrgBillingStateEntitlementAnyOf1) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *OrgBillingStateEntitlementAnyOf1) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *OrgBillingStateEntitlementAnyOf1) SetKind(v string)`

SetKind sets Kind field to given value.


### GetOrgCapOnlyMillicents

`func (o *OrgBillingStateEntitlementAnyOf1) GetOrgCapOnlyMillicents() float32`

GetOrgCapOnlyMillicents returns the OrgCapOnlyMillicents field if non-nil, zero value otherwise.

### GetOrgCapOnlyMillicentsOk

`func (o *OrgBillingStateEntitlementAnyOf1) GetOrgCapOnlyMillicentsOk() (*float32, bool)`

GetOrgCapOnlyMillicentsOk returns a tuple with the OrgCapOnlyMillicents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgCapOnlyMillicents

`func (o *OrgBillingStateEntitlementAnyOf1) SetOrgCapOnlyMillicents(v float32)`

SetOrgCapOnlyMillicents sets OrgCapOnlyMillicents field to given value.


### SetOrgCapOnlyMillicentsNil

`func (o *OrgBillingStateEntitlementAnyOf1) SetOrgCapOnlyMillicentsNil(b bool)`

 SetOrgCapOnlyMillicentsNil sets the value for OrgCapOnlyMillicents to be an explicit nil

### UnsetOrgCapOnlyMillicents
`func (o *OrgBillingStateEntitlementAnyOf1) UnsetOrgCapOnlyMillicents()`

UnsetOrgCapOnlyMillicents ensures that no value is present for OrgCapOnlyMillicents, not even an explicit nil
### GetPlan

`func (o *OrgBillingStateEntitlementAnyOf1) GetPlan() OrgBillingStateEntitlementAnyOf1Plan`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *OrgBillingStateEntitlementAnyOf1) GetPlanOk() (*OrgBillingStateEntitlementAnyOf1Plan, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *OrgBillingStateEntitlementAnyOf1) SetPlan(v OrgBillingStateEntitlementAnyOf1Plan)`

SetPlan sets Plan field to given value.


### SetPlanNil

`func (o *OrgBillingStateEntitlementAnyOf1) SetPlanNil(b bool)`

 SetPlanNil sets the value for Plan to be an explicit nil

### UnsetPlan
`func (o *OrgBillingStateEntitlementAnyOf1) UnsetPlan()`

UnsetPlan ensures that no value is present for Plan, not even an explicit nil
### GetProjectLimit

`func (o *OrgBillingStateEntitlementAnyOf1) GetProjectLimit() int32`

GetProjectLimit returns the ProjectLimit field if non-nil, zero value otherwise.

### GetProjectLimitOk

`func (o *OrgBillingStateEntitlementAnyOf1) GetProjectLimitOk() (*int32, bool)`

GetProjectLimitOk returns a tuple with the ProjectLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectLimit

`func (o *OrgBillingStateEntitlementAnyOf1) SetProjectLimit(v int32)`

SetProjectLimit sets ProjectLimit field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


