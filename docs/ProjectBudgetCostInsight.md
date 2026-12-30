# ProjectBudgetCostInsight

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cost** | Pointer to [**CycleDetailCost**](CycleDetailCost.md) |  | [optional]
**EstimateMicros** | Pointer to **int64** |  | [optional]
**EstimateSamples** | Pointer to **int32** |  | [optional]
**EstimateSource** | Pointer to **string** |  | [optional]
**ProjectResourceMicros** | **NullableInt64** |  |
**RunningMachines** | [**[]CycleDetailRunningMachinesInner**](CycleDetailRunningMachinesInner.md) |  |

## Methods

### NewProjectBudgetCostInsight

`func NewProjectBudgetCostInsight(projectResourceMicros NullableInt64, runningMachines []CycleDetailRunningMachinesInner, ) *ProjectBudgetCostInsight`

NewProjectBudgetCostInsight instantiates a new ProjectBudgetCostInsight object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectBudgetCostInsightWithDefaults

`func NewProjectBudgetCostInsightWithDefaults() *ProjectBudgetCostInsight`

NewProjectBudgetCostInsightWithDefaults instantiates a new ProjectBudgetCostInsight object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCost

`func (o *ProjectBudgetCostInsight) GetCost() CycleDetailCost`

GetCost returns the Cost field if non-nil, zero value otherwise.

### GetCostOk

`func (o *ProjectBudgetCostInsight) GetCostOk() (*CycleDetailCost, bool)`

GetCostOk returns a tuple with the Cost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCost

`func (o *ProjectBudgetCostInsight) SetCost(v CycleDetailCost)`

SetCost sets Cost field to given value.

### HasCost

`func (o *ProjectBudgetCostInsight) HasCost() bool`

HasCost returns a boolean if a field has been set.

### GetEstimateMicros

`func (o *ProjectBudgetCostInsight) GetEstimateMicros() int64`

GetEstimateMicros returns the EstimateMicros field if non-nil, zero value otherwise.

### GetEstimateMicrosOk

`func (o *ProjectBudgetCostInsight) GetEstimateMicrosOk() (*int64, bool)`

GetEstimateMicrosOk returns a tuple with the EstimateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateMicros

`func (o *ProjectBudgetCostInsight) SetEstimateMicros(v int64)`

SetEstimateMicros sets EstimateMicros field to given value.

### HasEstimateMicros

`func (o *ProjectBudgetCostInsight) HasEstimateMicros() bool`

HasEstimateMicros returns a boolean if a field has been set.

### GetEstimateSamples

`func (o *ProjectBudgetCostInsight) GetEstimateSamples() int32`

GetEstimateSamples returns the EstimateSamples field if non-nil, zero value otherwise.

### GetEstimateSamplesOk

`func (o *ProjectBudgetCostInsight) GetEstimateSamplesOk() (*int32, bool)`

GetEstimateSamplesOk returns a tuple with the EstimateSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSamples

`func (o *ProjectBudgetCostInsight) SetEstimateSamples(v int32)`

SetEstimateSamples sets EstimateSamples field to given value.

### HasEstimateSamples

`func (o *ProjectBudgetCostInsight) HasEstimateSamples() bool`

HasEstimateSamples returns a boolean if a field has been set.

### GetEstimateSource

`func (o *ProjectBudgetCostInsight) GetEstimateSource() string`

GetEstimateSource returns the EstimateSource field if non-nil, zero value otherwise.

### GetEstimateSourceOk

`func (o *ProjectBudgetCostInsight) GetEstimateSourceOk() (*string, bool)`

GetEstimateSourceOk returns a tuple with the EstimateSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSource

`func (o *ProjectBudgetCostInsight) SetEstimateSource(v string)`

SetEstimateSource sets EstimateSource field to given value.

### HasEstimateSource

`func (o *ProjectBudgetCostInsight) HasEstimateSource() bool`

HasEstimateSource returns a boolean if a field has been set.

### GetProjectResourceMicros

`func (o *ProjectBudgetCostInsight) GetProjectResourceMicros() int64`

GetProjectResourceMicros returns the ProjectResourceMicros field if non-nil, zero value otherwise.

### GetProjectResourceMicrosOk

`func (o *ProjectBudgetCostInsight) GetProjectResourceMicrosOk() (*int64, bool)`

GetProjectResourceMicrosOk returns a tuple with the ProjectResourceMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectResourceMicros

`func (o *ProjectBudgetCostInsight) SetProjectResourceMicros(v int64)`

SetProjectResourceMicros sets ProjectResourceMicros field to given value.


### SetProjectResourceMicrosNil

`func (o *ProjectBudgetCostInsight) SetProjectResourceMicrosNil(b bool)`

 SetProjectResourceMicrosNil sets the value for ProjectResourceMicros to be an explicit nil

### UnsetProjectResourceMicros
`func (o *ProjectBudgetCostInsight) UnsetProjectResourceMicros()`

UnsetProjectResourceMicros ensures that no value is present for ProjectResourceMicros, not even an explicit nil
### GetRunningMachines

`func (o *ProjectBudgetCostInsight) GetRunningMachines() []CycleDetailRunningMachinesInner`

GetRunningMachines returns the RunningMachines field if non-nil, zero value otherwise.

### GetRunningMachinesOk

`func (o *ProjectBudgetCostInsight) GetRunningMachinesOk() (*[]CycleDetailRunningMachinesInner, bool)`

GetRunningMachinesOk returns a tuple with the RunningMachines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunningMachines

`func (o *ProjectBudgetCostInsight) SetRunningMachines(v []CycleDetailRunningMachinesInner)`

SetRunningMachines sets RunningMachines field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


