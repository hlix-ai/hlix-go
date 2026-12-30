# AutomationDetailResponseDraftDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExecutionIdentity** | [**AutomationDetailResponseDraftDefinitionExecutionIdentity**](AutomationDetailResponseDraftDefinitionExecutionIdentity.md) |  |
**ProjectId** | **string** |  |
**Steps** | [**[]AutomationDetailResponseDraftDefinitionStepsInner**](AutomationDetailResponseDraftDefinitionStepsInner.md) |  |
**Trigger** | [**AutomationDetailResponseDraftDefinitionTrigger**](AutomationDetailResponseDraftDefinitionTrigger.md) |  |
**Version** | **float32** |  |

## Methods

### NewAutomationDetailResponseDraftDefinition

`func NewAutomationDetailResponseDraftDefinition(executionIdentity AutomationDetailResponseDraftDefinitionExecutionIdentity, projectId string, steps []AutomationDetailResponseDraftDefinitionStepsInner, trigger AutomationDetailResponseDraftDefinitionTrigger, version float32, ) *AutomationDetailResponseDraftDefinition`

NewAutomationDetailResponseDraftDefinition instantiates a new AutomationDetailResponseDraftDefinition object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDetailResponseDraftDefinitionWithDefaults

`func NewAutomationDetailResponseDraftDefinitionWithDefaults() *AutomationDetailResponseDraftDefinition`

NewAutomationDetailResponseDraftDefinitionWithDefaults instantiates a new AutomationDetailResponseDraftDefinition object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetExecutionIdentity

`func (o *AutomationDetailResponseDraftDefinition) GetExecutionIdentity() AutomationDetailResponseDraftDefinitionExecutionIdentity`

GetExecutionIdentity returns the ExecutionIdentity field if non-nil, zero value otherwise.

### GetExecutionIdentityOk

`func (o *AutomationDetailResponseDraftDefinition) GetExecutionIdentityOk() (*AutomationDetailResponseDraftDefinitionExecutionIdentity, bool)`

GetExecutionIdentityOk returns a tuple with the ExecutionIdentity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionIdentity

`func (o *AutomationDetailResponseDraftDefinition) SetExecutionIdentity(v AutomationDetailResponseDraftDefinitionExecutionIdentity)`

SetExecutionIdentity sets ExecutionIdentity field to given value.


### GetProjectId

`func (o *AutomationDetailResponseDraftDefinition) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *AutomationDetailResponseDraftDefinition) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *AutomationDetailResponseDraftDefinition) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetSteps

`func (o *AutomationDetailResponseDraftDefinition) GetSteps() []AutomationDetailResponseDraftDefinitionStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *AutomationDetailResponseDraftDefinition) GetStepsOk() (*[]AutomationDetailResponseDraftDefinitionStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *AutomationDetailResponseDraftDefinition) SetSteps(v []AutomationDetailResponseDraftDefinitionStepsInner)`

SetSteps sets Steps field to given value.


### GetTrigger

`func (o *AutomationDetailResponseDraftDefinition) GetTrigger() AutomationDetailResponseDraftDefinitionTrigger`

GetTrigger returns the Trigger field if non-nil, zero value otherwise.

### GetTriggerOk

`func (o *AutomationDetailResponseDraftDefinition) GetTriggerOk() (*AutomationDetailResponseDraftDefinitionTrigger, bool)`

GetTriggerOk returns a tuple with the Trigger field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrigger

`func (o *AutomationDetailResponseDraftDefinition) SetTrigger(v AutomationDetailResponseDraftDefinitionTrigger)`

SetTrigger sets Trigger field to given value.


### GetVersion

`func (o *AutomationDetailResponseDraftDefinition) GetVersion() float32`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *AutomationDetailResponseDraftDefinition) GetVersionOk() (*float32, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *AutomationDetailResponseDraftDefinition) SetVersion(v float32)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


