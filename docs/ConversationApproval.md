# ConversationApproval

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Aloud** | Pointer to **bool** |  | [optional]
**Always** | Pointer to [**ConversationApprovalAlways**](ConversationApprovalAlways.md) |  | [optional]
**Approved** | **bool** |  |
**ChatId** | **string** |  |
**CurrentFrame** | Pointer to [**ConversationApprovalCurrentFrame**](ConversationApprovalCurrentFrame.md) |  | [optional]
**Reason** | Pointer to **string** |  | [optional]
**Spoken** | Pointer to **string** |  | [optional]

## Methods

### NewConversationApproval

`func NewConversationApproval(approved bool, chatId string, ) *ConversationApproval`

NewConversationApproval instantiates a new ConversationApproval object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConversationApprovalWithDefaults

`func NewConversationApprovalWithDefaults() *ConversationApproval`

NewConversationApprovalWithDefaults instantiates a new ConversationApproval object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAloud

`func (o *ConversationApproval) GetAloud() bool`

GetAloud returns the Aloud field if non-nil, zero value otherwise.

### GetAloudOk

`func (o *ConversationApproval) GetAloudOk() (*bool, bool)`

GetAloudOk returns a tuple with the Aloud field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAloud

`func (o *ConversationApproval) SetAloud(v bool)`

SetAloud sets Aloud field to given value.

### HasAloud

`func (o *ConversationApproval) HasAloud() bool`

HasAloud returns a boolean if a field has been set.

### GetAlways

`func (o *ConversationApproval) GetAlways() ConversationApprovalAlways`

GetAlways returns the Always field if non-nil, zero value otherwise.

### GetAlwaysOk

`func (o *ConversationApproval) GetAlwaysOk() (*ConversationApprovalAlways, bool)`

GetAlwaysOk returns a tuple with the Always field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlways

`func (o *ConversationApproval) SetAlways(v ConversationApprovalAlways)`

SetAlways sets Always field to given value.

### HasAlways

`func (o *ConversationApproval) HasAlways() bool`

HasAlways returns a boolean if a field has been set.

### GetApproved

`func (o *ConversationApproval) GetApproved() bool`

GetApproved returns the Approved field if non-nil, zero value otherwise.

### GetApprovedOk

`func (o *ConversationApproval) GetApprovedOk() (*bool, bool)`

GetApprovedOk returns a tuple with the Approved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApproved

`func (o *ConversationApproval) SetApproved(v bool)`

SetApproved sets Approved field to given value.


### GetChatId

`func (o *ConversationApproval) GetChatId() string`

GetChatId returns the ChatId field if non-nil, zero value otherwise.

### GetChatIdOk

`func (o *ConversationApproval) GetChatIdOk() (*string, bool)`

GetChatIdOk returns a tuple with the ChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatId

`func (o *ConversationApproval) SetChatId(v string)`

SetChatId sets ChatId field to given value.


### GetCurrentFrame

`func (o *ConversationApproval) GetCurrentFrame() ConversationApprovalCurrentFrame`

GetCurrentFrame returns the CurrentFrame field if non-nil, zero value otherwise.

### GetCurrentFrameOk

`func (o *ConversationApproval) GetCurrentFrameOk() (*ConversationApprovalCurrentFrame, bool)`

GetCurrentFrameOk returns a tuple with the CurrentFrame field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentFrame

`func (o *ConversationApproval) SetCurrentFrame(v ConversationApprovalCurrentFrame)`

SetCurrentFrame sets CurrentFrame field to given value.

### HasCurrentFrame

`func (o *ConversationApproval) HasCurrentFrame() bool`

HasCurrentFrame returns a boolean if a field has been set.

### GetReason

`func (o *ConversationApproval) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ConversationApproval) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ConversationApproval) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *ConversationApproval) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetSpoken

`func (o *ConversationApproval) GetSpoken() string`

GetSpoken returns the Spoken field if non-nil, zero value otherwise.

### GetSpokenOk

`func (o *ConversationApproval) GetSpokenOk() (*string, bool)`

GetSpokenOk returns a tuple with the Spoken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpoken

`func (o *ConversationApproval) SetSpoken(v string)`

SetSpoken sets Spoken field to given value.

### HasSpoken

`func (o *ConversationApproval) HasSpoken() bool`

HasSpoken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


