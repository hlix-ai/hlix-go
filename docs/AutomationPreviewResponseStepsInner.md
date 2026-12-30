# AutomationPreviewResponseStepsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  |
**Input** | **map[string]interface{}** |  |
**Status** | **string** |  |
**Target** | [**NullableAutomationPreviewResponseStepsInnerTarget**](AutomationPreviewResponseStepsInnerTarget.md) |  |
**Unresolved** | **[]string** |  |

## Methods

### NewAutomationPreviewResponseStepsInner

`func NewAutomationPreviewResponseStepsInner(id string, input map[string]interface{}, status string, target NullableAutomationPreviewResponseStepsInnerTarget, unresolved []string, ) *AutomationPreviewResponseStepsInner`

NewAutomationPreviewResponseStepsInner instantiates a new AutomationPreviewResponseStepsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationPreviewResponseStepsInnerWithDefaults

`func NewAutomationPreviewResponseStepsInnerWithDefaults() *AutomationPreviewResponseStepsInner`

NewAutomationPreviewResponseStepsInnerWithDefaults instantiates a new AutomationPreviewResponseStepsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetId

`func (o *AutomationPreviewResponseStepsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutomationPreviewResponseStepsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutomationPreviewResponseStepsInner) SetId(v string)`

SetId sets Id field to given value.


### GetInput

`func (o *AutomationPreviewResponseStepsInner) GetInput() map[string]interface{}`

GetInput returns the Input field if non-nil, zero value otherwise.

### GetInputOk

`func (o *AutomationPreviewResponseStepsInner) GetInputOk() (*map[string]interface{}, bool)`

GetInputOk returns a tuple with the Input field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInput

`func (o *AutomationPreviewResponseStepsInner) SetInput(v map[string]interface{})`

SetInput sets Input field to given value.


### GetStatus

`func (o *AutomationPreviewResponseStepsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AutomationPreviewResponseStepsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AutomationPreviewResponseStepsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTarget

`func (o *AutomationPreviewResponseStepsInner) GetTarget() AutomationPreviewResponseStepsInnerTarget`

GetTarget returns the Target field if non-nil, zero value otherwise.

### GetTargetOk

`func (o *AutomationPreviewResponseStepsInner) GetTargetOk() (*AutomationPreviewResponseStepsInnerTarget, bool)`

GetTargetOk returns a tuple with the Target field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTarget

`func (o *AutomationPreviewResponseStepsInner) SetTarget(v AutomationPreviewResponseStepsInnerTarget)`

SetTarget sets Target field to given value.


### SetTargetNil

`func (o *AutomationPreviewResponseStepsInner) SetTargetNil(b bool)`

 SetTargetNil sets the value for Target to be an explicit nil

### UnsetTarget
`func (o *AutomationPreviewResponseStepsInner) UnsetTarget()`

UnsetTarget ensures that no value is present for Target, not even an explicit nil
### GetUnresolved

`func (o *AutomationPreviewResponseStepsInner) GetUnresolved() []string`

GetUnresolved returns the Unresolved field if non-nil, zero value otherwise.

### GetUnresolvedOk

`func (o *AutomationPreviewResponseStepsInner) GetUnresolvedOk() (*[]string, bool)`

GetUnresolvedOk returns a tuple with the Unresolved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnresolved

`func (o *AutomationPreviewResponseStepsInner) SetUnresolved(v []string)`

SetUnresolved sets Unresolved field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


