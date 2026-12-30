# AutomationPreviewBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Definition** | [**AutomationDraftBodyAnyOfDefinition**](AutomationDraftBodyAnyOfDefinition.md) |  |
**Fixtures** | Pointer to **map[string]interface{}** |  | [optional]
**Sample** | **interface{}** |  |

## Methods

### NewAutomationPreviewBody

`func NewAutomationPreviewBody(definition AutomationDraftBodyAnyOfDefinition, sample interface{}, ) *AutomationPreviewBody`

NewAutomationPreviewBody instantiates a new AutomationPreviewBody object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationPreviewBodyWithDefaults

`func NewAutomationPreviewBodyWithDefaults() *AutomationPreviewBody`

NewAutomationPreviewBodyWithDefaults instantiates a new AutomationPreviewBody object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDefinition

`func (o *AutomationPreviewBody) GetDefinition() AutomationDraftBodyAnyOfDefinition`

GetDefinition returns the Definition field if non-nil, zero value otherwise.

### GetDefinitionOk

`func (o *AutomationPreviewBody) GetDefinitionOk() (*AutomationDraftBodyAnyOfDefinition, bool)`

GetDefinitionOk returns a tuple with the Definition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinition

`func (o *AutomationPreviewBody) SetDefinition(v AutomationDraftBodyAnyOfDefinition)`

SetDefinition sets Definition field to given value.


### GetFixtures

`func (o *AutomationPreviewBody) GetFixtures() map[string]interface{}`

GetFixtures returns the Fixtures field if non-nil, zero value otherwise.

### GetFixturesOk

`func (o *AutomationPreviewBody) GetFixturesOk() (*map[string]interface{}, bool)`

GetFixturesOk returns a tuple with the Fixtures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixtures

`func (o *AutomationPreviewBody) SetFixtures(v map[string]interface{})`

SetFixtures sets Fixtures field to given value.

### HasFixtures

`func (o *AutomationPreviewBody) HasFixtures() bool`

HasFixtures returns a boolean if a field has been set.

### GetSample

`func (o *AutomationPreviewBody) GetSample() interface{}`

GetSample returns the Sample field if non-nil, zero value otherwise.

### GetSampleOk

`func (o *AutomationPreviewBody) GetSampleOk() (*interface{}, bool)`

GetSampleOk returns a tuple with the Sample field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSample

`func (o *AutomationPreviewBody) SetSample(v interface{})`

SetSample sets Sample field to given value.


### SetSampleNil

`func (o *AutomationPreviewBody) SetSampleNil(b bool)`

 SetSampleNil sets the value for Sample to be an explicit nil

### UnsetSample
`func (o *AutomationPreviewBody) UnsetSample()`

UnsetSample ensures that no value is present for Sample, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


