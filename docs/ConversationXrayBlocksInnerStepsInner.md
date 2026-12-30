# ConversationXrayBlocksInnerStepsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Details** | Pointer to [**ConversationXrayBlocksInnerStepsInnerDetails**](ConversationXrayBlocksInnerStepsInnerDetails.md) |  | [optional]
**DurationMs** | **NullableFloat32** |  |
**Failed** | Pointer to **bool** |  | [optional]
**Id** | **string** |  |
**Kind** | **string** |  |
**Question** | Pointer to **bool** |  | [optional]
**StartedAt** | **NullableFloat32** |  |
**Tool** | Pointer to **string** |  | [optional]
**Waiting** | Pointer to **bool** |  | [optional]

## Methods

### NewConversationXrayBlocksInnerStepsInner

`func NewConversationXrayBlocksInnerStepsInner(durationMs NullableFloat32, id string, kind string, startedAt NullableFloat32, ) *ConversationXrayBlocksInnerStepsInner`

NewConversationXrayBlocksInnerStepsInner instantiates a new ConversationXrayBlocksInnerStepsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConversationXrayBlocksInnerStepsInnerWithDefaults

`func NewConversationXrayBlocksInnerStepsInnerWithDefaults() *ConversationXrayBlocksInnerStepsInner`

NewConversationXrayBlocksInnerStepsInnerWithDefaults instantiates a new ConversationXrayBlocksInnerStepsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDetails

`func (o *ConversationXrayBlocksInnerStepsInner) GetDetails() ConversationXrayBlocksInnerStepsInnerDetails`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetDetailsOk() (*ConversationXrayBlocksInnerStepsInnerDetails, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *ConversationXrayBlocksInnerStepsInner) SetDetails(v ConversationXrayBlocksInnerStepsInnerDetails)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *ConversationXrayBlocksInnerStepsInner) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetDurationMs

`func (o *ConversationXrayBlocksInnerStepsInner) GetDurationMs() float32`

GetDurationMs returns the DurationMs field if non-nil, zero value otherwise.

### GetDurationMsOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetDurationMsOk() (*float32, bool)`

GetDurationMsOk returns a tuple with the DurationMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMs

`func (o *ConversationXrayBlocksInnerStepsInner) SetDurationMs(v float32)`

SetDurationMs sets DurationMs field to given value.


### SetDurationMsNil

`func (o *ConversationXrayBlocksInnerStepsInner) SetDurationMsNil(b bool)`

 SetDurationMsNil sets the value for DurationMs to be an explicit nil

### UnsetDurationMs
`func (o *ConversationXrayBlocksInnerStepsInner) UnsetDurationMs()`

UnsetDurationMs ensures that no value is present for DurationMs, not even an explicit nil
### GetFailed

`func (o *ConversationXrayBlocksInnerStepsInner) GetFailed() bool`

GetFailed returns the Failed field if non-nil, zero value otherwise.

### GetFailedOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetFailedOk() (*bool, bool)`

GetFailedOk returns a tuple with the Failed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailed

`func (o *ConversationXrayBlocksInnerStepsInner) SetFailed(v bool)`

SetFailed sets Failed field to given value.

### HasFailed

`func (o *ConversationXrayBlocksInnerStepsInner) HasFailed() bool`

HasFailed returns a boolean if a field has been set.

### GetId

`func (o *ConversationXrayBlocksInnerStepsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ConversationXrayBlocksInnerStepsInner) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *ConversationXrayBlocksInnerStepsInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ConversationXrayBlocksInnerStepsInner) SetKind(v string)`

SetKind sets Kind field to given value.


### GetQuestion

`func (o *ConversationXrayBlocksInnerStepsInner) GetQuestion() bool`

GetQuestion returns the Question field if non-nil, zero value otherwise.

### GetQuestionOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetQuestionOk() (*bool, bool)`

GetQuestionOk returns a tuple with the Question field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuestion

`func (o *ConversationXrayBlocksInnerStepsInner) SetQuestion(v bool)`

SetQuestion sets Question field to given value.

### HasQuestion

`func (o *ConversationXrayBlocksInnerStepsInner) HasQuestion() bool`

HasQuestion returns a boolean if a field has been set.

### GetStartedAt

`func (o *ConversationXrayBlocksInnerStepsInner) GetStartedAt() float32`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetStartedAtOk() (*float32, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *ConversationXrayBlocksInnerStepsInner) SetStartedAt(v float32)`

SetStartedAt sets StartedAt field to given value.


### SetStartedAtNil

`func (o *ConversationXrayBlocksInnerStepsInner) SetStartedAtNil(b bool)`

 SetStartedAtNil sets the value for StartedAt to be an explicit nil

### UnsetStartedAt
`func (o *ConversationXrayBlocksInnerStepsInner) UnsetStartedAt()`

UnsetStartedAt ensures that no value is present for StartedAt, not even an explicit nil
### GetTool

`func (o *ConversationXrayBlocksInnerStepsInner) GetTool() string`

GetTool returns the Tool field if non-nil, zero value otherwise.

### GetToolOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetToolOk() (*string, bool)`

GetToolOk returns a tuple with the Tool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTool

`func (o *ConversationXrayBlocksInnerStepsInner) SetTool(v string)`

SetTool sets Tool field to given value.

### HasTool

`func (o *ConversationXrayBlocksInnerStepsInner) HasTool() bool`

HasTool returns a boolean if a field has been set.

### GetWaiting

`func (o *ConversationXrayBlocksInnerStepsInner) GetWaiting() bool`

GetWaiting returns the Waiting field if non-nil, zero value otherwise.

### GetWaitingOk

`func (o *ConversationXrayBlocksInnerStepsInner) GetWaitingOk() (*bool, bool)`

GetWaitingOk returns a tuple with the Waiting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaiting

`func (o *ConversationXrayBlocksInnerStepsInner) SetWaiting(v bool)`

SetWaiting sets Waiting field to given value.

### HasWaiting

`func (o *ConversationXrayBlocksInnerStepsInner) HasWaiting() bool`

HasWaiting returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


