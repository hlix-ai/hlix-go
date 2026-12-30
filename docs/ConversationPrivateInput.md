# ConversationPrivateInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cancel** | Pointer to **bool** |  | [optional]
**ChatId** | **string** |  |
**Reason** | Pointer to **string** |  | [optional]
**Value** | Pointer to **string** |  | [optional]

## Methods

### NewConversationPrivateInput

`func NewConversationPrivateInput(chatId string, ) *ConversationPrivateInput`

NewConversationPrivateInput instantiates a new ConversationPrivateInput object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConversationPrivateInputWithDefaults

`func NewConversationPrivateInputWithDefaults() *ConversationPrivateInput`

NewConversationPrivateInputWithDefaults instantiates a new ConversationPrivateInput object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCancel

`func (o *ConversationPrivateInput) GetCancel() bool`

GetCancel returns the Cancel field if non-nil, zero value otherwise.

### GetCancelOk

`func (o *ConversationPrivateInput) GetCancelOk() (*bool, bool)`

GetCancelOk returns a tuple with the Cancel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCancel

`func (o *ConversationPrivateInput) SetCancel(v bool)`

SetCancel sets Cancel field to given value.

### HasCancel

`func (o *ConversationPrivateInput) HasCancel() bool`

HasCancel returns a boolean if a field has been set.

### GetChatId

`func (o *ConversationPrivateInput) GetChatId() string`

GetChatId returns the ChatId field if non-nil, zero value otherwise.

### GetChatIdOk

`func (o *ConversationPrivateInput) GetChatIdOk() (*string, bool)`

GetChatIdOk returns a tuple with the ChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatId

`func (o *ConversationPrivateInput) SetChatId(v string)`

SetChatId sets ChatId field to given value.


### GetReason

`func (o *ConversationPrivateInput) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ConversationPrivateInput) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ConversationPrivateInput) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *ConversationPrivateInput) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetValue

`func (o *ConversationPrivateInput) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ConversationPrivateInput) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ConversationPrivateInput) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *ConversationPrivateInput) HasValue() bool`

HasValue returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


