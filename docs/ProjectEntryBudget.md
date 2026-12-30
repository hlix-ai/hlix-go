# ProjectEntryBudget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CostInsight** | Pointer to [**ProjectBudgetCostInsight**](ProjectBudgetCostInsight.md) |  | [optional]
**Defaults** | [**ProjectBudgetDefaults**](ProjectBudgetDefaults.md) |  |
**Effective** | [**ProjectBudgetEffective**](ProjectBudgetEffective.md) |  |
**EstimatedCostRuns** | **int32** |  |
**Overrides** | [**ProjectBudgetOverrides**](ProjectBudgetOverrides.md) |  |
**SpendIsEnforced** | **bool** |  |
**SpendToDateMicros** | **int64** |  |
**TotalAgentSpendMicros** | **int64** |  |
**UnknownCostRuns** | **int32** |  |

## Methods

### NewProjectEntryBudget

`func NewProjectEntryBudget(defaults ProjectBudgetDefaults, effective ProjectBudgetEffective, estimatedCostRuns int32, overrides ProjectBudgetOverrides, spendIsEnforced bool, spendToDateMicros int64, totalAgentSpendMicros int64, unknownCostRuns int32, ) *ProjectEntryBudget`

NewProjectEntryBudget instantiates a new ProjectEntryBudget object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectEntryBudgetWithDefaults

`func NewProjectEntryBudgetWithDefaults() *ProjectEntryBudget`

NewProjectEntryBudgetWithDefaults instantiates a new ProjectEntryBudget object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCostInsight

`func (o *ProjectEntryBudget) GetCostInsight() ProjectBudgetCostInsight`

GetCostInsight returns the CostInsight field if non-nil, zero value otherwise.

### GetCostInsightOk

`func (o *ProjectEntryBudget) GetCostInsightOk() (*ProjectBudgetCostInsight, bool)`

GetCostInsightOk returns a tuple with the CostInsight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostInsight

`func (o *ProjectEntryBudget) SetCostInsight(v ProjectBudgetCostInsight)`

SetCostInsight sets CostInsight field to given value.

### HasCostInsight

`func (o *ProjectEntryBudget) HasCostInsight() bool`

HasCostInsight returns a boolean if a field has been set.

### GetDefaults

`func (o *ProjectEntryBudget) GetDefaults() ProjectBudgetDefaults`

GetDefaults returns the Defaults field if non-nil, zero value otherwise.

### GetDefaultsOk

`func (o *ProjectEntryBudget) GetDefaultsOk() (*ProjectBudgetDefaults, bool)`

GetDefaultsOk returns a tuple with the Defaults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaults

`func (o *ProjectEntryBudget) SetDefaults(v ProjectBudgetDefaults)`

SetDefaults sets Defaults field to given value.


### GetEffective

`func (o *ProjectEntryBudget) GetEffective() ProjectBudgetEffective`

GetEffective returns the Effective field if non-nil, zero value otherwise.

### GetEffectiveOk

`func (o *ProjectEntryBudget) GetEffectiveOk() (*ProjectBudgetEffective, bool)`

GetEffectiveOk returns a tuple with the Effective field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffective

`func (o *ProjectEntryBudget) SetEffective(v ProjectBudgetEffective)`

SetEffective sets Effective field to given value.


### GetEstimatedCostRuns

`func (o *ProjectEntryBudget) GetEstimatedCostRuns() int32`

GetEstimatedCostRuns returns the EstimatedCostRuns field if non-nil, zero value otherwise.

### GetEstimatedCostRunsOk

`func (o *ProjectEntryBudget) GetEstimatedCostRunsOk() (*int32, bool)`

GetEstimatedCostRunsOk returns a tuple with the EstimatedCostRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimatedCostRuns

`func (o *ProjectEntryBudget) SetEstimatedCostRuns(v int32)`

SetEstimatedCostRuns sets EstimatedCostRuns field to given value.


### GetOverrides

`func (o *ProjectEntryBudget) GetOverrides() ProjectBudgetOverrides`

GetOverrides returns the Overrides field if non-nil, zero value otherwise.

### GetOverridesOk

`func (o *ProjectEntryBudget) GetOverridesOk() (*ProjectBudgetOverrides, bool)`

GetOverridesOk returns a tuple with the Overrides field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverrides

`func (o *ProjectEntryBudget) SetOverrides(v ProjectBudgetOverrides)`

SetOverrides sets Overrides field to given value.


### GetSpendIsEnforced

`func (o *ProjectEntryBudget) GetSpendIsEnforced() bool`

GetSpendIsEnforced returns the SpendIsEnforced field if non-nil, zero value otherwise.

### GetSpendIsEnforcedOk

`func (o *ProjectEntryBudget) GetSpendIsEnforcedOk() (*bool, bool)`

GetSpendIsEnforcedOk returns a tuple with the SpendIsEnforced field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpendIsEnforced

`func (o *ProjectEntryBudget) SetSpendIsEnforced(v bool)`

SetSpendIsEnforced sets SpendIsEnforced field to given value.


### GetSpendToDateMicros

`func (o *ProjectEntryBudget) GetSpendToDateMicros() int64`

GetSpendToDateMicros returns the SpendToDateMicros field if non-nil, zero value otherwise.

### GetSpendToDateMicrosOk

`func (o *ProjectEntryBudget) GetSpendToDateMicrosOk() (*int64, bool)`

GetSpendToDateMicrosOk returns a tuple with the SpendToDateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpendToDateMicros

`func (o *ProjectEntryBudget) SetSpendToDateMicros(v int64)`

SetSpendToDateMicros sets SpendToDateMicros field to given value.


### GetTotalAgentSpendMicros

`func (o *ProjectEntryBudget) GetTotalAgentSpendMicros() int64`

GetTotalAgentSpendMicros returns the TotalAgentSpendMicros field if non-nil, zero value otherwise.

### GetTotalAgentSpendMicrosOk

`func (o *ProjectEntryBudget) GetTotalAgentSpendMicrosOk() (*int64, bool)`

GetTotalAgentSpendMicrosOk returns a tuple with the TotalAgentSpendMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalAgentSpendMicros

`func (o *ProjectEntryBudget) SetTotalAgentSpendMicros(v int64)`

SetTotalAgentSpendMicros sets TotalAgentSpendMicros field to given value.


### GetUnknownCostRuns

`func (o *ProjectEntryBudget) GetUnknownCostRuns() int32`

GetUnknownCostRuns returns the UnknownCostRuns field if non-nil, zero value otherwise.

### GetUnknownCostRunsOk

`func (o *ProjectEntryBudget) GetUnknownCostRunsOk() (*int32, bool)`

GetUnknownCostRunsOk returns a tuple with the UnknownCostRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnknownCostRuns

`func (o *ProjectEntryBudget) SetUnknownCostRuns(v int32)`

SetUnknownCostRuns sets UnknownCostRuns field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


