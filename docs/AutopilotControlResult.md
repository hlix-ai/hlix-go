# AutopilotControlResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CycleIds** | **[]string** |  |
**Cycles** | [**[]AutopilotControlResultCyclesInner**](AutopilotControlResultCyclesInner.md) |  |

## Methods

### NewAutopilotControlResult

`func NewAutopilotControlResult(cycleIds []string, cycles []AutopilotControlResultCyclesInner, ) *AutopilotControlResult`

NewAutopilotControlResult instantiates a new AutopilotControlResult object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutopilotControlResultWithDefaults

`func NewAutopilotControlResultWithDefaults() *AutopilotControlResult`

NewAutopilotControlResultWithDefaults instantiates a new AutopilotControlResult object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCycleIds

`func (o *AutopilotControlResult) GetCycleIds() []string`

GetCycleIds returns the CycleIds field if non-nil, zero value otherwise.

### GetCycleIdsOk

`func (o *AutopilotControlResult) GetCycleIdsOk() (*[]string, bool)`

GetCycleIdsOk returns a tuple with the CycleIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleIds

`func (o *AutopilotControlResult) SetCycleIds(v []string)`

SetCycleIds sets CycleIds field to given value.


### GetCycles

`func (o *AutopilotControlResult) GetCycles() []AutopilotControlResultCyclesInner`

GetCycles returns the Cycles field if non-nil, zero value otherwise.

### GetCyclesOk

`func (o *AutopilotControlResult) GetCyclesOk() (*[]AutopilotControlResultCyclesInner, bool)`

GetCyclesOk returns a tuple with the Cycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycles

`func (o *AutopilotControlResult) SetCycles(v []AutopilotControlResultCyclesInner)`

SetCycles sets Cycles field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


