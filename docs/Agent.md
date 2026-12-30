# Agent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AvatarColor** | **NullableString** |  |
**AvatarImageKey** | **NullableString** |  |
**AvatarKey** | **NullableString** |  |
**AvatarUrl** | **NullableString** |  |
**BasedOnRole** | **NullableString** |  |
**Capabilities** | [**AgentCapabilities**](AgentCapabilities.md) |  |
**Coder** | **NullableString** |  |
**ContextOverlay** | **interface{}** |  |
**CreatedAt** | **string** |  |
**CreatedByUserId** | **NullableString** |  |
**Description** | **NullableString** |  |
**Duty** | **string** |  |
**Id** | **string** |  |
**Instructions** | **NullableString** |  |
**IsActive** | **bool** |  |
**ModelOverride** | **NullableString** |  |
**Name** | **string** |  |
**OrganizationId** | **string** |  |
**PackNames** | **[]string** |  |
**PreRunHooks** | **interface{}** |  |
**ProjectId** | **NullableString** |  |
**ReviewSet** | **string** |  |
**RouteAccountId** | **NullableString** |  |
**RouteMode** | **NullableString** |  |
**RouteProviderId** | **NullableString** |  |
**RuntimeVersion** | **NullableString** |  |
**SkillIds** | **[]string** |  |
**ToolConfig** | **interface{}** |  |
**UpdatedAt** | **string** |  |

## Methods

### NewAgent

`func NewAgent(avatarColor NullableString, avatarImageKey NullableString, avatarKey NullableString, avatarUrl NullableString, basedOnRole NullableString, capabilities AgentCapabilities, coder NullableString, contextOverlay interface{}, createdAt string, createdByUserId NullableString, description NullableString, duty string, id string, instructions NullableString, isActive bool, modelOverride NullableString, name string, organizationId string, packNames []string, preRunHooks interface{}, projectId NullableString, reviewSet string, routeAccountId NullableString, routeMode NullableString, routeProviderId NullableString, runtimeVersion NullableString, skillIds []string, toolConfig interface{}, updatedAt string, ) *Agent`

NewAgent instantiates a new Agent object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAgentWithDefaults

`func NewAgentWithDefaults() *Agent`

NewAgentWithDefaults instantiates a new Agent object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAvatarColor

`func (o *Agent) GetAvatarColor() string`

GetAvatarColor returns the AvatarColor field if non-nil, zero value otherwise.

### GetAvatarColorOk

`func (o *Agent) GetAvatarColorOk() (*string, bool)`

GetAvatarColorOk returns a tuple with the AvatarColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarColor

`func (o *Agent) SetAvatarColor(v string)`

SetAvatarColor sets AvatarColor field to given value.


### SetAvatarColorNil

`func (o *Agent) SetAvatarColorNil(b bool)`

 SetAvatarColorNil sets the value for AvatarColor to be an explicit nil

### UnsetAvatarColor
`func (o *Agent) UnsetAvatarColor()`

UnsetAvatarColor ensures that no value is present for AvatarColor, not even an explicit nil
### GetAvatarImageKey

`func (o *Agent) GetAvatarImageKey() string`

GetAvatarImageKey returns the AvatarImageKey field if non-nil, zero value otherwise.

### GetAvatarImageKeyOk

`func (o *Agent) GetAvatarImageKeyOk() (*string, bool)`

GetAvatarImageKeyOk returns a tuple with the AvatarImageKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarImageKey

`func (o *Agent) SetAvatarImageKey(v string)`

SetAvatarImageKey sets AvatarImageKey field to given value.


### SetAvatarImageKeyNil

`func (o *Agent) SetAvatarImageKeyNil(b bool)`

 SetAvatarImageKeyNil sets the value for AvatarImageKey to be an explicit nil

### UnsetAvatarImageKey
`func (o *Agent) UnsetAvatarImageKey()`

UnsetAvatarImageKey ensures that no value is present for AvatarImageKey, not even an explicit nil
### GetAvatarKey

`func (o *Agent) GetAvatarKey() string`

GetAvatarKey returns the AvatarKey field if non-nil, zero value otherwise.

### GetAvatarKeyOk

`func (o *Agent) GetAvatarKeyOk() (*string, bool)`

GetAvatarKeyOk returns a tuple with the AvatarKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarKey

`func (o *Agent) SetAvatarKey(v string)`

SetAvatarKey sets AvatarKey field to given value.


### SetAvatarKeyNil

`func (o *Agent) SetAvatarKeyNil(b bool)`

 SetAvatarKeyNil sets the value for AvatarKey to be an explicit nil

