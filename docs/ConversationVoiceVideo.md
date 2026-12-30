# ConversationVoiceVideo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChatId** | **string** |  |
**ResumeToken** | **string** | Ticket from the voice answer of the running call. |
**Sharing** | **bool** | True when the caller starts sharing the screen or camera in the call, false when they stop. |

## Methods

### NewConversationVoiceVideo

`func NewConversationVoiceVideo(chatId string, resumeToken string, sharing bool, ) *ConversationVoiceVideo`

NewConversationVoiceVideo instantiates a new ConversationVoiceVideo object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConversationVoiceVideoWithDefaults

`func NewConversationVoiceVideoWithDefaults() *ConversationVoiceVideo`

NewConversationVoiceVideoWithDefaults instantiates a new ConversationVoiceVideo object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChatId

`func (o *ConversationVoiceVideo) GetChatId() string`

GetChatId returns the ChatId field if non-nil, zero value otherwise.

### GetChatIdOk

`func (o *ConversationVoiceVideo) GetChatIdOk() (*string, bool)`

GetChatIdOk returns a tuple with the ChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatId

`func (o *ConversationVoiceVideo) SetChatId(v string)`

SetChatId sets ChatId field to given value.


### GetResumeToken

`func (o *ConversationVoiceVideo) GetResumeToken() string`

GetResumeToken returns the ResumeToken field if non-nil, zero value otherwise.

### GetResumeTokenOk

`func (o *ConversationVoiceVideo) GetResumeTokenOk() (*string, bool)`

GetResumeTokenOk returns a tuple with the ResumeToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResumeToken

`func (o *ConversationVoiceVideo) SetResumeToken(v string)`

SetResumeToken sets ResumeToken field to given value.


### GetSharing

`func (o *ConversationVoiceVideo) GetSharing() bool`

GetSharing returns the Sharing field if non-nil, zero value otherwise.

### GetSharingOk

`func (o *ConversationVoiceVideo) GetSharingOk() (*bool, bool)`

GetSharingOk returns a tuple with the Sharing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharing

`func (o *ConversationVoiceVideo) SetSharing(v bool)`

SetSharing sets Sharing field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


