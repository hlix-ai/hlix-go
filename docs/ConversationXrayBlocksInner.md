# ConversationXrayBlocksInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Agent** | Pointer to **string** |  | [optional]
**Cost** | [**ConversationXrayBlocksInnerCost**](ConversationXrayBlocksInnerCost.md) |  |
**DurationMs** | **NullableFloat32** |  |
**Ending** | **string** |  |
**Id** | **string** |  |
**Run** | Pointer to [**ConversationXrayBlocksInnerRun**](ConversationXrayBlocksInnerRun.md) |  | [optional]
**StartedAt** | **float32** |  |
**Steps** | [**[]ConversationXrayBlocksInnerStepsInner**](ConversationXrayBlocksInnerStepsInner.md) |  |
**Text** | **string** |  |
**ToolCharges** | Pointer to **bool** |  | [optional]
**Who** | [**NullableConversationXrayBlocksInnerWho**](ConversationXrayBlocksInnerWho.md) |  |

## Methods

### NewConversationXrayBlocksInner

`func NewConversationXrayBlocksInner(cost ConversationXrayBlocksInnerCost, durationMs NullableFloat32, ending string, id string, startedAt float32, steps []ConversationXrayBlocksInnerStepsInner, text string, who NullableConversationXrayBlocksInnerWho, ) *ConversationXrayBlocksInner`

NewConversationXrayBlocksInner instantiates a new ConversationXrayBlocksInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConversationXrayBlocksInnerWithDefaults

`func NewConversationXrayBlocksInnerWithDefaults() *ConversationXrayBlocksInner`

NewConversationXrayBlocksInnerWithDefaults instantiates a new ConversationXrayBlocksInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgent

`func (o *ConversationXrayBlocksInner) GetAgent() string`

GetAgent returns the Agent field if non-nil, zero value otherwise.

### GetAgentOk

`func (o *ConversationXrayBlocksInner) GetAgentOk() (*string, bool)`

GetAgentOk returns a tuple with the Agent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgent

`func (o *ConversationXrayBlocksInner) SetAgent(v string)`

SetAgent sets Agent field to given value.

### HasAgent

`func (o *ConversationXrayBlocksInner) HasAgent() bool`

HasAgent returns a boolean if a field has been set.

### GetCost

`func (o *ConversationXrayBlocksInner) GetCost() ConversationXrayBlocksInnerCost`

GetCost returns the Cost field if non-nil, zero value otherwise.

### GetCostOk

`func (o *ConversationXrayBlocksInner) GetCostOk() (*ConversationXrayBlocksInnerCost, bool)`

GetCostOk returns a tuple with the Cost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCost

`func (o *ConversationXrayBlocksInner) SetCost(v ConversationXrayBlocksInnerCost)`

SetCost sets Cost field to given value.


### GetDurationMs

`func (o *ConversationXrayBlocksInner) GetDurationMs() float32`

GetDurationMs returns the DurationMs field if non-nil, zero value otherwise.

### GetDurationMsOk

`func (o *ConversationXrayBlocksInner) GetDurationMsOk() (*float32, bool)`

GetDurationMsOk returns a tuple with the DurationMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMs

`func (o *ConversationXrayBlocksInner) SetDurationMs(v float32)`

SetDurationMs sets DurationMs field to given value.


### SetDurationMsNil

`func (o *ConversationXrayBlocksInner) SetDurationMsNil(b bool)`

 SetDurationMsNil sets the value for DurationMs to be an explicit nil

### UnsetDurationMs
`func (o *ConversationXrayBlocksInner) UnsetDurationMs()`

UnsetDurationMs ensures that no value is present for DurationMs, not even an explicit nil
### GetEnding

`func (o *ConversationXrayBlocksInner) GetEnding() string`

GetEnding returns the Ending field if non-nil, zero value otherwise.

### GetEndingOk

`func (o *ConversationXrayBlocksInner) GetEndingOk() (*string, bool)`

GetEndingOk returns a tuple with the Ending field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnding

`func (o *ConversationXrayBlocksInner) SetEnding(v string)`

SetEnding sets Ending field to given value.


### GetId

`func (o *ConversationXrayBlocksInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ConversationXrayBlocksInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ConversationXrayBlocksInner) SetId(v string)`

SetId sets Id field to given value.


### GetRun

`func (o *ConversationXrayBlocksInner) GetRun() ConversationXrayBlocksInnerRun`

GetRun returns the Run field if non-nil, zero value otherwise.

### GetRunOk

`func (o *ConversationXrayBlocksInner) GetRunOk() (*ConversationXrayBlocksInnerRun, bool)`

GetRunOk returns a tuple with the Run field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRun

`func (o *ConversationXrayBlocksInner) SetRun(v ConversationXrayBlocksInnerRun)`

SetRun sets Run field to given value.

### HasRun

`func (o *ConversationXrayBlocksInner) HasRun() bool`

HasRun returns a boolean if a field has been set.

### GetStartedAt

`func (o *ConversationXrayBlocksInner) GetStartedAt() float32`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *ConversationXrayBlocksInner) GetStartedAtOk() (*float32, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *ConversationXrayBlocksInner) SetStartedAt(v float32)`

SetStartedAt sets StartedAt field to given value.


### GetSteps

`func (o *ConversationXrayBlocksInner) GetSteps() []ConversationXrayBlocksInnerStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *ConversationXrayBlocksInner) GetStepsOk() (*[]ConversationXrayBlocksInnerStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *ConversationXrayBlocksInner) SetSteps(v []ConversationXrayBlocksInnerStepsInner)`

SetSteps sets Steps field to given value.


### GetText

`func (o *ConversationXrayBlocksInner) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *ConversationXrayBlocksInner) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *ConversationXrayBlocksInner) SetText(v string)`

SetText sets Text field to given value.


### GetToolCharges

`func (o *ConversationXrayBlocksInner) GetToolCharges() bool`

GetToolCharges returns the ToolCharges field if non-nil, zero value otherwise.

### GetToolChargesOk

`func (o *ConversationXrayBlocksInner) GetToolChargesOk() (*bool, bool)`

GetToolChargesOk returns a tuple with the ToolCharges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolCharges

`func (o *ConversationXrayBlocksInner) SetToolCharges(v bool)`

SetToolCharges sets ToolCharges field to given value.

### HasToolCharges

`func (o *ConversationXrayBlocksInner) HasToolCharges() bool`

HasToolCharges returns a boolean if a field has been set.

### GetWho

`func (o *ConversationXrayBlocksInner) GetWho() ConversationXrayBlocksInnerWho`

GetWho returns the Who field if non-nil, zero value otherwise.

### GetWhoOk

`func (o *ConversationXrayBlocksInner) GetWhoOk() (*ConversationXrayBlocksInnerWho, bool)`

GetWhoOk returns a tuple with the Who field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWho

`func (o *ConversationXrayBlocksInner) SetWho(v ConversationXrayBlocksInnerWho)`

SetWho sets Who field to given value.


### SetWhoNil

`func (o *ConversationXrayBlocksInner) SetWhoNil(b bool)`

 SetWhoNil sets the value for Who to be an explicit nil

### UnsetWho
`func (o *ConversationXrayBlocksInner) UnsetWho()`

UnsetWho ensures that no value is present for Who, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


