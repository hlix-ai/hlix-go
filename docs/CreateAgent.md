# CreateAgent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AvatarColor** | Pointer to **NullableString** |  | [optional]
**AvatarImageKey** | Pointer to **NullableString** |  | [optional]
**AvatarKey** | Pointer to **NullableString** |  | [optional]
**AvatarUrl** | Pointer to **NullableString** |  | [optional]
**BasedOnRole** | Pointer to **NullableString** |  | [optional]
**Capabilities** | Pointer to [**AgentCapabilities**](AgentCapabilities.md) |  | [optional]
**Coder** | Pointer to **NullableString** |  | [optional]
**Description** | Pointer to **NullableString** |  | [optional]
**Duty** | Pointer to **string** |  | [optional]
**Instructions** | Pointer to **NullableString** |  | [optional]
**ModelOverride** | Pointer to **NullableString** |  | [optional]
**Name** | **string** |  |
**PackNames** | Pointer to **[]string** |  | [optional]
**ProjectId** | Pointer to **NullableString** |  | [optional]
**ReviewSet** | Pointer to **string** |  | [optional]
**RouteAccountId** | Pointer to **NullableString** |  | [optional]
**RouteMode** | Pointer to **NullableString** |  | [optional]
**RouteProviderId** | Pointer to **NullableString** |  | [optional]
**RuntimeVersion** | Pointer to **NullableString** |  | [optional]
**SkillIds** | Pointer to **[]string** |  | [optional]

## Methods

### NewCreateAgent

`func NewCreateAgent(name string, ) *CreateAgent`

NewCreateAgent instantiates a new CreateAgent object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCreateAgentWithDefaults

`func NewCreateAgentWithDefaults() *CreateAgent`

NewCreateAgentWithDefaults instantiates a new CreateAgent object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAvatarColor

`func (o *CreateAgent) GetAvatarColor() string`

GetAvatarColor returns the AvatarColor field if non-nil, zero value otherwise.

### GetAvatarColorOk

`func (o *CreateAgent) GetAvatarColorOk() (*string, bool)`

GetAvatarColorOk returns a tuple with the AvatarColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarColor

`func (o *CreateAgent) SetAvatarColor(v string)`

SetAvatarColor sets AvatarColor field to given value.

### HasAvatarColor

`func (o *CreateAgent) HasAvatarColor() bool`

HasAvatarColor returns a boolean if a field has been set.

### SetAvatarColorNil

`func (o *CreateAgent) SetAvatarColorNil(b bool)`

 SetAvatarColorNil sets the value for AvatarColor to be an explicit nil

### UnsetAvatarColor
`func (o *CreateAgent) UnsetAvatarColor()`

UnsetAvatarColor ensures that no value is present for AvatarColor, not even an explicit nil
### GetAvatarImageKey

`func (o *CreateAgent) GetAvatarImageKey() string`

GetAvatarImageKey returns the AvatarImageKey field if non-nil, zero value otherwise.

### GetAvatarImageKeyOk

`func (o *CreateAgent) GetAvatarImageKeyOk() (*string, bool)`

GetAvatarImageKeyOk returns a tuple with the AvatarImageKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarImageKey

`func (o *CreateAgent) SetAvatarImageKey(v string)`

SetAvatarImageKey sets AvatarImageKey field to given value.

### HasAvatarImageKey

`func (o *CreateAgent) HasAvatarImageKey() bool`

HasAvatarImageKey returns a boolean if a field has been set.

### SetAvatarImageKeyNil

`func (o *CreateAgent) SetAvatarImageKeyNil(b bool)`

 SetAvatarImageKeyNil sets the value for AvatarImageKey to be an explicit nil

### UnsetAvatarImageKey
`func (o *CreateAgent) UnsetAvatarImageKey()`

UnsetAvatarImageKey ensures that no value is present for AvatarImageKey, not even an explicit nil
### GetAvatarKey

`func (o *CreateAgent) GetAvatarKey() string`

GetAvatarKey returns the AvatarKey field if non-nil, zero value otherwise.

### GetAvatarKeyOk

`func (o *CreateAgent) GetAvatarKeyOk() (*string, bool)`

GetAvatarKeyOk returns a tuple with the AvatarKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarKey

`func (o *CreateAgent) SetAvatarKey(v string)`

