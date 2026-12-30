# UpdateAgent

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
**Name** | Pointer to **string** |  | [optional]
**PackNames** | Pointer to **[]string** |  | [optional]
**ProjectId** | Pointer to **NullableString** |  | [optional]
**ReviewSet** | Pointer to **string** |  | [optional]
**RouteAccountId** | Pointer to **NullableString** |  | [optional]
**RouteMode** | Pointer to **NullableString** |  | [optional]
**RouteProviderId** | Pointer to **NullableString** |  | [optional]
**RuntimeVersion** | Pointer to **NullableString** |  | [optional]
**SkillIds** | Pointer to **[]string** |  | [optional]

## Methods

### NewUpdateAgent

`func NewUpdateAgent() *UpdateAgent`

NewUpdateAgent instantiates a new UpdateAgent object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewUpdateAgentWithDefaults

`func NewUpdateAgentWithDefaults() *UpdateAgent`

NewUpdateAgentWithDefaults instantiates a new UpdateAgent object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAvatarColor

`func (o *UpdateAgent) GetAvatarColor() string`

GetAvatarColor returns the AvatarColor field if non-nil, zero value otherwise.

### GetAvatarColorOk

`func (o *UpdateAgent) GetAvatarColorOk() (*string, bool)`

GetAvatarColorOk returns a tuple with the AvatarColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarColor

`func (o *UpdateAgent) SetAvatarColor(v string)`

SetAvatarColor sets AvatarColor field to given value.

### HasAvatarColor

`func (o *UpdateAgent) HasAvatarColor() bool`

HasAvatarColor returns a boolean if a field has been set.

### SetAvatarColorNil

`func (o *UpdateAgent) SetAvatarColorNil(b bool)`

 SetAvatarColorNil sets the value for AvatarColor to be an explicit nil

### UnsetAvatarColor
`func (o *UpdateAgent) UnsetAvatarColor()`

UnsetAvatarColor ensures that no value is present for AvatarColor, not even an explicit nil
### GetAvatarImageKey

`func (o *UpdateAgent) GetAvatarImageKey() string`

GetAvatarImageKey returns the AvatarImageKey field if non-nil, zero value otherwise.

### GetAvatarImageKeyOk

`func (o *UpdateAgent) GetAvatarImageKeyOk() (*string, bool)`

GetAvatarImageKeyOk returns a tuple with the AvatarImageKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarImageKey

`func (o *UpdateAgent) SetAvatarImageKey(v string)`

SetAvatarImageKey sets AvatarImageKey field to given value.

### HasAvatarImageKey

`func (o *UpdateAgent) HasAvatarImageKey() bool`

HasAvatarImageKey returns a boolean if a field has been set.

### SetAvatarImageKeyNil

`func (o *UpdateAgent) SetAvatarImageKeyNil(b bool)`

 SetAvatarImageKeyNil sets the value for AvatarImageKey to be an explicit nil

### UnsetAvatarImageKey
`func (o *UpdateAgent) UnsetAvatarImageKey()`

UnsetAvatarImageKey ensures that no value is present for AvatarImageKey, not even an explicit nil
### GetAvatarKey

`func (o *UpdateAgent) GetAvatarKey() string`

GetAvatarKey returns the AvatarKey field if non-nil, zero value otherwise.

### GetAvatarKeyOk

`func (o *UpdateAgent) GetAvatarKeyOk() (*string, bool)`

GetAvatarKeyOk returns a tuple with the AvatarKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarKey

`func (o *UpdateAgent) SetAvatarKey(v string)`

SetAvatarKey sets AvatarKey field to given value.

### HasAvatarKey

`func (o *UpdateAgent) HasAvatarKey() bool`

HasAvatarKey returns a boolean if a field has been set.

### SetAvatarKeyNil

`func (o *UpdateAgent) SetAvatarKeyNil(b bool)`

 SetAvatarKeyNil sets the value for AvatarKey to be an explicit nil

### UnsetAvatarKey
`func (o *UpdateAgent) UnsetAvatarKey()`

UnsetAvatarKey ensures that no value is present for AvatarKey, not even an explicit nil
### GetAvatarUrl

