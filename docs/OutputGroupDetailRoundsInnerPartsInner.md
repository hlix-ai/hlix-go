# OutputGroupDetailRoundsInnerPartsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Bytes** | **NullableInt32** |  |
**CreatedAt** | **int32** |  |
**DurationSeconds** | **NullableFloat32** |  |
**HasFile** | **bool** | The part has a stored file, opened through &#x60;GET …/outputs/:id/file&#x60;. |
**HasPoster** | **bool** | A video has a still frame, opened through &#x60;GET …/outputs/:id/poster&#x60;. |
**Height** | **NullableInt32** |  |
**Id** | **string** |  |
**Kind** | **string** |  |
**MediaType** | **NullableString** |  |
**Model** | **NullableString** |  |
**Name** | **string** | A readable file name made from the request&#39;s words, its version and its media type; the name a download is saved under. |
**Prompt** | **NullableString** | What was asked for this part, in full; only the request&#39;s detail read carries it. |
**RequestKey** | **string** | The request the part belongs to, &#x60;&lt;kind&gt;:&lt;ref&gt;&#x60;. |
**Round** | **int32** | The version of the request (the delivery round of a service request). |
**Sha256** | **NullableString** |  |
**Text** | **NullableString** | The words of a text, link or data part. |
**Voice** | **NullableString** | The voice of a speech part. |
**Width** | **NullableInt32** |  |

## Methods

### NewOutputGroupDetailRoundsInnerPartsInner

`func NewOutputGroupDetailRoundsInnerPartsInner(bytes NullableInt32, createdAt int32, durationSeconds NullableFloat32, hasFile bool, hasPoster bool, height NullableInt32, id string, kind string, mediaType NullableString, model NullableString, name string, prompt NullableString, requestKey string, round int32, sha256 NullableString, text NullableString, voice NullableString, width NullableInt32, ) *OutputGroupDetailRoundsInnerPartsInner`

NewOutputGroupDetailRoundsInnerPartsInner instantiates a new OutputGroupDetailRoundsInnerPartsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOutputGroupDetailRoundsInnerPartsInnerWithDefaults

`func NewOutputGroupDetailRoundsInnerPartsInnerWithDefaults() *OutputGroupDetailRoundsInnerPartsInner`

NewOutputGroupDetailRoundsInnerPartsInnerWithDefaults instantiates a new OutputGroupDetailRoundsInnerPartsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBytes

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetBytes() int32`

GetBytes returns the Bytes field if non-nil, zero value otherwise.

### GetBytesOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetBytesOk() (*int32, bool)`

GetBytesOk returns a tuple with the Bytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytes

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetBytes(v int32)`

SetBytes sets Bytes field to given value.


### SetBytesNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetBytesNil(b bool)`

 SetBytesNil sets the value for Bytes to be an explicit nil

### UnsetBytes
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetBytes()`

UnsetBytes ensures that no value is present for Bytes, not even an explicit nil
### GetCreatedAt

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.


### GetDurationSeconds

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetDurationSeconds() float32`

GetDurationSeconds returns the DurationSeconds field if non-nil, zero value otherwise.

### GetDurationSecondsOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetDurationSecondsOk() (*float32, bool)`

GetDurationSecondsOk returns a tuple with the DurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSeconds

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetDurationSeconds(v float32)`

SetDurationSeconds sets DurationSeconds field to given value.


### SetDurationSecondsNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetDurationSecondsNil(b bool)`

 SetDurationSecondsNil sets the value for DurationSeconds to be an explicit nil

### UnsetDurationSeconds
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetDurationSeconds()`

UnsetDurationSeconds ensures that no value is present for DurationSeconds, not even an explicit nil
### GetHasFile

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetHasFile() bool`

GetHasFile returns the HasFile field if non-nil, zero value otherwise.

### GetHasFileOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetHasFileOk() (*bool, bool)`

GetHasFileOk returns a tuple with the HasFile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasFile

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetHasFile(v bool)`

SetHasFile sets HasFile field to given value.


### GetHasPoster

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetHasPoster() bool`

GetHasPoster returns the HasPoster field if non-nil, zero value otherwise.

### GetHasPosterOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetHasPosterOk() (*bool, bool)`

