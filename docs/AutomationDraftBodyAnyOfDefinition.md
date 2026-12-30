# AutomationDraftBodyAnyOfDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExecutionIdentity** | Pointer to [**AutomationDetailResponseDraftDefinitionExecutionIdentity**](AutomationDetailResponseDraftDefinitionExecutionIdentity.md) |  | [optional]
**ProjectId** | **string** |  |
**Steps** | [**[]AutomationDetailResponseDraftDefinitionStepsInner**](AutomationDetailResponseDraftDefinitionStepsInner.md) |  |
**Trigger** | [**AutomationDetailResponseDraftDefinitionTrigger**](AutomationDetailResponseDraftDefinitionTrigger.md) |  |
**Version** | **float32** |  |

## Methods

### NewAutomationDraftBodyAnyOfDefinition

`func NewAutomationDraftBodyAnyOfDefinition(projectId string, steps []AutomationDetailResponseDraftDefinitionStepsInner, trigger AutomationDetailResponseDraftDefinitionTrigger, version float32, ) *AutomationDraftBodyAnyOfDefinition`

NewAutomationDraftBodyAnyOfDefinition instantiates a new AutomationDraftBodyAnyOfDefinition object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDraftBodyAnyOfDefinitionWithDefaults

`func NewAutomationDraftBodyAnyOfDefinitionWithDefaults() *AutomationDraftBodyAnyOfDefinition`

NewAutomationDraftBodyAnyOfDefinitionWithDefaults instantiates a new AutomationDraftBodyAnyOfDefinition object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetExecutionIdentity

`func (o *AutomationDraftBodyAnyOfDefinition) GetExecutionIdentity() AutomationDetailResponseDraftDefinitionExecutionIdentity`

GetExecutionIdentity returns the ExecutionIdentity field if non-nil, zero value otherwise.

### GetExecutionIdentityOk

`func (o *AutomationDraftBodyAnyOfDefinition) GetExecutionIdentityOk() (*AutomationDetailResponseDraftDefinitionExecutionIdentity, bool)`

GetExecutionIdentityOk returns a tuple with the ExecutionIdentity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionIdentity

`func (o *AutomationDraftBodyAnyOfDefinition) SetExecutionIdentity(v AutomationDetailResponseDraftDefinitionExecutionIdentity)`

SetExecutionIdentity sets ExecutionIdentity field to given value.

### HasExecutionIdentity

`func (o *AutomationDraftBodyAnyOfDefinition) HasExecutionIdentity() bool`

HasExecutionIdentity returns a boolean if a field has been set.

### GetProjectId

`func (o *AutomationDraftBodyAnyOfDefinition) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *AutomationDraftBodyAnyOfDefinition) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *AutomationDraftBodyAnyOfDefinition) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetSteps

`func (o *AutomationDraftBodyAnyOfDefinition) GetSteps() []AutomationDetailResponseDraftDefinitionStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *AutomationDraftBodyAnyOfDefinition) GetStepsOk() (*[]AutomationDetailResponseDraftDefinitionStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *AutomationDraftBodyAnyOfDefinition) SetSteps(v []AutomationDetailResponseDraftDefinitionStepsInner)`

SetSteps sets Steps field to given value.


### GetTrigger

`func (o *AutomationDraftBodyAnyOfDefinition) GetTrigger() AutomationDetailResponseDraftDefinitionTrigger`

GetTrigger returns the Trigger field if non-nil, zero value otherwise.

### GetTriggerOk

`func (o *AutomationDraftBodyAnyOfDefinition) GetTriggerOk() (*AutomationDetailResponseDraftDefinitionTrigger, bool)`

GetTriggerOk returns a tuple with the Trigger field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrigger

`func (o *AutomationDraftBodyAnyOfDefinition) SetTrigger(v AutomationDetailResponseDraftDefinitionTrigger)`

SetTrigger sets Trigger field to given value.


### GetVersion

`func (o *AutomationDraftBodyAnyOfDefinition) GetVersion() float32`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *AutomationDraftBodyAnyOfDefinition) GetVersionOk() (*float32, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *AutomationDraftBodyAnyOfDefinition) SetVersion(v float32)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