`func (o *UpdateAgent) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *UpdateAgent) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *UpdateAgent) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.

### HasAvatarUrl

`func (o *UpdateAgent) HasAvatarUrl() bool`

HasAvatarUrl returns a boolean if a field has been set.

### SetAvatarUrlNil

`func (o *UpdateAgent) SetAvatarUrlNil(b bool)`

 SetAvatarUrlNil sets the value for AvatarUrl to be an explicit nil

### UnsetAvatarUrl
`func (o *UpdateAgent) UnsetAvatarUrl()`

UnsetAvatarUrl ensures that no value is present for AvatarUrl, not even an explicit nil
### GetBasedOnRole

`func (o *UpdateAgent) GetBasedOnRole() string`

GetBasedOnRole returns the BasedOnRole field if non-nil, zero value otherwise.

### GetBasedOnRoleOk

`func (o *UpdateAgent) GetBasedOnRoleOk() (*string, bool)`

GetBasedOnRoleOk returns a tuple with the BasedOnRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasedOnRole

`func (o *UpdateAgent) SetBasedOnRole(v string)`

SetBasedOnRole sets BasedOnRole field to given value.

### HasBasedOnRole

`func (o *UpdateAgent) HasBasedOnRole() bool`

HasBasedOnRole returns a boolean if a field has been set.

### SetBasedOnRoleNil

`func (o *UpdateAgent) SetBasedOnRoleNil(b bool)`

 SetBasedOnRoleNil sets the value for BasedOnRole to be an explicit nil

### UnsetBasedOnRole
`func (o *UpdateAgent) UnsetBasedOnRole()`

UnsetBasedOnRole ensures that no value is present for BasedOnRole, not even an explicit nil
### GetCapabilities

`func (o *UpdateAgent) GetCapabilities() AgentCapabilities`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *UpdateAgent) GetCapabilitiesOk() (*AgentCapabilities, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *UpdateAgent) SetCapabilities(v AgentCapabilities)`

SetCapabilities sets Capabilities field to given value.

### HasCapabilities

`func (o *UpdateAgent) HasCapabilities() bool`

HasCapabilities returns a boolean if a field has been set.

### GetCoder

`func (o *UpdateAgent) GetCoder() string`

GetCoder returns the Coder field if non-nil, zero value otherwise.

### GetCoderOk

`func (o *UpdateAgent) GetCoderOk() (*string, bool)`

GetCoderOk returns a tuple with the Coder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoder

`func (o *UpdateAgent) SetCoder(v string)`

SetCoder sets Coder field to given value.

### HasCoder

`func (o *UpdateAgent) HasCoder() bool`

HasCoder returns a boolean if a field has been set.

### SetCoderNil

`func (o *UpdateAgent) SetCoderNil(b bool)`

 SetCoderNil sets the value for Coder to be an explicit nil

### UnsetCoder
`func (o *UpdateAgent) UnsetCoder()`

UnsetCoder ensures that no value is present for Coder, not even an explicit nil
### GetDescription

