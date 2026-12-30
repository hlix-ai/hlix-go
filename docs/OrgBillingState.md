# OrgBillingState

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActiveMeters** | [**[]OrgBillingStateActiveMetersInner**](OrgBillingStateActiveMetersInner.md) |  |
**ActiveSubscriptions** | [**[]OrgBillingStateActiveSubscriptionsInner**](OrgBillingStateActiveSubscriptionsInner.md) |  |
**Configured** | **bool** |  |
**Credit** | [**NullableOrgBillingStateCredit**](OrgBillingStateCredit.md) |  |
**Entitlement** | [**OrgBillingStateEntitlement**](OrgBillingStateEntitlement.md) |  |
**Orders** | [**[]OrgBillingStateOrdersInner**](OrgBillingStateOrdersInner.md) |  |
**PlanStarts** | [**OrgBillingStatePlanStarts**](OrgBillingStatePlanStarts.md) |  |

## Methods

### NewOrgBillingState

`func NewOrgBillingState(activeMeters []OrgBillingStateActiveMetersInner, activeSubscriptions []OrgBillingStateActiveSubscriptionsInner, configured bool, credit NullableOrgBillingStateCredit, entitlement OrgBillingStateEntitlement, orders []OrgBillingStateOrdersInner, planStarts OrgBillingStatePlanStarts, ) *OrgBillingState`

NewOrgBillingState instantiates a new OrgBillingState object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOrgBillingStateWithDefaults

`func NewOrgBillingStateWithDefaults() *OrgBillingState`

NewOrgBillingStateWithDefaults instantiates a new OrgBillingState object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActiveMeters

`func (o *OrgBillingState) GetActiveMeters() []OrgBillingStateActiveMetersInner`

GetActiveMeters returns the ActiveMeters field if non-nil, zero value otherwise.

### GetActiveMetersOk

`func (o *OrgBillingState) GetActiveMetersOk() (*[]OrgBillingStateActiveMetersInner, bool)`

GetActiveMetersOk returns a tuple with the ActiveMeters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActiveMeters

`func (o *OrgBillingState) SetActiveMeters(v []OrgBillingStateActiveMetersInner)`

SetActiveMeters sets ActiveMeters field to given value.


### GetActiveSubscriptions

`func (o *OrgBillingState) GetActiveSubscriptions() []OrgBillingStateActiveSubscriptionsInner`

GetActiveSubscriptions returns the ActiveSubscriptions field if non-nil, zero value otherwise.

### GetActiveSubscriptionsOk

`func (o *OrgBillingState) GetActiveSubscriptionsOk() (*[]OrgBillingStateActiveSubscriptionsInner, bool)`

GetActiveSubscriptionsOk returns a tuple with the ActiveSubscriptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActiveSubscriptions

`func (o *OrgBillingState) SetActiveSubscriptions(v []OrgBillingStateActiveSubscriptionsInner)`

SetActiveSubscriptions sets ActiveSubscriptions field to given value.


### GetConfigured

`func (o *OrgBillingState) GetConfigured() bool`

GetConfigured returns the Configured field if non-nil, zero value otherwise.

### GetConfiguredOk

`func (o *OrgBillingState) GetConfiguredOk() (*bool, bool)`

GetConfiguredOk returns a tuple with the Configured field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfigured

`func (o *OrgBillingState) SetConfigured(v bool)`

SetConfigured sets Configured field to given value.


### GetCredit

`func (o *OrgBillingState) GetCredit() OrgBillingStateCredit`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *OrgBillingState) GetCreditOk() (*OrgBillingStateCredit, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *OrgBillingState) SetCredit(v OrgBillingStateCredit)`

SetCredit sets Credit field to given value.


### SetCreditNil

`func (o *OrgBillingState) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *OrgBillingState) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetEntitlement

`func (o *OrgBillingState) GetEntitlement() OrgBillingStateEntitlement`

GetEntitlement returns the Entitlement field if non-nil, zero value otherwise.

### GetEntitlementOk

`func (o *OrgBillingState) GetEntitlementOk() (*OrgBillingStateEntitlement, bool)`

GetEntitlementOk returns a tuple with the Entitlement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntitlement

`func (o *OrgBillingState) SetEntitlement(v OrgBillingStateEntitlement)`

SetEntitlement sets Entitlement field to given value.


### GetOrders

`func (o *OrgBillingState) GetOrders() []OrgBillingStateOrdersInner`

GetOrders returns the Orders field if non-nil, zero value otherwise.

### GetOrdersOk

`func (o *OrgBillingState) GetOrdersOk() (*[]OrgBillingStateOrdersInner, bool)`

GetOrdersOk returns a tuple with the Orders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrders

`func (o *OrgBillingState) SetOrders(v []OrgBillingStateOrdersInner)`

SetOrders sets Orders field to given value.


### GetPlanStarts

`func (o *OrgBillingState) GetPlanStarts() OrgBillingStatePlanStarts`

GetPlanStarts returns the PlanStarts field if non-nil, zero value otherwise.

### GetPlanStartsOk

`func (o *OrgBillingState) GetPlanStartsOk() (*OrgBillingStatePlanStarts, bool)`

GetPlanStartsOk returns a tuple with the PlanStarts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlanStarts

`func (o *OrgBillingState) SetPlanStarts(v OrgBillingStatePlanStarts)`

SetPlanStarts sets PlanStarts field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