SetAvatarKey sets AvatarKey field to given value.

### HasAvatarKey

`func (o *CreateAgent) HasAvatarKey() bool`

HasAvatarKey returns a boolean if a field has been set.

### SetAvatarKeyNil

`func (o *CreateAgent) SetAvatarKeyNil(b bool)`

 SetAvatarKeyNil sets the value for AvatarKey to be an explicit nil

### UnsetAvatarKey
`func (o *CreateAgent) UnsetAvatarKey()`

UnsetAvatarKey ensures that no value is present for AvatarKey, not even an explicit nil
### GetAvatarUrl

`func (o *CreateAgent) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *CreateAgent) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *CreateAgent) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.

### HasAvatarUrl

`func (o *CreateAgent) HasAvatarUrl() bool`

HasAvatarUrl returns a boolean if a field has been set.

### SetAvatarUrlNil

`func (o *CreateAgent) SetAvatarUrlNil(b bool)`

 SetAvatarUrlNil sets the value for AvatarUrl to be an explicit nil

### UnsetAvatarUrl
`func (o *CreateAgent) UnsetAvatarUrl()`

UnsetAvatarUrl ensures that no value is present for AvatarUrl, not even an explicit nil
### GetBasedOnRole

`func (o *CreateAgent) GetBasedOnRole() string`

GetBasedOnRole returns the BasedOnRole field if non-nil, zero value otherwise.

### GetBasedOnRoleOk

`func (o *CreateAgent) GetBasedOnRoleOk() (*string, bool)`

GetBasedOnRoleOk returns a tuple with the BasedOnRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasedOnRole

`func (o *CreateAgent) SetBasedOnRole(v string)`

SetBasedOnRole sets BasedOnRole field to given value.

### HasBasedOnRole

`func (o *CreateAgent) HasBasedOnRole() bool`

HasBasedOnRole returns a boolean if a field has been set.

### SetBasedOnRoleNil

`func (o *CreateAgent) SetBasedOnRoleNil(b bool)`

 SetBasedOnRoleNil sets the value for BasedOnRole to be an explicit nil

### UnsetBasedOnRole
`func (o *CreateAgent) UnsetBasedOnRole()`

UnsetBasedOnRole ensures that no value is present for BasedOnRole, not even an explicit nil
### GetCapabilities

`func (o *CreateAgent) GetCapabilities() AgentCapabilities`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *CreateAgent) GetCapabilitiesOk() (*AgentCapabilities, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *CreateAgent) SetCapabilities(v AgentCapabilities)`

SetCapabilities sets Capabilities field to given value.

### HasCapabilities

`func (o *CreateAgent) HasCapabilities() bool`

HasCapabilities returns a boolean if a field has been set.

### GetCoder

`func (o *CreateAgent) GetCoder() string`

GetCoder returns the Coder field if non-nil, zero value otherwise.

### GetCoderOk

`func (o *CreateAgent) GetCoderOk() (*string, bool)`

GetCoderOk returns a tuple with the Coder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoder

`func (o *CreateAgent) SetCoder(v string)`

SetCoder sets Coder field to given value.

### HasCoder

`func (o *CreateAgent) HasCoder() bool`

HasCoder returns a boolean if a field has been set.

### SetCoderNil

`func (o *CreateAgent) SetCoderNil(b bool)`

 SetCoderNil sets the value for Coder to be an explicit nil

### UnsetCoder
`func (o *CreateAgent) UnsetCoder()`

UnsetCoder ensures that no value is present for Coder, not even an explicit nil
### GetDescription

