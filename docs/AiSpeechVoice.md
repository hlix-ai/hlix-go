# AiSpeechVoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  |
**Name** | **string** |  |
**Requested** | Pointer to **string** |  | [optional]
**UsedDefault** | **bool** |  |

## Methods

### NewAiSpeechVoice

`func NewAiSpeechVoice(id string, name string, usedDefault bool, ) *AiSpeechVoice`

NewAiSpeechVoice instantiates a new AiSpeechVoice object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAiSpeechVoiceWithDefaults

`func NewAiSpeechVoiceWithDefaults() *AiSpeechVoice`

NewAiSpeechVoiceWithDefaults instantiates a new AiSpeechVoice object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetId

`func (o *AiSpeechVoice) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AiSpeechVoice) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AiSpeechVoice) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *AiSpeechVoice) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AiSpeechVoice) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AiSpeechVoice) SetName(v string)`

SetName sets Name field to given value.


### GetRequested

`func (o *AiSpeechVoice) GetRequested() string`

GetRequested returns the Requested field if non-nil, zero value otherwise.

### GetRequestedOk

`func (o *AiSpeechVoice) GetRequestedOk() (*string, bool)`

GetRequestedOk returns a tuple with the Requested field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequested

`func (o *AiSpeechVoice) SetRequested(v string)`

SetRequested sets Requested field to given value.

### HasRequested

`func (o *AiSpeechVoice) HasRequested() bool`

HasRequested returns a boolean if a field has been set.

### GetUsedDefault

`func (o *AiSpeechVoice) GetUsedDefault() bool`

GetUsedDefault returns the UsedDefault field if non-nil, zero value otherwise.

### GetUsedDefaultOk

`func (o *AiSpeechVoice) GetUsedDefaultOk() (*bool, bool)`

GetUsedDefaultOk returns a tuple with the UsedDefault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedDefault

`func (o *AiSpeechVoice) SetUsedDefault(v bool)`

SetUsedDefault sets UsedDefault field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