### UnsetAvatarKey
`func (o *Agent) UnsetAvatarKey()`

UnsetAvatarKey ensures that no value is present for AvatarKey, not even an explicit nil
### GetAvatarUrl

`func (o *Agent) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *Agent) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *Agent) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.


### SetAvatarUrlNil

`func (o *Agent) SetAvatarUrlNil(b bool)`

 SetAvatarUrlNil sets the value for AvatarUrl to be an explicit nil

### UnsetAvatarUrl
`func (o *Agent) UnsetAvatarUrl()`

UnsetAvatarUrl ensures that no value is present for AvatarUrl, not even an explicit nil
### GetBasedOnRole

`func (o *Agent) GetBasedOnRole() string`

GetBasedOnRole returns the BasedOnRole field if non-nil, zero value otherwise.

### GetBasedOnRoleOk

`func (o *Agent) GetBasedOnRoleOk() (*string, bool)`

GetBasedOnRoleOk returns a tuple with the BasedOnRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasedOnRole

`func (o *Agent) SetBasedOnRole(v string)`

SetBasedOnRole sets BasedOnRole field to given value.


### SetBasedOnRoleNil

`func (o *Agent) SetBasedOnRoleNil(b bool)`

 SetBasedOnRoleNil sets the value for BasedOnRole to be an explicit nil

### UnsetBasedOnRole
`func (o *Agent) UnsetBasedOnRole()`

UnsetBasedOnRole ensures that no value is present for BasedOnRole, not even an explicit nil
### GetCapabilities

`func (o *Agent) GetCapabilities() AgentCapabilities`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *Agent) GetCapabilitiesOk() (*AgentCapabilities, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *Agent) SetCapabilities(v AgentCapabilities)`

SetCapabilities sets Capabilities field to given value.


### GetCoder

`func (o *Agent) GetCoder() string`

GetCoder returns the Coder field if non-nil, zero value otherwise.

### GetCoderOk

`func (o *Agent) GetCoderOk() (*string, bool)`

GetCoderOk returns a tuple with the Coder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoder

`func (o *Agent) SetCoder(v string)`

SetCoder sets Coder field to given value.


### SetCoderNil

`func (o *Agent) SetCoderNil(b bool)`

 SetCoderNil sets the value for Coder to be an explicit nil

### UnsetCoder
`func (o *Agent) UnsetCoder()`

UnsetCoder ensures that no value is present for Coder, not even an explicit nil
### GetContextOverlay

`func (o *Agent) GetContextOverlay() interface{}`

GetContextOverlay returns the ContextOverlay field if non-nil, zero value otherwise.

### GetContextOverlayOk

`func (o *Agent) GetContextOverlayOk() (*interface{}, bool)`

GetContextOverlayOk returns a tuple with the ContextOverlay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContextOverlay

`func (o *Agent) SetContextOverlay(v interface{})`

SetContextOverlay sets ContextOverlay field to given value.


### SetContextOverlayNil

`func (o *Agent) SetContextOverlayNil(b bool)`

 SetContextOverlayNil sets the value for ContextOverlay to be an explicit nil

### UnsetContextOverlay
`func (o *Agent) UnsetContextOverlay()`

UnsetContextOverlay ensures that no value is present for ContextOverlay, not even an explicit nil
### GetCreatedAt

`func (o *Agent) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Agent) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Agent) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCreatedByUserId

`func (o *Agent) GetCreatedByUserId() string`

GetCreatedByUserId returns the CreatedByUserId field if non-nil, zero value otherwise.

### GetCreatedByUserIdOk

`func (o *Agent) GetCreatedByUserIdOk() (*string, bool)`

GetCreatedByUserIdOk returns a tuple with the CreatedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedByUserId

`func (o *Agent) SetCreatedByUserId(v string)`

SetCreatedByUserId sets CreatedByUserId field to given value.


### SetCreatedByUserIdNil

`func (o *Agent) SetCreatedByUserIdNil(b bool)`

 SetCreatedByUserIdNil sets the value for CreatedByUserId to be an explicit nil

### UnsetCreatedByUserId
`func (o *Agent) UnsetCreatedByUserId()`

UnsetCreatedByUserId ensures that no value is present for CreatedByUserId, not even an explicit nil
### GetDescription

`func (o *Agent) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *Agent) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *Agent) SetDescription(v string)`

SetDescription sets Description field to given value.


### SetDescriptionNil

`func (o *Agent) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *Agent) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetDuty

`func (o *Agent) GetDuty() string`

GetDuty returns the Duty field if non-nil, zero value otherwise.

### GetDutyOk