`func (o *CreateAgent) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateAgent) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateAgent) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateAgent) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *CreateAgent) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *CreateAgent) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetDuty

`func (o *CreateAgent) GetDuty() string`

GetDuty returns the Duty field if non-nil, zero value otherwise.

### GetDutyOk

`func (o *CreateAgent) GetDutyOk() (*string, bool)`

GetDutyOk returns a tuple with the Duty field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuty

`func (o *CreateAgent) SetDuty(v string)`

SetDuty sets Duty field to given value.

### HasDuty

`func (o *CreateAgent) HasDuty() bool`

HasDuty returns a boolean if a field has been set.

### GetInstructions

`func (o *CreateAgent) GetInstructions() string`

GetInstructions returns the Instructions field if non-nil, zero value otherwise.

### GetInstructionsOk

`func (o *CreateAgent) GetInstructionsOk() (*string, bool)`

GetInstructionsOk returns a tuple with the Instructions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstructions

`func (o *CreateAgent) SetInstructions(v string)`

SetInstructions sets Instructions field to given value.

### HasInstructions

`func (o *CreateAgent) HasInstructions() bool`

HasInstructions returns a boolean if a field has been set.

### SetInstructionsNil

`func (o *CreateAgent) SetInstructionsNil(b bool)`

 SetInstructionsNil sets the value for Instructions to be an explicit nil

### UnsetInstructions
`func (o *CreateAgent) UnsetInstructions()`

UnsetInstructions ensures that no value is present for Instructions, not even an explicit nil
### GetModelOverride

`func (o *CreateAgent) GetModelOverride() string`

GetModelOverride returns the ModelOverride field if non-nil, zero value otherwise.

### GetModelOverrideOk

`func (o *CreateAgent) GetModelOverrideOk() (*string, bool)`

GetModelOverrideOk returns a tuple with the ModelOverride field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelOverride

`func (o *CreateAgent) SetModelOverride(v string)`

SetModelOverride sets ModelOverride field to given value.

### HasModelOverride

`func (o *CreateAgent) HasModelOverride() bool`

HasModelOverride returns a boolean if a field has been set.

### SetModelOverrideNil

`func (o *CreateAgent) SetModelOverrideNil(b bool)`

 SetModelOverrideNil sets the value for ModelOverride to be an explicit nil

### UnsetModelOverride
`func (o *CreateAgent) UnsetModelOverride()`

UnsetModelOverride ensures that no value is present for ModelOverride, not even an explicit nil
### GetName

`func (o *CreateAgent) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateAgent) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateAgent) SetName(v string)`

SetName sets Name field to given value.


### GetPackNames

`func (o *CreateAgent) GetPackNames() []string`

GetPackNames returns the PackNames field if non-nil, zero value otherwise.

### GetPackNamesOk

`func (o *CreateAgent) GetPackNamesOk() (*[]string, bool)`

GetPackNamesOk returns a tuple with the PackNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackNames

`func (o *CreateAgent) SetPackNames(v []string)`

SetPackNames sets PackNames field to given value.

### HasPackNames

`func (o *CreateAgent) HasPackNames() bool`

HasPackNames returns a boolean if a field has been set.

### SetPackNamesNil

`func (o *CreateAgent) SetPackNamesNil(b bool)`

 SetPackNamesNil sets the value for PackNames to be an explicit nil

### UnsetPackNames
`func (o *CreateAgent) UnsetPackNames()`

UnsetPackNames ensures that no value is present for PackNames, not even an explicit nil
### GetProjectId

`func (o *CreateAgent) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *CreateAgent) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *CreateAgent) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *CreateAgent) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### SetProjectIdNil

