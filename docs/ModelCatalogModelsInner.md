# ModelCatalogModelsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AliasTarget** | Pointer to **string** |  | [optional]
**Capabilities** | Pointer to [**ModelCatalogModelsInnerCapabilities**](ModelCatalogModelsInnerCapabilities.md) |  | [optional]
**ContextWindow** | **float32** |  |
**Created** | **float32** |  |
**Fit** | Pointer to [**ModelCatalogModelsInnerFit**](ModelCatalogModelsInnerFit.md) |  | [optional]
**Identifier** | **string** |  |
**IntelligenceIndex** | Pointer to **float32** |  | [optional]
**Makes** | Pointer to **[]string** |  | [optional]
**Media** | Pointer to [**ModelCatalogModelsInnerMedia**](ModelCatalogModelsInnerMedia.md) |  | [optional]
**Name** | **string** |  |
**Recommended** | Pointer to **bool** |  | [optional]

## Methods

### NewModelCatalogModelsInner

`func NewModelCatalogModelsInner(contextWindow float32, created float32, identifier string, name string, ) *ModelCatalogModelsInner`

NewModelCatalogModelsInner instantiates a new ModelCatalogModelsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewModelCatalogModelsInnerWithDefaults

`func NewModelCatalogModelsInnerWithDefaults() *ModelCatalogModelsInner`

NewModelCatalogModelsInnerWithDefaults instantiates a new ModelCatalogModelsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAliasTarget

`func (o *ModelCatalogModelsInner) GetAliasTarget() string`

GetAliasTarget returns the AliasTarget field if non-nil, zero value otherwise.

### GetAliasTargetOk

`func (o *ModelCatalogModelsInner) GetAliasTargetOk() (*string, bool)`

GetAliasTargetOk returns a tuple with the AliasTarget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAliasTarget

`func (o *ModelCatalogModelsInner) SetAliasTarget(v string)`

SetAliasTarget sets AliasTarget field to given value.

### HasAliasTarget

`func (o *ModelCatalogModelsInner) HasAliasTarget() bool`

HasAliasTarget returns a boolean if a field has been set.

### GetCapabilities

`func (o *ModelCatalogModelsInner) GetCapabilities() ModelCatalogModelsInnerCapabilities`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *ModelCatalogModelsInner) GetCapabilitiesOk() (*ModelCatalogModelsInnerCapabilities, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *ModelCatalogModelsInner) SetCapabilities(v ModelCatalogModelsInnerCapabilities)`

SetCapabilities sets Capabilities field to given value.

### HasCapabilities

`func (o *ModelCatalogModelsInner) HasCapabilities() bool`

HasCapabilities returns a boolean if a field has been set.

### GetContextWindow

`func (o *ModelCatalogModelsInner) GetContextWindow() float32`

GetContextWindow returns the ContextWindow field if non-nil, zero value otherwise.

### GetContextWindowOk

`func (o *ModelCatalogModelsInner) GetContextWindowOk() (*float32, bool)`

GetContextWindowOk returns a tuple with the ContextWindow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContextWindow

`func (o *ModelCatalogModelsInner) SetContextWindow(v float32)`

SetContextWindow sets ContextWindow field to given value.


### GetCreated

`func (o *ModelCatalogModelsInner) GetCreated() float32`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *ModelCatalogModelsInner) GetCreatedOk() (*float32, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *ModelCatalogModelsInner) SetCreated(v float32)`

SetCreated sets Created field to given value.


### GetFit

`func (o *ModelCatalogModelsInner) GetFit() ModelCatalogModelsInnerFit`

GetFit returns the Fit field if non-nil, zero value otherwise.

### GetFitOk

`func (o *ModelCatalogModelsInner) GetFitOk() (*ModelCatalogModelsInnerFit, bool)`

GetFitOk returns a tuple with the Fit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFit

`func (o *ModelCatalogModelsInner) SetFit(v ModelCatalogModelsInnerFit)`

SetFit sets Fit field to given value.

### HasFit

`func (o *ModelCatalogModelsInner) HasFit() bool`

HasFit returns a boolean if a field has been set.

### GetIdentifier

`func (o *ModelCatalogModelsInner) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *ModelCatalogModelsInner) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *ModelCatalogModelsInner) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.


### GetIntelligenceIndex

`func (o *ModelCatalogModelsInner) GetIntelligenceIndex() float32`

GetIntelligenceIndex returns the IntelligenceIndex field if non-nil, zero value otherwise.

### GetIntelligenceIndexOk

`func (o *ModelCatalogModelsInner) GetIntelligenceIndexOk() (*float32, bool)`

GetIntelligenceIndexOk returns a tuple with the IntelligenceIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntelligenceIndex

`func (o *ModelCatalogModelsInner) SetIntelligenceIndex(v float32)`

SetIntelligenceIndex sets IntelligenceIndex field to given value.

### HasIntelligenceIndex

`func (o *ModelCatalogModelsInner) HasIntelligenceIndex() bool`

HasIntelligenceIndex returns a boolean if a field has been set.

### GetMakes

`func (o *ModelCatalogModelsInner) GetMakes() []string`

GetMakes returns the Makes field if non-nil, zero value otherwise.

### GetMakesOk

`func (o *ModelCatalogModelsInner) GetMakesOk() (*[]string, bool)`

GetMakesOk returns a tuple with the Makes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMakes

`func (o *ModelCatalogModelsInner) SetMakes(v []string)`

SetMakes sets Makes field to given value.

### HasMakes

`func (o *ModelCatalogModelsInner) HasMakes() bool`

HasMakes returns a boolean if a field has been set.

### GetMedia

`func (o *ModelCatalogModelsInner) GetMedia() ModelCatalogModelsInnerMedia`

GetMedia returns the Media field if non-nil, zero value otherwise.

### GetMediaOk

`func (o *ModelCatalogModelsInner) GetMediaOk() (*ModelCatalogModelsInnerMedia, bool)`

GetMediaOk returns a tuple with the Media field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedia

`func (o *ModelCatalogModelsInner) SetMedia(v ModelCatalogModelsInnerMedia)`

SetMedia sets Media field to given value.

### HasMedia

`func (o *ModelCatalogModelsInner) HasMedia() bool`

HasMedia returns a boolean if a field has been set.

### GetName

`func (o *ModelCatalogModelsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ModelCatalogModelsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ModelCatalogModelsInner) SetName(v string)`

SetName sets Name field to given value.


### GetRecommended

`func (o *ModelCatalogModelsInner) GetRecommended() bool`

GetRecommended returns the Recommended field if non-nil, zero value otherwise.

### GetRecommendedOk

`func (o *ModelCatalogModelsInner) GetRecommendedOk() (*bool, bool)`

GetRecommendedOk returns a tuple with the Recommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommended

`func (o *ModelCatalogModelsInner) SetRecommended(v bool)`

SetRecommended sets Recommended field to given value.

### HasRecommended

`func (o *ModelCatalogModelsInner) HasRecommended() bool`

HasRecommended returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