`func (o *Agent) GetDutyOk() (*string, bool)`

GetDutyOk returns a tuple with the Duty field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuty

`func (o *Agent) SetDuty(v string)`

SetDuty sets Duty field to given value.


### GetId

`func (o *Agent) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Agent) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Agent) SetId(v string)`

SetId sets Id field to given value.


### GetInstructions

`func (o *Agent) GetInstructions() string`

GetInstructions returns the Instructions field if non-nil, zero value otherwise.

### GetInstructionsOk

`func (o *Agent) GetInstructionsOk() (*string, bool)`

GetInstructionsOk returns a tuple with the Instructions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstructions

`func (o *Agent) SetInstructions(v string)`

SetInstructions sets Instructions field to given value.


### SetInstructionsNil

`func (o *Agent) SetInstructionsNil(b bool)`

 SetInstructionsNil sets the value for Instructions to be an explicit nil

### UnsetInstructions
`func (o *Agent) UnsetInstructions()`

UnsetInstructions ensures that no value is present for Instructions, not even an explicit nil
### GetIsActive

`func (o *Agent) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *Agent) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *Agent) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.


### GetModelOverride

`func (o *Agent) GetModelOverride() string`

GetModelOverride returns the ModelOverride field if non-nil, zero value otherwise.

### GetModelOverrideOk

`func (o *Agent) GetModelOverrideOk() (*string, bool)`

GetModelOverrideOk returns a tuple with the ModelOverride field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelOverride

`func (o *Agent) SetModelOverride(v string)`

SetModelOverride sets ModelOverride field to given value.


### SetModelOverrideNil

`func (o *Agent) SetModelOverrideNil(b bool)`

 SetModelOverrideNil sets the value for ModelOverride to be an explicit nil

### UnsetModelOverride
`func (o *Agent) UnsetModelOverride()`

UnsetModelOverride ensures that no value is present for ModelOverride, not even an explicit nil
### GetName

`func (o *Agent) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Agent) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Agent) SetName(v string)`

SetName sets Name field to given value.


### GetOrganizationId

`func (o *Agent) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *Agent) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *Agent) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetPackNames

`func (o *Agent) GetPackNames() []string`

GetPackNames returns the PackNames field if non-nil, zero value otherwise.

### GetPackNamesOk

`func (o *Agent) GetPackNamesOk() (*[]string, bool)`

GetPackNamesOk returns a tuple with the PackNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackNames

`func (o *Agent) SetPackNames(v []string)`

SetPackNames sets PackNames field to given value.


### SetPackNamesNil

`func (o *Agent) SetPackNamesNil(b bool)`

 SetPackNamesNil sets the value for PackNames to be an explicit nil

### UnsetPackNames
`func (o *Agent) UnsetPackNames()`

UnsetPackNames ensures that no value is present for PackNames, not even an explicit nil
### GetPreRunHooks

`func (o *Agent) GetPreRunHooks() interface{}`

GetPreRunHooks returns the PreRunHooks field if non-nil, zero value otherwise.

### GetPreRunHooksOk

`func (o *Agent) GetPreRunHooksOk() (*interface{}, bool)`

GetPreRunHooksOk returns a tuple with the PreRunHooks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreRunHooks

`func (o *Agent) SetPreRunHooks(v interface{})`

SetPreRunHooks sets PreRunHooks field to given value.


### SetPreRunHooksNil

`func (o *Agent) SetPreRunHooksNil(b bool)`

 SetPreRunHooksNil sets the value for PreRunHooks to be an explicit nil

### UnsetPreRunHooks
`func (o *Agent) UnsetPreRunHooks()`

UnsetPreRunHooks ensures that no value is present for PreRunHooks, not even an explicit nil
### GetProjectId