GetHasPosterOk returns a tuple with the HasPoster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPoster

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetHasPoster(v bool)`

SetHasPoster sets HasPoster field to given value.


### GetHeight

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetHeight() int32`

GetHeight returns the Height field if non-nil, zero value otherwise.

### GetHeightOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetHeightOk() (*int32, bool)`

GetHeightOk returns a tuple with the Height field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeight

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetHeight(v int32)`

SetHeight sets Height field to given value.


### SetHeightNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetHeightNil(b bool)`

 SetHeightNil sets the value for Height to be an explicit nil

### UnsetHeight
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetHeight()`

UnsetHeight ensures that no value is present for Height, not even an explicit nil
### GetId

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetKind(v string)`

SetKind sets Kind field to given value.


### GetMediaType

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetMediaType() string`

GetMediaType returns the MediaType field if non-nil, zero value otherwise.

### GetMediaTypeOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetMediaTypeOk() (*string, bool)`

GetMediaTypeOk returns a tuple with the MediaType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediaType

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetMediaType(v string)`

SetMediaType sets MediaType field to given value.


### SetMediaTypeNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetMediaTypeNil(b bool)`

 SetMediaTypeNil sets the value for MediaType to be an explicit nil

### UnsetMediaType
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetMediaType()`

UnsetMediaType ensures that no value is present for MediaType, not even an explicit nil
### GetModel

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetModel(v string)`

SetModel sets Model field to given value.


### SetModelNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetModelNil(b bool)`

 SetModelNil sets the value for Model to be an explicit nil

### UnsetModel
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetModel()`

UnsetModel ensures that no value is present for Model, not even an explicit nil
### GetName

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetName(v string)`

SetName sets Name field to given value.


### GetPrompt

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### SetPromptNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetPromptNil(b bool)`

 SetPromptNil sets the value for Prompt to be an explicit nil

### UnsetPrompt
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetPrompt()`

UnsetPrompt ensures that no value is present for Prompt, not even an explicit nil
### GetRequestKey

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetRequestKey() string`

GetRequestKey returns the RequestKey field if non-nil, zero value otherwise.

### GetRequestKeyOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetRequestKeyOk() (*string, bool)`

GetRequestKeyOk returns a tuple with the RequestKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestKey

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetRequestKey(v string)`

SetRequestKey sets RequestKey field to given value.


### GetRound

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetRound() int32`

GetRound returns the Round field if non-nil, zero value otherwise.

### GetRoundOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetRoundOk() (*int32, bool)`

GetRoundOk returns a tuple with the Round field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRound

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetRound(v int32)`

SetRound sets Round field to given value.


### GetSha256

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### SetSha256Nil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetSha256Nil(b bool)`

 SetSha256Nil sets the value for Sha256 to be an explicit nil

### UnsetSha256
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetSha256()`

UnsetSha256 ensures that no value is present for Sha256, not even an explicit nil
### GetText

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetText(v string)`

SetText sets Text field to given value.


### SetTextNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetVoice

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetVoice() string`

GetVoice returns the Voice field if non-nil, zero value otherwise.

### GetVoiceOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetVoiceOk() (*string, bool)`

GetVoiceOk returns a tuple with the Voice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVoice

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetVoice(v string)`

SetVoice sets Voice field to given value.


### SetVoiceNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetVoiceNil(b bool)`

 SetVoiceNil sets the value for Voice to be an explicit nil

### UnsetVoice
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetVoice()`

UnsetVoice ensures that no value is present for Voice, not even an explicit nil
### GetWidth

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetWidth() int32`

GetWidth returns the Width field if non-nil, zero value otherwise.

### GetWidthOk

`func (o *OutputGroupDetailRoundsInnerPartsInner) GetWidthOk() (*int32, bool)`

GetWidthOk returns a tuple with the Width field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidth

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetWidth(v int32)`

SetWidth sets Width field to given value.


### SetWidthNil

`func (o *OutputGroupDetailRoundsInnerPartsInner) SetWidthNil(b bool)`

 SetWidthNil sets the value for Width to be an explicit nil

### UnsetWidth
`func (o *OutputGroupDetailRoundsInnerPartsInner) UnsetWidth()`

UnsetWidth ensures that no value is present for Width, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