`func (o *UpdateAgent) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateAgent) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateAgent) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateAgent) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *UpdateAgent) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *UpdateAgent) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetDuty

`func (o *UpdateAgent) GetDuty() string`

GetDuty returns the Duty field if non-nil, zero value otherwise.

### GetDutyOk

`func (o *UpdateAgent) GetDutyOk() (*string, bool)`

GetDutyOk returns a tuple with the Duty field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuty

`func (o *UpdateAgent) SetDuty(v string)`

SetDuty sets Duty field to given value.

### HasDuty

`func (o *UpdateAgent) HasDuty() bool`

HasDuty returns a boolean if a field has been set.

### GetInstructions

`func (o *UpdateAgent) GetInstructions() string`

GetInstructions returns the Instructions field if non-nil, zero value otherwise.

### GetInstructionsOk

`func (o *UpdateAgent) GetInstructionsOk() (*string, bool)`

GetInstructionsOk returns a tuple with the Instructions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstructions

`func (o *UpdateAgent) SetInstructions(v string)`

SetInstructions sets Instructions field to given value.

### HasInstructions

`func (o *UpdateAgent) HasInstructions() bool`

HasInstructions returns a boolean if a field has been set.

### SetInstructionsNil

`func (o *UpdateAgent) SetInstructionsNil(b bool)`

 SetInstructionsNil sets the value for Instructions to be an explicit nil

### UnsetInstructions
`func (o *UpdateAgent) UnsetInstructions()`

UnsetInstructions ensures that no value is present for Instructions, not even an explicit nil
### GetModelOverride

`func (o *UpdateAgent) GetModelOverride() string`

GetModelOverride returns the ModelOverride field if non-nil, zero value otherwise.

### GetModelOverrideOk

`func (o *UpdateAgent) GetModelOverrideOk() (*string, bool)`

GetModelOverrideOk returns a tuple with the ModelOverride field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelOverride

`func (o *UpdateAgent) SetModelOverride(v string)`

SetModelOverride sets ModelOverride field to given value.

### HasModelOverride

`func (o *UpdateAgent) HasModelOverride() bool`

HasModelOverride returns a boolean if a field has been set.

### SetModelOverrideNil

`func (o *UpdateAgent) SetModelOverrideNil(b bool)`

 SetModelOverrideNil sets the value for ModelOverride to be an explicit nil

### UnsetModelOverride
`func (o *UpdateAgent) UnsetModelOverride()`

UnsetModelOverride ensures that no value is present for ModelOverride, not even an explicit nil
### GetName

`func (o *UpdateAgent) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateAgent) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateAgent) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateAgent) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPackNames

`func (o *UpdateAgent) GetPackNames() []string`

GetPackNames returns the PackNames field if non-nil, zero value otherwise.

### GetPackNamesOk

`func (o *UpdateAgent) GetPackNamesOk() (*[]string, bool)`

GetPackNamesOk returns a tuple with the PackNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackNames

`func (o *UpdateAgent) SetPackNames(v []string)`

SetPackNames sets PackNames field to given value.

### HasPackNames

`func (o *UpdateAgent) HasPackNames() bool`

HasPackNames returns a boolean if a field has been set.

### SetPackNamesNil

`func (o *UpdateAgent) SetPackNamesNil(b bool)`

 SetPackNamesNil sets the value for PackNames to be an explicit nil

### UnsetPackNames
`func (o *UpdateAgent) UnsetPackNames()`

UnsetPackNames ensures that no value is present for PackNames, not even an explicit nil
### GetProjectId

`func (o *UpdateAgent) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *UpdateAgent) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *UpdateAgent) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *UpdateAgent) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### SetProjectIdNil

`func (o *UpdateAgent) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *UpdateAgent) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetReviewSet

`func (o *UpdateAgent) GetReviewSet() string`

GetReviewSet returns the ReviewSet field if non-nil, zero value otherwise.

### GetReviewSetOk

`func (o *UpdateAgent) GetReviewSetOk() (*string, bool)`

GetReviewSetOk returns a tuple with the ReviewSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewSet

`func (o *UpdateAgent) SetReviewSet(v string)`

SetReviewSet sets ReviewSet field to given value.

### HasReviewSet

`func (o *UpdateAgent) HasReviewSet() bool`

HasReviewSet returns a boolean if a field has been set.

### GetRouteAccountId

`func (o *UpdateAgent) GetRouteAccountId() string`

GetRouteAccountId returns the RouteAccountId field if non-nil, zero value otherwise.

### GetRouteAccountIdOk

`func (o *UpdateAgent) GetRouteAccountIdOk() (*string, bool)`

GetRouteAccountIdOk returns a tuple with the RouteAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteAccountId

`func (o *UpdateAgent) SetRouteAccountId(v string)`

SetRouteAccountId sets RouteAccountId field to given value.

### HasRouteAccountId

`func (o *UpdateAgent) HasRouteAccountId() bool`

HasRouteAccountId returns a boolean if a field has been set.

### SetRouteAccountIdNil

`func (o *UpdateAgent) SetRouteAccountIdNil(b bool)`

 SetRouteAccountIdNil sets the value for RouteAccountId to be an explicit nil

### UnsetRouteAccountId
`func (o *UpdateAgent) UnsetRouteAccountId()`

