# ConversationDeviceRun

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChatId** | **string** |  |
**Code** | Pointer to **int32** |  | [optional]
**Error** | Pointer to **string** |  | [optional]
**Stdout** | Pointer to **string** |  | [optional]

## Methods

### NewConversationDeviceRun

`func NewConversationDeviceRun(chatId string, ) *ConversationDeviceRun`

NewConversationDeviceRun instantiates a new ConversationDeviceRun object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConversationDeviceRunWithDefaults

`func NewConversationDeviceRunWithDefaults() *ConversationDeviceRun`

NewConversationDeviceRunWithDefaults instantiates a new ConversationDeviceRun object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChatId

`func (o *ConversationDeviceRun) GetChatId() string`

GetChatId returns the ChatId field if non-nil, zero value otherwise.

### GetChatIdOk

`func (o *ConversationDeviceRun) GetChatIdOk() (*string, bool)`

GetChatIdOk returns a tuple with the ChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatId

`func (o *ConversationDeviceRun) SetChatId(v string)`

SetChatId sets ChatId field to given value.


### GetCode

`func (o *ConversationDeviceRun) GetCode() int32`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ConversationDeviceRun) GetCodeOk() (*int32, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ConversationDeviceRun) SetCode(v int32)`

SetCode sets Code field to given value.

### HasCode

`func (o *ConversationDeviceRun) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetError

`func (o *ConversationDeviceRun) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ConversationDeviceRun) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ConversationDeviceRun) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ConversationDeviceRun) HasError() bool`

HasError returns a boolean if a field has been set.

### GetStdout

`func (o *ConversationDeviceRun) GetStdout() string`

GetStdout returns the Stdout field if non-nil, zero value otherwise.

### GetStdoutOk

`func (o *ConversationDeviceRun) GetStdoutOk() (*string, bool)`

GetStdoutOk returns a tuple with the Stdout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStdout

`func (o *ConversationDeviceRun) SetStdout(v string)`

SetStdout sets Stdout field to given value.

### HasStdout

`func (o *ConversationDeviceRun) HasStdout() bool`

HasStdout returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


