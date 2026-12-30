# WorkspaceUsage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ByDay** | [**[]WorkspaceUsageByDayInner**](WorkspaceUsageByDayInner.md) |  |
**ByModel** | [**[]WorkspaceUsageByModelInner**](WorkspaceUsageByModelInner.md) |  |
**ByProject** | [**[]WorkspaceUsageByProjectInner**](WorkspaceUsageByProjectInner.md) |  |
**Credit** | [**NullableOrgBillingStateCredit**](OrgBillingStateCredit.md) |  |
**Entitlement** | [**OrgBillingStateEntitlement**](OrgBillingStateEntitlement.md) |  |
**Runs** | [**[]WorkspaceUsageRunsInner**](WorkspaceUsageRunsInner.md) |  |
**Since** | **string** |  |
**Totals** | [**WorkspaceUsageTotals**](WorkspaceUsageTotals.md) |  |
**Vectors** | [**WorkspaceUsageVectors**](WorkspaceUsageVectors.md) |  |
**WalletRefusal** | **NullableString** | The code the billing guard would refuse a cloud start with now, from the same rule: &#x60;card_required&#x60; (no card), &#x60;prepaid_credit_used&#x60; (no credit left) or &#x60;usage_limit&#x60; (the workspace&#39;s own monthly cap is reached). Null when it would take the work, and for an internal workspace or an entitlement that could not be read. |

## Methods

### NewWorkspaceUsage

`func NewWorkspaceUsage(byDay []WorkspaceUsageByDayInner, byModel []WorkspaceUsageByModelInner, byProject []WorkspaceUsageByProjectInner, credit NullableOrgBillingStateCredit, entitlement OrgBillingStateEntitlement, runs []WorkspaceUsageRunsInner, since string, totals WorkspaceUsageTotals, vectors WorkspaceUsageVectors, walletRefusal NullableString, ) *WorkspaceUsage`

NewWorkspaceUsage instantiates a new WorkspaceUsage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWorkspaceUsageWithDefaults

`func NewWorkspaceUsageWithDefaults() *WorkspaceUsage`

NewWorkspaceUsageWithDefaults instantiates a new WorkspaceUsage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetByDay

`func (o *WorkspaceUsage) GetByDay() []WorkspaceUsageByDayInner`

GetByDay returns the ByDay field if non-nil, zero value otherwise.

### GetByDayOk

`func (o *WorkspaceUsage) GetByDayOk() (*[]WorkspaceUsageByDayInner, bool)`

GetByDayOk returns a tuple with the ByDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByDay

`func (o *WorkspaceUsage) SetByDay(v []WorkspaceUsageByDayInner)`

SetByDay sets ByDay field to given value.


### GetByModel

`func (o *WorkspaceUsage) GetByModel() []WorkspaceUsageByModelInner`

GetByModel returns the ByModel field if non-nil, zero value otherwise.

### GetByModelOk

`func (o *WorkspaceUsage) GetByModelOk() (*[]WorkspaceUsageByModelInner, bool)`

GetByModelOk returns a tuple with the ByModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByModel

`func (o *WorkspaceUsage) SetByModel(v []WorkspaceUsageByModelInner)`

SetByModel sets ByModel field to given value.


### GetByProject

`func (o *WorkspaceUsage) GetByProject() []WorkspaceUsageByProjectInner`

GetByProject returns the ByProject field if non-nil, zero value otherwise.

### GetByProjectOk

`func (o *WorkspaceUsage) GetByProjectOk() (*[]WorkspaceUsageByProjectInner, bool)`

GetByProjectOk returns a tuple with the ByProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByProject

`func (o *WorkspaceUsage) SetByProject(v []WorkspaceUsageByProjectInner)`

SetByProject sets ByProject field to given value.


### GetCredit

`func (o *WorkspaceUsage) GetCredit() OrgBillingStateCredit`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *WorkspaceUsage) GetCreditOk() (*OrgBillingStateCredit, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *WorkspaceUsage) SetCredit(v OrgBillingStateCredit)`

SetCredit sets Credit field to given value.


### SetCreditNil

`func (o *WorkspaceUsage) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *WorkspaceUsage) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetEntitlement

`func (o *WorkspaceUsage) GetEntitlement() OrgBillingStateEntitlement`

GetEntitlement returns the Entitlement field if non-nil, zero value otherwise.

### GetEntitlementOk

`func (o *WorkspaceUsage) GetEntitlementOk() (*OrgBillingStateEntitlement, bool)`

GetEntitlementOk returns a tuple with the Entitlement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntitlement

`func (o *WorkspaceUsage) SetEntitlement(v OrgBillingStateEntitlement)`

SetEntitlement sets Entitlement field to given value.


### GetRuns

`func (o *WorkspaceUsage) GetRuns() []WorkspaceUsageRunsInner`

GetRuns returns the Runs field if non-nil, zero value otherwise.

### GetRunsOk

`func (o *WorkspaceUsage) GetRunsOk() (*[]WorkspaceUsageRunsInner, bool)`

GetRunsOk returns a tuple with the Runs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuns

`func (o *WorkspaceUsage) SetRuns(v []WorkspaceUsageRunsInner)`

SetRuns sets Runs field to given value.


### GetSince

`func (o *WorkspaceUsage) GetSince() string`

GetSince returns the Since field if non-nil, zero value otherwise.

### GetSinceOk

`func (o *WorkspaceUsage) GetSinceOk() (*string, bool)`

GetSinceOk returns a tuple with the Since field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSince

`func (o *WorkspaceUsage) SetSince(v string)`

SetSince sets Since field to given value.


### GetTotals

`func (o *WorkspaceUsage) GetTotals() WorkspaceUsageTotals`

GetTotals returns the Totals field if non-nil, zero value otherwise.

### GetTotalsOk

`func (o *WorkspaceUsage) GetTotalsOk() (*WorkspaceUsageTotals, bool)`

GetTotalsOk returns a tuple with the Totals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotals

`func (o *WorkspaceUsage) SetTotals(v WorkspaceUsageTotals)`

SetTotals sets Totals field to given value.


### GetVectors

`func (o *WorkspaceUsage) GetVectors() WorkspaceUsageVectors`

GetVectors returns the Vectors field if non-nil, zero value otherwise.

### GetVectorsOk

`func (o *WorkspaceUsage) GetVectorsOk() (*WorkspaceUsageVectors, bool)`

GetVectorsOk returns a tuple with the Vectors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVectors

`func (o *WorkspaceUsage) SetVectors(v WorkspaceUsageVectors)`

SetVectors sets Vectors field to given value.


### GetWalletRefusal

`func (o *WorkspaceUsage) GetWalletRefusal() string`

GetWalletRefusal returns the WalletRefusal field if non-nil, zero value otherwise.

### GetWalletRefusalOk

`func (o *WorkspaceUsage) GetWalletRefusalOk() (*string, bool)`

GetWalletRefusalOk returns a tuple with the WalletRefusal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWalletRefusal

`func (o *WorkspaceUsage) SetWalletRefusal(v string)`

SetWalletRefusal sets WalletRefusal field to given value.


### SetWalletRefusalNil

`func (o *WorkspaceUsage) SetWalletRefusalNil(b bool)`

 SetWalletRefusalNil sets the value for WalletRefusal to be an explicit nil

### UnsetWalletRefusal
`func (o *WorkspaceUsage) UnsetWalletRefusal()`

UnsetWalletRefusal ensures that no value is present for WalletRefusal, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


