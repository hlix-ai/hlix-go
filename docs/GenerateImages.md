# GenerateImages

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AspectRatio** | Pointer to **string** |  | [optional]
**N** | Pointer to **int32** |  | [optional]
**ProjectId** | Pointer to **string** |  | [optional]
**Prompt** | **string** |  |
**Resolution** | Pointer to **string** |  | [optional]
**Topic** | Pointer to **string** | A short plain label for what this is, a few words, for example \&quot;Athan audio\&quot;. Pass the same &#x60;topic&#x60; on every call that makes another version of the same thing (another voice, another model, another wording): they are kept together as versions of one request. Omit it for a one-off. | [optional]
**UseWorkspaceBrand** | Pointer to **bool** |  | [optional]

## Methods

### NewGenerateImages

`func NewGenerateImages(prompt string, ) *GenerateImages`

NewGenerateImages instantiates a new GenerateImages object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewGenerateImagesWithDefaults

`func NewGenerateImagesWithDefaults() *GenerateImages`

NewGenerateImagesWithDefaults instantiates a new GenerateImages object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAspectRatio

`func (o *GenerateImages) GetAspectRatio() string`

GetAspectRatio returns the AspectRatio field if non-nil, zero value otherwise.

### GetAspectRatioOk

`func (o *GenerateImages) GetAspectRatioOk() (*string, bool)`

GetAspectRatioOk returns a tuple with the AspectRatio field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAspectRatio

`func (o *GenerateImages) SetAspectRatio(v string)`

SetAspectRatio sets AspectRatio field to given value.

### HasAspectRatio

`func (o *GenerateImages) HasAspectRatio() bool`

HasAspectRatio returns a boolean if a field has been set.

### GetN

`func (o *GenerateImages) GetN() int32`

GetN returns the N field if non-nil, zero value otherwise.

### GetNOk

`func (o *GenerateImages) GetNOk() (*int32, bool)`

GetNOk returns a tuple with the N field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetN

`func (o *GenerateImages) SetN(v int32)`

SetN sets N field to given value.

### HasN

`func (o *GenerateImages) HasN() bool`

HasN returns a boolean if a field has been set.

### GetProjectId

`func (o *GenerateImages) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *GenerateImages) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *GenerateImages) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *GenerateImages) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetPrompt

`func (o *GenerateImages) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *GenerateImages) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *GenerateImages) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetResolution

`func (o *GenerateImages) GetResolution() string`

GetResolution returns the Resolution field if non-nil, zero value otherwise.

### GetResolutionOk

`func (o *GenerateImages) GetResolutionOk() (*string, bool)`

GetResolutionOk returns a tuple with the Resolution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolution

`func (o *GenerateImages) SetResolution(v string)`

SetResolution sets Resolution field to given value.

### HasResolution

`func (o *GenerateImages) HasResolution() bool`

HasResolution returns a boolean if a field has been set.

### GetTopic

`func (o *GenerateImages) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *GenerateImages) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *GenerateImages) SetTopic(v string)`

SetTopic sets Topic field to given value.

### HasTopic

`func (o *GenerateImages) HasTopic() bool`

HasTopic returns a boolean if a field has been set.

### GetUseWorkspaceBrand

`func (o *GenerateImages) GetUseWorkspaceBrand() bool`

GetUseWorkspaceBrand returns the UseWorkspaceBrand field if non-nil, zero value otherwise.

### GetUseWorkspaceBrandOk

`func (o *GenerateImages) GetUseWorkspaceBrandOk() (*bool, bool)`

GetUseWorkspaceBrandOk returns a tuple with the UseWorkspaceBrand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseWorkspaceBrand

`func (o *GenerateImages) SetUseWorkspaceBrand(v bool)`

SetUseWorkspaceBrand sets UseWorkspaceBrand field to given value.

### HasUseWorkspaceBrand

`func (o *GenerateImages) HasUseWorkspaceBrand() bool`

HasUseWorkspaceBrand returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