`func (o *Agent) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *Agent) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *Agent) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *Agent) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *Agent) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetReviewSet

`func (o *Agent) GetReviewSet() string`

GetReviewSet returns the ReviewSet field if non-nil, zero value otherwise.

### GetReviewSetOk

`func (o *Agent) GetReviewSetOk() (*string, bool)`

GetReviewSetOk returns a tuple with the ReviewSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewSet

`func (o *Agent) SetReviewSet(v string)`

SetReviewSet sets ReviewSet field to given value.


### GetRouteAccountId

`func (o *Agent) GetRouteAccountId() string`

GetRouteAccountId returns the RouteAccountId field if non-nil, zero value otherwise.

### GetRouteAccountIdOk

`func (o *Agent) GetRouteAccountIdOk() (*string, bool)`

GetRouteAccountIdOk returns a tuple with the RouteAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteAccountId

`func (o *Agent) SetRouteAccountId(v string)`

SetRouteAccountId sets RouteAccountId field to given value.


### SetRouteAccountIdNil

`func (o *Agent) SetRouteAccountIdNil(b bool)`

 SetRouteAccountIdNil sets the value for RouteAccountId to be an explicit nil

### UnsetRouteAccountId
`func (o *Agent) UnsetRouteAccountId()`

UnsetRouteAccountId ensures that no value is present for RouteAccountId, not even an explicit nil
### GetRouteMode

`func (o *Agent) GetRouteMode() string`

GetRouteMode returns the RouteMode field if non-nil, zero value otherwise.

### GetRouteModeOk

`func (o *Agent) GetRouteModeOk() (*string, bool)`

GetRouteModeOk returns a tuple with the RouteMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMode

`func (o *Agent) SetRouteMode(v string)`

SetRouteMode sets RouteMode field to given value.


### SetRouteModeNil

`func (o *Agent) SetRouteModeNil(b bool)`

 SetRouteModeNil sets the value for RouteMode to be an explicit nil

### UnsetRouteMode
`func (o *Agent) UnsetRouteMode()`

UnsetRouteMode ensures that no value is present for RouteMode, not even an explicit nil
### GetRouteProviderId

`func (o *Agent) GetRouteProviderId() string`

GetRouteProviderId returns the RouteProviderId field if non-nil, zero value otherwise.

### GetRouteProviderIdOk

`func (o *Agent) GetRouteProviderIdOk() (*string, bool)`

GetRouteProviderIdOk returns a tuple with the RouteProviderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteProviderId

`func (o *Agent) SetRouteProviderId(v string)`

SetRouteProviderId sets RouteProviderId field to given value.


### SetRouteProviderIdNil

`func (o *Agent) SetRouteProviderIdNil(b bool)`

 SetRouteProviderIdNil sets the value for RouteProviderId to be an explicit nil

### UnsetRouteProviderId
`func (o *Agent) UnsetRouteProviderId()`

UnsetRouteProviderId ensures that no value is present for RouteProviderId, not even an explicit nil
### GetRuntimeVersion

`func (o *Agent) GetRuntimeVersion() string`

GetRuntimeVersion returns the RuntimeVersion field if non-nil, zero value otherwise.

### GetRuntimeVersionOk

`func (o *Agent) GetRuntimeVersionOk() (*string, bool)`

GetRuntimeVersionOk returns a tuple with the RuntimeVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuntimeVersion

`func (o *Agent) SetRuntimeVersion(v string)`

SetRuntimeVersion sets RuntimeVersion field to given value.


### SetRuntimeVersionNil

`func (o *Agent) SetRuntimeVersionNil(b bool)`

 SetRuntimeVersionNil sets the value for RuntimeVersion to be an explicit nil

### UnsetRuntimeVersion
`func (o *Agent) UnsetRuntimeVersion()`

UnsetRuntimeVersion ensures that no value is present for RuntimeVersion, not even an explicit nil
### GetSkillIds

`func (o *Agent) GetSkillIds() []string`

GetSkillIds returns the SkillIds field if non-nil, zero value otherwise.

### GetSkillIdsOk

`func (o *Agent) GetSkillIdsOk() (*[]string, bool)`

GetSkillIdsOk returns a tuple with the SkillIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkillIds

`func (o *Agent) SetSkillIds(v []string)`

SetSkillIds sets SkillIds field to given value.


### SetSkillIdsNil

`func (o *Agent) SetSkillIdsNil(b bool)`

 SetSkillIdsNil sets the value for SkillIds to be an explicit nil

### UnsetSkillIds
`func (o *Agent) UnsetSkillIds()`

UnsetSkillIds ensures that no value is present for SkillIds, not even an explicit nil
### GetToolConfig

`func (o *Agent) GetToolConfig() interface{}`

GetToolConfig returns the ToolConfig field if non-nil, zero value otherwise.

### GetToolConfigOk

`func (o *Agent) GetToolConfigOk() (*interface{}, bool)`

GetToolConfigOk returns a tuple with the ToolConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolConfig

`func (o *Agent) SetToolConfig(v interface{})`

SetToolConfig sets ToolConfig field to given value.


### SetToolConfigNil

`func (o *Agent) SetToolConfigNil(b bool)`

 SetToolConfigNil sets the value for ToolConfig to be an explicit nil

### UnsetToolConfig
`func (o *Agent) UnsetToolConfig()`

UnsetToolConfig ensures that no value is present for ToolConfig, not even an explicit nil
### GetUpdatedAt

`func (o *Agent) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Agent) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Agent) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