UnsetRouteAccountId ensures that no value is present for RouteAccountId, not even an explicit nil
### GetRouteMode

`func (o *UpdateAgent) GetRouteMode() string`

GetRouteMode returns the RouteMode field if non-nil, zero value otherwise.

### GetRouteModeOk

`func (o *UpdateAgent) GetRouteModeOk() (*string, bool)`

GetRouteModeOk returns a tuple with the RouteMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMode

`func (o *UpdateAgent) SetRouteMode(v string)`

SetRouteMode sets RouteMode field to given value.

### HasRouteMode

`func (o *UpdateAgent) HasRouteMode() bool`

HasRouteMode returns a boolean if a field has been set.

### SetRouteModeNil

`func (o *UpdateAgent) SetRouteModeNil(b bool)`

 SetRouteModeNil sets the value for RouteMode to be an explicit nil

### UnsetRouteMode
`func (o *UpdateAgent) UnsetRouteMode()`

UnsetRouteMode ensures that no value is present for RouteMode, not even an explicit nil
### GetRouteProviderId

`func (o *UpdateAgent) GetRouteProviderId() string`

GetRouteProviderId returns the RouteProviderId field if non-nil, zero value otherwise.

### GetRouteProviderIdOk

`func (o *UpdateAgent) GetRouteProviderIdOk() (*string, bool)`

GetRouteProviderIdOk returns a tuple with the RouteProviderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteProviderId

`func (o *UpdateAgent) SetRouteProviderId(v string)`

SetRouteProviderId sets RouteProviderId field to given value.

### HasRouteProviderId

`func (o *UpdateAgent) HasRouteProviderId() bool`

HasRouteProviderId returns a boolean if a field has been set.

### SetRouteProviderIdNil

`func (o *UpdateAgent) SetRouteProviderIdNil(b bool)`

 SetRouteProviderIdNil sets the value for RouteProviderId to be an explicit nil

### UnsetRouteProviderId
`func (o *UpdateAgent) UnsetRouteProviderId()`

UnsetRouteProviderId ensures that no value is present for RouteProviderId, not even an explicit nil
### GetRuntimeVersion

`func (o *UpdateAgent) GetRuntimeVersion() string`

GetRuntimeVersion returns the RuntimeVersion field if non-nil, zero value otherwise.

### GetRuntimeVersionOk

`func (o *UpdateAgent) GetRuntimeVersionOk() (*string, bool)`

GetRuntimeVersionOk returns a tuple with the RuntimeVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuntimeVersion

`func (o *UpdateAgent) SetRuntimeVersion(v string)`

SetRuntimeVersion sets RuntimeVersion field to given value.

### HasRuntimeVersion

`func (o *UpdateAgent) HasRuntimeVersion() bool`

HasRuntimeVersion returns a boolean if a field has been set.

### SetRuntimeVersionNil

`func (o *UpdateAgent) SetRuntimeVersionNil(b bool)`

 SetRuntimeVersionNil sets the value for RuntimeVersion to be an explicit nil

### UnsetRuntimeVersion
`func (o *UpdateAgent) UnsetRuntimeVersion()`

UnsetRuntimeVersion ensures that no value is present for RuntimeVersion, not even an explicit nil
### GetSkillIds

`func (o *UpdateAgent) GetSkillIds() []string`

GetSkillIds returns the SkillIds field if non-nil, zero value otherwise.

### GetSkillIdsOk

`func (o *UpdateAgent) GetSkillIdsOk() (*[]string, bool)`

GetSkillIdsOk returns a tuple with the SkillIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkillIds

`func (o *UpdateAgent) SetSkillIds(v []string)`

SetSkillIds sets SkillIds field to given value.

### HasSkillIds

`func (o *UpdateAgent) HasSkillIds() bool`

HasSkillIds returns a boolean if a field has been set.

### SetSkillIdsNil

`func (o *UpdateAgent) SetSkillIdsNil(b bool)`

 SetSkillIdsNil sets the value for SkillIds to be an explicit nil

### UnsetSkillIds
`func (o *UpdateAgent) UnsetSkillIds()`

UnsetSkillIds ensures that no value is present for SkillIds, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


