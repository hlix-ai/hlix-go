# AutomationDetailResponseDraftDefinitionStepsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Bindings** | [**map[string]AutomationDetailResponseDraftDefinitionStepsInnerBindingsValue**](AutomationDetailResponseDraftDefinitionStepsInnerBindingsValue.md) |  |
**CapabilityId** | **string** |  |
**Condition** | Pointer to [**AutomationDetailResponseDraftDefinitionStepsInnerCondition**](AutomationDetailResponseDraftDefinitionStepsInnerCondition.md) |  | [optional]
**Id** | **string** |  |
**ProjectId** | Pointer to **string** |  | [optional]
**ResultFields** | Pointer to [**map[string]AutomationDetailResponseDraftDefinitionStepsInnerResultFieldsValue**](AutomationDetailResponseDraftDefinitionStepsInnerResultFieldsValue.md) |  | [optional]
**SchemaDigest** | Pointer to **string** |  | [optional]
**Target** | Pointer to [**AutomationDetailResponseDraftDefinitionStepsInnerTarget**](AutomationDetailResponseDraftDefinitionStepsInnerTarget.md) |  | [optional]
**Version** | **int32** |  |

## Methods

### NewAutomationDetailResponseDraftDefinitionStepsInner

`func NewAutomationDetailResponseDraftDefinitionStepsInner(bindings map[string]AutomationDetailResponseDraftDefinitionStepsInnerBindingsValue, capabilityId string, id string, version int32, ) *AutomationDetailResponseDraftDefinitionStepsInner`

NewAutomationDetailResponseDraftDefinitionStepsInner instantiates a new AutomationDetailResponseDraftDefinitionStepsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDetailResponseDraftDefinitionStepsInnerWithDefaults

`func NewAutomationDetailResponseDraftDefinitionStepsInnerWithDefaults() *AutomationDetailResponseDraftDefinitionStepsInner`

NewAutomationDetailResponseDraftDefinitionStepsInnerWithDefaults instantiates a new AutomationDetailResponseDraftDefinitionStepsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBindings

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetBindings() map[string]AutomationDetailResponseDraftDefinitionStepsInnerBindingsValue`

GetBindings returns the Bindings field if non-nil, zero value otherwise.

### GetBindingsOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetBindingsOk() (*map[string]AutomationDetailResponseDraftDefinitionStepsInnerBindingsValue, bool)`

GetBindingsOk returns a tuple with the Bindings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBindings

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetBindings(v map[string]AutomationDetailResponseDraftDefinitionStepsInnerBindingsValue)`

SetBindings sets Bindings field to given value.


### GetCapabilityId

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetCapabilityId() string`

GetCapabilityId returns the CapabilityId field if non-nil, zero value otherwise.

### GetCapabilityIdOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetCapabilityIdOk() (*string, bool)`

GetCapabilityIdOk returns a tuple with the CapabilityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilityId

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetCapabilityId(v string)`

SetCapabilityId sets CapabilityId field to given value.


### GetCondition

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetCondition() AutomationDetailResponseDraftDefinitionStepsInnerCondition`

GetCondition returns the Condition field if non-nil, zero value otherwise.

### GetConditionOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetConditionOk() (*AutomationDetailResponseDraftDefinitionStepsInnerCondition, bool)`

GetConditionOk returns a tuple with the Condition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCondition

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetCondition(v AutomationDetailResponseDraftDefinitionStepsInnerCondition)`

SetCondition sets Condition field to given value.

### HasCondition

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) HasCondition() bool`

HasCondition returns a boolean if a field has been set.

### GetId

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetId(v string)`

SetId sets Id field to given value.


### GetProjectId

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetResultFields

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetResultFields() map[string]AutomationDetailResponseDraftDefinitionStepsInnerResultFieldsValue`

GetResultFields returns the ResultFields field if non-nil, zero value otherwise.

### GetResultFieldsOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetResultFieldsOk() (*map[string]AutomationDetailResponseDraftDefinitionStepsInnerResultFieldsValue, bool)`

GetResultFieldsOk returns a tuple with the ResultFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResultFields

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetResultFields(v map[string]AutomationDetailResponseDraftDefinitionStepsInnerResultFieldsValue)`

SetResultFields sets ResultFields field to given value.

### HasResultFields

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) HasResultFields() bool`

HasResultFields returns a boolean if a field has been set.

### GetSchemaDigest

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetSchemaDigest() string`

GetSchemaDigest returns the SchemaDigest field if non-nil, zero value otherwise.

### GetSchemaDigestOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetSchemaDigestOk() (*string, bool)`

GetSchemaDigestOk returns a tuple with the SchemaDigest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchemaDigest

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetSchemaDigest(v string)`

SetSchemaDigest sets SchemaDigest field to given value.

### HasSchemaDigest

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) HasSchemaDigest() bool`

HasSchemaDigest returns a boolean if a field has been set.

### GetTarget

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetTarget() AutomationDetailResponseDraftDefinitionStepsInnerTarget`

GetTarget returns the Target field if non-nil, zero value otherwise.

### GetTargetOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetTargetOk() (*AutomationDetailResponseDraftDefinitionStepsInnerTarget, bool)`

GetTargetOk returns a tuple with the Target field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTarget

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetTarget(v AutomationDetailResponseDraftDefinitionStepsInnerTarget)`

SetTarget sets Target field to given value.

### HasTarget

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) HasTarget() bool`

HasTarget returns a boolean if a field has been set.

### GetVersion

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetVersion() int32`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) GetVersionOk() (*int32, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *AutomationDetailResponseDraftDefinitionStepsInner) SetVersion(v int32)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


