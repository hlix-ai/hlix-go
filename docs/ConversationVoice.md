# ConversationVoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChatId** | **string** |  |
**ClientGreeting** | Pointer to **bool** | The client has the selected welcome recording ready to play on connection. | [optional]
**DeviceScreen** | Pointer to **bool** | This client can handle steps on the device. Only the device can grant access. | [optional]
**Dialect** | Pointer to **string** | The Arabic the assistant speaks. Used when &#x60;language&#x60; is &#x60;ar&#x60;. &#x60;msa&#x60; (Modern Standard Arabic) when omitted. | [optional]
**Language** | **string** |  |
**OfferSdp** | **string** | WebRTC offer with audio, a data channel and an optional send-only H.264 screen track |
**Question** | Pointer to [**ConversationVoiceQuestion**](ConversationVoiceQuestion.md) |  | [optional]
**ResumeToken** | Pointer to **string** | Ticket from the previous voice answer for this chat. Omit for a new call. | [optional]
**Voice** | **string** |  |
**VoiceChange** | Pointer to **bool** | Briefly acknowledge the chosen voice when replacing a call with a resume ticket. | [optional]

## Methods

### NewConversationVoice

`func NewConversationVoice(chatId string, language string, offerSdp string, voice string, ) *ConversationVoice`

NewConversationVoice instantiates a new ConversationVoice object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConversationVoiceWithDefaults

`func NewConversationVoiceWithDefaults() *ConversationVoice`

NewConversationVoiceWithDefaults instantiates a new ConversationVoice object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChatId

`func (o *ConversationVoice) GetChatId() string`

GetChatId returns the ChatId field if non-nil, zero value otherwise.

### GetChatIdOk

`func (o *ConversationVoice) GetChatIdOk() (*string, bool)`

GetChatIdOk returns a tuple with the ChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatId

`func (o *ConversationVoice) SetChatId(v string)`

SetChatId sets ChatId field to given value.


### GetClientGreeting

`func (o *ConversationVoice) GetClientGreeting() bool`

GetClientGreeting returns the ClientGreeting field if non-nil, zero value otherwise.

### GetClientGreetingOk

`func (o *ConversationVoice) GetClientGreetingOk() (*bool, bool)`

GetClientGreetingOk returns a tuple with the ClientGreeting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientGreeting

`func (o *ConversationVoice) SetClientGreeting(v bool)`

SetClientGreeting sets ClientGreeting field to given value.

### HasClientGreeting

`func (o *ConversationVoice) HasClientGreeting() bool`

HasClientGreeting returns a boolean if a field has been set.

### GetDeviceScreen

`func (o *ConversationVoice) GetDeviceScreen() bool`

GetDeviceScreen returns the DeviceScreen field if non-nil, zero value otherwise.

### GetDeviceScreenOk

`func (o *ConversationVoice) GetDeviceScreenOk() (*bool, bool)`

GetDeviceScreenOk returns a tuple with the DeviceScreen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceScreen

`func (o *ConversationVoice) SetDeviceScreen(v bool)`

SetDeviceScreen sets DeviceScreen field to given value.

### HasDeviceScreen

`func (o *ConversationVoice) HasDeviceScreen() bool`

HasDeviceScreen returns a boolean if a field has been set.

### GetDialect

`func (o *ConversationVoice) GetDialect() string`

GetDialect returns the Dialect field if non-nil, zero value otherwise.

### GetDialectOk

`func (o *ConversationVoice) GetDialectOk() (*string, bool)`

GetDialectOk returns a tuple with the Dialect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDialect

`func (o *ConversationVoice) SetDialect(v string)`

SetDialect sets Dialect field to given value.

### HasDialect

`func (o *ConversationVoice) HasDialect() bool`

HasDialect returns a boolean if a field has been set.

### GetLanguage

`func (o *ConversationVoice) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *ConversationVoice) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *ConversationVoice) SetLanguage(v string)`

SetLanguage sets Language field to given value.


### GetOfferSdp

`func (o *ConversationVoice) GetOfferSdp() string`

GetOfferSdp returns the OfferSdp field if non-nil, zero value otherwise.

### GetOfferSdpOk

`func (o *ConversationVoice) GetOfferSdpOk() (*string, bool)`

GetOfferSdpOk returns a tuple with the OfferSdp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfferSdp

`func (o *ConversationVoice) SetOfferSdp(v string)`

SetOfferSdp sets OfferSdp field to given value.


### GetQuestion

`func (o *ConversationVoice) GetQuestion() ConversationVoiceQuestion`

GetQuestion returns the Question field if non-nil, zero value otherwise.

### GetQuestionOk

`func (o *ConversationVoice) GetQuestionOk() (*ConversationVoiceQuestion, bool)`

GetQuestionOk returns a tuple with the Question field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuestion

`func (o *ConversationVoice) SetQuestion(v ConversationVoiceQuestion)`

SetQuestion sets Question field to given value.

### HasQuestion

`func (o *ConversationVoice) HasQuestion() bool`

HasQuestion returns a boolean if a field has been set.

### GetResumeToken

`func (o *ConversationVoice) GetResumeToken() string`

GetResumeToken returns the ResumeToken field if non-nil, zero value otherwise.

### GetResumeTokenOk

`func (o *ConversationVoice) GetResumeTokenOk() (*string, bool)`

GetResumeTokenOk returns a tuple with the ResumeToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResumeToken

`func (o *ConversationVoice) SetResumeToken(v string)`

SetResumeToken sets ResumeToken field to given value.

### HasResumeToken

`func (o *ConversationVoice) HasResumeToken() bool`

HasResumeToken returns a boolean if a field has been set.

### GetVoice

`func (o *ConversationVoice) GetVoice() string`

GetVoice returns the Voice field if non-nil, zero value otherwise.

### GetVoiceOk

`func (o *ConversationVoice) GetVoiceOk() (*string, bool)`

GetVoiceOk returns a tuple with the Voice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVoice

`func (o *ConversationVoice) SetVoice(v string)`

SetVoice sets Voice field to given value.


### GetVoiceChange

`func (o *ConversationVoice) GetVoiceChange() bool`

GetVoiceChange returns the VoiceChange field if non-nil, zero value otherwise.

### GetVoiceChangeOk

`func (o *ConversationVoice) GetVoiceChangeOk() (*bool, bool)`

GetVoiceChangeOk returns a tuple with the VoiceChange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVoiceChange

`func (o *ConversationVoice) SetVoiceChange(v bool)`

SetVoiceChange sets VoiceChange field to given value.

### HasVoiceChange

`func (o *ConversationVoice) HasVoiceChange() bool`

HasVoiceChange returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


