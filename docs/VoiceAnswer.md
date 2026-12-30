# VoiceAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AnswerSdp** | **string** |  |
**Gift** | Pointer to **bool** | Present when the call runs on the person&#39;s free minutes: nothing is charged, and the card offer is shown when it ends. | [optional] [default to true]
**ResumeToken** | **string** | Use on the next offer when reconnecting the active call. Keep in memory only. |

## Methods

### NewVoiceAnswer

`func NewVoiceAnswer(answerSdp string, resumeToken string, ) *VoiceAnswer`

NewVoiceAnswer instantiates a new VoiceAnswer object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewVoiceAnswerWithDefaults

`func NewVoiceAnswerWithDefaults() *VoiceAnswer`

NewVoiceAnswerWithDefaults instantiates a new VoiceAnswer object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAnswerSdp

`func (o *VoiceAnswer) GetAnswerSdp() string`

GetAnswerSdp returns the AnswerSdp field if non-nil, zero value otherwise.

### GetAnswerSdpOk

`func (o *VoiceAnswer) GetAnswerSdpOk() (*string, bool)`

GetAnswerSdpOk returns a tuple with the AnswerSdp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswerSdp

`func (o *VoiceAnswer) SetAnswerSdp(v string)`

SetAnswerSdp sets AnswerSdp field to given value.


### GetGift

`func (o *VoiceAnswer) GetGift() bool`

GetGift returns the Gift field if non-nil, zero value otherwise.

### GetGiftOk

`func (o *VoiceAnswer) GetGiftOk() (*bool, bool)`

GetGiftOk returns a tuple with the Gift field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGift

`func (o *VoiceAnswer) SetGift(v bool)`

SetGift sets Gift field to given value.

### HasGift

`func (o *VoiceAnswer) HasGift() bool`

HasGift returns a boolean if a field has been set.

### GetResumeToken

`func (o *VoiceAnswer) GetResumeToken() string`

GetResumeToken returns the ResumeToken field if non-nil, zero value otherwise.

### GetResumeTokenOk

`func (o *VoiceAnswer) GetResumeTokenOk() (*string, bool)`

GetResumeTokenOk returns a tuple with the ResumeToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResumeToken

`func (o *VoiceAnswer) SetResumeToken(v string)`

SetResumeToken sets ResumeToken field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