`func (o *CreateAgent) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *CreateAgent) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetReviewSet

`func (o *CreateAgent) GetReviewSet() string`

GetReviewSet returns the ReviewSet field if non-nil, zero value otherwise.

### GetReviewSetOk

`func (o *CreateAgent) GetReviewSetOk() (*string, bool)`

GetReviewSetOk returns a tuple with the ReviewSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewSet

`func (o *CreateAgent) SetReviewSet(v string)`

SetReviewSet sets ReviewSet field to given value.

### HasReviewSet

`func (o *CreateAgent) HasReviewSet() bool`

HasReviewSet returns a boolean if a field has been set.

### GetRouteAccountId

`func (o *CreateAgent) GetRouteAccountId() string`

GetRouteAccountId returns the RouteAccountId field if non-nil, zero value otherwise.

### GetRouteAccountIdOk

`func (o *CreateAgent) GetRouteAccountIdOk() (*string, bool)`

GetRouteAccountIdOk returns a tuple with the RouteAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteAccountId

`func (o *CreateAgent) SetRouteAccountId(v string)`

SetRouteAccountId sets RouteAccountId field to given value.

### HasRouteAccountId

`func (o *CreateAgent) HasRouteAccountId() bool`

HasRouteAccountId returns a boolean if a field has been set.

### SetRouteAccountIdNil

`func (o *CreateAgent) SetRouteAccountIdNil(b bool)`

 SetRouteAccountIdNil sets the value for RouteAccountId to be an explicit nil

### UnsetRouteAccountId
`func (o *CreateAgent) UnsetRouteAccountId()`

UnsetRouteAccountId ensures that no value is present for RouteAccountId, not even an explicit nil
### GetRouteMode

`func (o *CreateAgent) GetRouteMode() string`

GetRouteMode returns the RouteMode field if non-nil, zero value otherwise.

### GetRouteModeOk

`func (o *CreateAgent) GetRouteModeOk() (*string, bool)`

GetRouteModeOk returns a tuple with the RouteMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMode

`func (o *CreateAgent) SetRouteMode(v string)`

SetRouteMode sets RouteMode field to given value.

### HasRouteMode

`func (o *CreateAgent) HasRouteMode() bool`

HasRouteMode returns a boolean if a field has been set.

### SetRouteModeNil

`func (o *CreateAgent) SetRouteModeNil(b bool)`

 SetRouteModeNil sets the value for RouteMode to be an explicit nil

### UnsetRouteMode
`func (o *CreateAgent) UnsetRouteMode()`

UnsetRouteMode ensures that no value is present for RouteMode, not even an explicit nil
### GetRouteProviderId

`func (o *CreateAgent) GetRouteProviderId() string`

GetRouteProviderId returns the RouteProviderId field if non-nil, zero value otherwise.

### GetRouteProviderIdOk

`func (o *CreateAgent) GetRouteProviderIdOk() (*string, bool)`

GetRouteProviderIdOk returns a tuple with the RouteProviderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteProviderId

`func (o *CreateAgent) SetRouteProviderId(v string)`

SetRouteProviderId sets RouteProviderId field to given value.

### HasRouteProviderId

`func (o *CreateAgent) HasRouteProviderId() bool`

HasRouteProviderId returns a boolean if a field has been set.

### SetRouteProviderIdNil

`func (o *CreateAgent) SetRouteProviderIdNil(b bool)`

 SetRouteProviderIdNil sets the value for RouteProviderId to be an explicit nil

### UnsetRouteProviderId
`func (o *CreateAgent) UnsetRouteProviderId()`

UnsetRouteProviderId ensures that no value is present for RouteProviderId, not even an explicit nil
### GetRuntimeVersion

`func (o *CreateAgent) GetRuntimeVersion() string`

GetRuntimeVersion returns the RuntimeVersion field if non-nil, zero value otherwise.

### GetRuntimeVersionOk

`func (o *CreateAgent) GetRuntimeVersionOk() (*string, bool)`

GetRuntimeVersionOk returns a tuple with the RuntimeVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuntimeVersion

`func (o *CreateAgent) SetRuntimeVersion(v string)`

SetRuntimeVersion sets RuntimeVersion field to given value.

### HasRuntimeVersion

`func (o *CreateAgent) HasRuntimeVersion() bool`

HasRuntimeVersion returns a boolean if a field has been set.

### SetRuntimeVersionNil

`func (o *CreateAgent) SetRuntimeVersionNil(b bool)`

 SetRuntimeVersionNil sets the value for RuntimeVersion to be an explicit nil

### UnsetRuntimeVersion
`func (o *CreateAgent) UnsetRuntimeVersion()`

UnsetRuntimeVersion ensures that no value is present for RuntimeVersion, not even an explicit nil
### GetSkillIds

`func (o *CreateAgent) GetSkillIds() []string`

GetSkillIds returns the SkillIds field if non-nil, zero value otherwise.

### GetSkillIdsOk

`func (o *CreateAgent) GetSkillIdsOk() (*[]string, bool)`

GetSkillIdsOk returns a tuple with the SkillIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkillIds

`func (o *CreateAgent) SetSkillIds(v []string)`

SetSkillIds sets SkillIds field to given value.

### HasSkillIds

`func (o *CreateAgent) HasSkillIds() bool`

HasSkillIds returns a boolean if a field has been set.

### SetSkillIdsNil

`func (o *CreateAgent) SetSkillIdsNil(b bool)`

 SetSkillIdsNil sets the value for SkillIds to be an explicit nil

### UnsetSkillIds
`func (o *CreateAgent) UnsetSkillIds()`

UnsetSkillIds ensures that no value is present for SkillIds, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


