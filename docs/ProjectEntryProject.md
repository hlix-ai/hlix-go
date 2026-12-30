# ProjectEntryProject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ArchivedAt** | **NullableString** |  |
**AssignedUserId** | **NullableString** |  |
**Attention** | [**[]AgencyOverviewReportAttentionInnerAttentionItem**](AgencyOverviewReportAttentionInnerAttentionItem.md) |  |
**AutopilotName** | **NullableString** |  |
**AutopilotState** | [**NullableProjectAutopilotState**](ProjectAutopilotState.md) |  |
**BranchNames** | **string** |  |
**BranchPrefix** | **NullableString** |  |
**BranchPrefixLockedAt** | **NullableString** |  |
**Brief** | **NullableString** |  |
**CampaignsLive** | Pointer to **bool** |  | [optional]
**ClaudeMd** | **NullableString** |  |
**ClientAccountId** | **NullableString** |  |
**Clusters** | Pointer to [**[]ProjectDetailClustersInner**](ProjectDetailClustersInner.md) |  | [optional]
**CompletedAtLastRevision** | **int32** |  |
**CostCapMicros** | **NullableInt64** |  |
**CreatedAt** | **string** |  |
**CustomDomain** | **NullableString** |  |
**CycleCap** | **NullableInt32** |  |
**DeliversCycles** | **bool** |  |
**DeliveryMode** | **NullableString** |  |
**DeploymentPreviewsEnabled** | **bool** |  |
**DesignFirst** | **bool** |  |
**DetectedCommands** | [**NullableProjectDetectedCommands**](ProjectDetectedCommands.md) |  |
**DetectedStack** | [**NullableProjectDetectedStack**](ProjectDetectedStack.md) |  |
**EnvironmentSnapshot** | [**NullableProjectEnvironmentSnapshot**](ProjectEnvironmentSnapshot.md) |  |
**GrowthAutopilot** | **bool** |  |
**GrowthDailyBudgetMicros** | **NullableInt64** |  |
**GrowthSendingSchedule** | [**NullableClusterGrowthCampaignsCampaignsInnerSendingSchedule**](ClusterGrowthCampaignsCampaignsInnerSendingSchedule.md) |  |
**HasCampaigns** | **bool** |  |
**HomeAgentId** | **NullableString** |  |
**Id** | **string** |  |
**InitialProposalRequired** | **bool** |  |
**IsDefault** | **bool** |  |
**IsSample** | **bool** |  |
**Iteration** | **int32** |  |
**MachineSize** | **NullableString** |  |
**MaxRevisions** | **NullableInt32** |  |
**MayStop** | **bool** |  |
**MobileTargetsInitialized** | **bool** |  |
**Name** | **string** |  |
**OrganizationId** | **string** |  |
**PauseReason** | **NullableString** |  |
**PausedAt** | **NullableString** |  |
**PausedByUserId** | **NullableString** |  |
**PrUrl** | **NullableString** |  |
**PreviewCommand** | **NullableString** |  |
**PreviewMergedAt** | **NullableString** |  |
**PreviewPort** | **NullableInt32** |  |
**ProjectMirrorPolicy** | [**NullableProjectProjectMirrorPolicy**](ProjectProjectMirrorPolicy.md) |  |
**Repos** | [**[]ProjectReposInner**](ProjectReposInner.md) |  |
**Round** | **int32** |  |
**Runtime** | [**ProjectRuntime**](ProjectRuntime.md) |  |
**SetupReport** | [**NullableProjectSetupReport**](ProjectSetupReport.md) |  |
**Slug** | **string** |  |
**Sources** | [**ProjectSources**](ProjectSources.md) |  |
**Stack** | **string** |  |
**StalledRevisions** | **int32** |  |
**Status** | **string** |  |
**StopState** | **string** |  |
**Tier** | **NullableString** |  |
**UseWorkspaceBrand** | **bool** |  |
**VerifyCommand** | **NullableString** |  |
**ViewerCanAccessCanvas** | **bool** |  |
**ViewerCanMessage** | **bool** |  |
**ViewerCanSeeInsights** | **bool** |  |
**Visibility** | **string** |  |

## Methods

### NewProjectEntryProject

`func NewProjectEntryProject(archivedAt NullableString, assignedUserId NullableString, attention []AgencyOverviewReportAttentionInnerAttentionItem, autopilotName NullableString, autopilotState NullableProjectAutopilotState, branchNames string, branchPrefix NullableString, branchPrefixLockedAt NullableString, brief NullableString, claudeMd NullableString, clientAccountId NullableString, completedAtLastRevision int32, costCapMicros NullableInt64, createdAt string, customDomain NullableString, cycleCap NullableInt32, deliversCycles bool, deliveryMode NullableString, deploymentPreviewsEnabled bool, designFirst bool, detectedCommands NullableProjectDetectedCommands, detectedStack NullableProjectDetectedStack, environmentSnapshot NullableProjectEnvironmentSnapshot, growthAutopilot bool, growthDailyBudgetMicros NullableInt64, growthSendingSchedule NullableClusterGrowthCampaignsCampaignsInnerSendingSchedule, hasCampaigns bool, homeAgentId NullableString, id string, initialProposalRequired bool, isDefault bool, isSample bool, iteration int32, machineSize NullableString, maxRevisions NullableInt32, mayStop bool, mobileTargetsInitialized bool, name string, organizationId string, pauseReason NullableString, pausedAt NullableString, pausedByUserId NullableString, prUrl NullableString, previewCommand NullableString, previewMergedAt NullableString, previewPort NullableInt32, projectMirrorPolicy NullableProjectProjectMirrorPolicy, repos []ProjectReposInner, round int32, runtime ProjectRuntime, setupReport NullableProjectSetupReport, slug string, sources ProjectSources, stack string, stalledRevisions int32, status string, stopState string, tier NullableString, useWorkspaceBrand bool, verifyCommand NullableString, viewerCanAccessCanvas bool, viewerCanMessage bool, viewerCanSeeInsights bool, visibility string, ) *ProjectEntryProject`

NewProjectEntryProject instantiates a new ProjectEntryProject object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectEntryProjectWithDefaults

`func NewProjectEntryProjectWithDefaults() *ProjectEntryProject`

NewProjectEntryProjectWithDefaults instantiates a new ProjectEntryProject object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetArchivedAt

`func (o *ProjectEntryProject) GetArchivedAt() string`

GetArchivedAt returns the ArchivedAt field if non-nil, zero value otherwise.

### GetArchivedAtOk

`func (o *ProjectEntryProject) GetArchivedAtOk() (*string, bool)`

GetArchivedAtOk returns a tuple with the ArchivedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchivedAt

`func (o *ProjectEntryProject) SetArchivedAt(v string)`

SetArchivedAt sets ArchivedAt field to given value.


### SetArchivedAtNil

`func (o *ProjectEntryProject) SetArchivedAtNil(b bool)`

 SetArchivedAtNil sets the value for ArchivedAt to be an explicit nil

### UnsetArchivedAt
`func (o *ProjectEntryProject) UnsetArchivedAt()`

UnsetArchivedAt ensures that no value is present for ArchivedAt, not even an explicit nil
### GetAssignedUserId

`func (o *ProjectEntryProject) GetAssignedUserId() string`

GetAssignedUserId returns the AssignedUserId field if non-nil, zero value otherwise.

### GetAssignedUserIdOk

`func (o *ProjectEntryProject) GetAssignedUserIdOk() (*string, bool)`

GetAssignedUserIdOk returns a tuple with the AssignedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedUserId

`func (o *ProjectEntryProject) SetAssignedUserId(v string)`

SetAssignedUserId sets AssignedUserId field to given value.


### SetAssignedUserIdNil

`func (o *ProjectEntryProject) SetAssignedUserIdNil(b bool)`

 SetAssignedUserIdNil sets the value for AssignedUserId to be an explicit nil

### UnsetAssignedUserId
`func (o *ProjectEntryProject) UnsetAssignedUserId()`

UnsetAssignedUserId ensures that no value is present for AssignedUserId, not even an explicit nil
### GetAttention

`func (o *ProjectEntryProject) GetAttention() []AgencyOverviewReportAttentionInnerAttentionItem`

GetAttention returns the Attention field if non-nil, zero value otherwise.

### GetAttentionOk

`func (o *ProjectEntryProject) GetAttentionOk() (*[]AgencyOverviewReportAttentionInnerAttentionItem, bool)`

GetAttentionOk returns a tuple with the Attention field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttention

`func (o *ProjectEntryProject) SetAttention(v []AgencyOverviewReportAttentionInnerAttentionItem)`

SetAttention sets Attention field to given value.


### GetAutopilotName

`func (o *ProjectEntryProject) GetAutopilotName() string`

GetAutopilotName returns the AutopilotName field if non-nil, zero value otherwise.

### GetAutopilotNameOk

`func (o *ProjectEntryProject) GetAutopilotNameOk() (*string, bool)`

GetAutopilotNameOk returns a tuple with the AutopilotName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutopilotName

`func (o *ProjectEntryProject) SetAutopilotName(v string)`

SetAutopilotName sets AutopilotName field to given value.


### SetAutopilotNameNil

`func (o *ProjectEntryProject) SetAutopilotNameNil(b bool)`

 SetAutopilotNameNil sets the value for AutopilotName to be an explicit nil

### UnsetAutopilotName
`func (o *ProjectEntryProject) UnsetAutopilotName()`

UnsetAutopilotName ensures that no value is present for AutopilotName, not even an explicit nil
### GetAutopilotState

`func (o *ProjectEntryProject) GetAutopilotState() ProjectAutopilotState`

GetAutopilotState returns the AutopilotState field if non-nil, zero value otherwise.

### GetAutopilotStateOk

`func (o *ProjectEntryProject) GetAutopilotStateOk() (*ProjectAutopilotState, bool)`

GetAutopilotStateOk returns a tuple with the AutopilotState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutopilotState

`func (o *ProjectEntryProject) SetAutopilotState(v ProjectAutopilotState)`

SetAutopilotState sets AutopilotState field to given value.


### SetAutopilotStateNil

`func (o *ProjectEntryProject) SetAutopilotStateNil(b bool)`

 SetAutopilotStateNil sets the value for AutopilotState to be an explicit nil

### UnsetAutopilotState
`func (o *ProjectEntryProject) UnsetAutopilotState()`

UnsetAutopilotState ensures that no value is present for AutopilotState, not even an explicit nil
### GetBranchNames

`func (o *ProjectEntryProject) GetBranchNames() string`

GetBranchNames returns the BranchNames field if non-nil, zero value otherwise.

### GetBranchNamesOk

`func (o *ProjectEntryProject) GetBranchNamesOk() (*string, bool)`

GetBranchNamesOk returns a tuple with the BranchNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchNames

`func (o *ProjectEntryProject) SetBranchNames(v string)`

SetBranchNames sets BranchNames field to given value.


### GetBranchPrefix

`func (o *ProjectEntryProject) GetBranchPrefix() string`

GetBranchPrefix returns the BranchPrefix field if non-nil, zero value otherwise.

### GetBranchPrefixOk

`func (o *ProjectEntryProject) GetBranchPrefixOk() (*string, bool)`

GetBranchPrefixOk returns a tuple with the BranchPrefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchPrefix

`func (o *ProjectEntryProject) SetBranchPrefix(v string)`

SetBranchPrefix sets BranchPrefix field to given value.


### SetBranchPrefixNil

`func (o *ProjectEntryProject) SetBranchPrefixNil(b bool)`

 SetBranchPrefixNil sets the value for BranchPrefix to be an explicit nil

### UnsetBranchPrefix
`func (o *ProjectEntryProject) UnsetBranchPrefix()`

UnsetBranchPrefix ensures that no value is present for BranchPrefix, not even an explicit nil
### GetBranchPrefixLockedAt

`func (o *ProjectEntryProject) GetBranchPrefixLockedAt() string`

GetBranchPrefixLockedAt returns the BranchPrefixLockedAt field if non-nil, zero value otherwise.

### GetBranchPrefixLockedAtOk

`func (o *ProjectEntryProject) GetBranchPrefixLockedAtOk() (*string, bool)`

GetBranchPrefixLockedAtOk returns a tuple with the BranchPrefixLockedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchPrefixLockedAt

`func (o *ProjectEntryProject) SetBranchPrefixLockedAt(v string)`

SetBranchPrefixLockedAt sets BranchPrefixLockedAt field to given value.


### SetBranchPrefixLockedAtNil

`func (o *ProjectEntryProject) SetBranchPrefixLockedAtNil(b bool)`

 SetBranchPrefixLockedAtNil sets the value for BranchPrefixLockedAt to be an explicit nil

### UnsetBranchPrefixLockedAt
`func (o *ProjectEntryProject) UnsetBranchPrefixLockedAt()`

UnsetBranchPrefixLockedAt ensures that no value is present for BranchPrefixLockedAt, not even an explicit nil
### GetBrief

`func (o *ProjectEntryProject) GetBrief() string`

GetBrief returns the Brief field if non-nil, zero value otherwise.

### GetBriefOk

`func (o *ProjectEntryProject) GetBriefOk() (*string, bool)`

GetBriefOk returns a tuple with the Brief field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrief

`func (o *ProjectEntryProject) SetBrief(v string)`

SetBrief sets Brief field to given value.


### SetBriefNil

`func (o *ProjectEntryProject) SetBriefNil(b bool)`

 SetBriefNil sets the value for Brief to be an explicit nil

### UnsetBrief
`func (o *ProjectEntryProject) UnsetBrief()`

UnsetBrief ensures that no value is present for Brief, not even an explicit nil
### GetCampaignsLive

`func (o *ProjectEntryProject) GetCampaignsLive() bool`

GetCampaignsLive returns the CampaignsLive field if non-nil, zero value otherwise.

### GetCampaignsLiveOk

`func (o *ProjectEntryProject) GetCampaignsLiveOk() (*bool, bool)`

GetCampaignsLiveOk returns a tuple with the CampaignsLive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaignsLive

`func (o *ProjectEntryProject) SetCampaignsLive(v bool)`

SetCampaignsLive sets CampaignsLive field to given value.

### HasCampaignsLive

`func (o *ProjectEntryProject) HasCampaignsLive() bool`

HasCampaignsLive returns a boolean if a field has been set.

### GetClaudeMd

`func (o *ProjectEntryProject) GetClaudeMd() string`

GetClaudeMd returns the ClaudeMd field if non-nil, zero value otherwise.

### GetClaudeMdOk

`func (o *ProjectEntryProject) GetClaudeMdOk() (*string, bool)`

GetClaudeMdOk returns a tuple with the ClaudeMd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaudeMd

`func (o *ProjectEntryProject) SetClaudeMd(v string)`

SetClaudeMd sets ClaudeMd field to given value.


### SetClaudeMdNil

`func (o *ProjectEntryProject) SetClaudeMdNil(b bool)`

 SetClaudeMdNil sets the value for ClaudeMd to be an explicit nil

### UnsetClaudeMd
`func (o *ProjectEntryProject) UnsetClaudeMd()`

UnsetClaudeMd ensures that no value is present for ClaudeMd, not even an explicit nil
### GetClientAccountId

`func (o *ProjectEntryProject) GetClientAccountId() string`

GetClientAccountId returns the ClientAccountId field if non-nil, zero value otherwise.

### GetClientAccountIdOk

`func (o *ProjectEntryProject) GetClientAccountIdOk() (*string, bool)`

GetClientAccountIdOk returns a tuple with the ClientAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientAccountId

`func (o *ProjectEntryProject) SetClientAccountId(v string)`

SetClientAccountId sets ClientAccountId field to given value.


### SetClientAccountIdNil

`func (o *ProjectEntryProject) SetClientAccountIdNil(b bool)`

 SetClientAccountIdNil sets the value for ClientAccountId to be an explicit nil

### UnsetClientAccountId
`func (o *ProjectEntryProject) UnsetClientAccountId()`

UnsetClientAccountId ensures that no value is present for ClientAccountId, not even an explicit nil
### GetClusters

`func (o *ProjectEntryProject) GetClusters() []ProjectDetailClustersInner`

GetClusters returns the Clusters field if non-nil, zero value otherwise.

### GetClustersOk

`func (o *ProjectEntryProject) GetClustersOk() (*[]ProjectDetailClustersInner, bool)`

GetClustersOk returns a tuple with the Clusters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusters

`func (o *ProjectEntryProject) SetClusters(v []ProjectDetailClustersInner)`

SetClusters sets Clusters field to given value.

### HasClusters

`func (o *ProjectEntryProject) HasClusters() bool`

HasClusters returns a boolean if a field has been set.

### GetCompletedAtLastRevision

`func (o *ProjectEntryProject) GetCompletedAtLastRevision() int32`

GetCompletedAtLastRevision returns the CompletedAtLastRevision field if non-nil, zero value otherwise.

### GetCompletedAtLastRevisionOk

`func (o *ProjectEntryProject) GetCompletedAtLastRevisionOk() (*int32, bool)`

GetCompletedAtLastRevisionOk returns a tuple with the CompletedAtLastRevision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletedAtLastRevision

`func (o *ProjectEntryProject) SetCompletedAtLastRevision(v int32)`

SetCompletedAtLastRevision sets CompletedAtLastRevision field to given value.


### GetCostCapMicros

`func (o *ProjectEntryProject) GetCostCapMicros() int64`

GetCostCapMicros returns the CostCapMicros field if non-nil, zero value otherwise.

### GetCostCapMicrosOk

`func (o *ProjectEntryProject) GetCostCapMicrosOk() (*int64, bool)`

GetCostCapMicrosOk returns a tuple with the CostCapMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostCapMicros

`func (o *ProjectEntryProject) SetCostCapMicros(v int64)`

SetCostCapMicros sets CostCapMicros field to given value.


### SetCostCapMicrosNil

`func (o *ProjectEntryProject) SetCostCapMicrosNil(b bool)`

 SetCostCapMicrosNil sets the value for CostCapMicros to be an explicit nil

### UnsetCostCapMicros
`func (o *ProjectEntryProject) UnsetCostCapMicros()`

UnsetCostCapMicros ensures that no value is present for CostCapMicros, not even an explicit nil
### GetCreatedAt

`func (o *ProjectEntryProject) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ProjectEntryProject) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ProjectEntryProject) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCustomDomain

`func (o *ProjectEntryProject) GetCustomDomain() string`

GetCustomDomain returns the CustomDomain field if non-nil, zero value otherwise.

### GetCustomDomainOk

`func (o *ProjectEntryProject) GetCustomDomainOk() (*string, bool)`

GetCustomDomainOk returns a tuple with the CustomDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomDomain

`func (o *ProjectEntryProject) SetCustomDomain(v string)`

SetCustomDomain sets CustomDomain field to given value.


### SetCustomDomainNil

`func (o *ProjectEntryProject) SetCustomDomainNil(b bool)`

 SetCustomDomainNil sets the value for CustomDomain to be an explicit nil

### UnsetCustomDomain
`func (o *ProjectEntryProject) UnsetCustomDomain()`

UnsetCustomDomain ensures that no value is present for CustomDomain, not even an explicit nil
### GetCycleCap

`func (o *ProjectEntryProject) GetCycleCap() int32`

GetCycleCap returns the CycleCap field if non-nil, zero value otherwise.

### GetCycleCapOk

`func (o *ProjectEntryProject) GetCycleCapOk() (*int32, bool)`

GetCycleCapOk returns a tuple with the CycleCap field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleCap

`func (o *ProjectEntryProject) SetCycleCap(v int32)`

SetCycleCap sets CycleCap field to given value.


### SetCycleCapNil

`func (o *ProjectEntryProject) SetCycleCapNil(b bool)`

 SetCycleCapNil sets the value for CycleCap to be an explicit nil

### UnsetCycleCap
`func (o *ProjectEntryProject) UnsetCycleCap()`

UnsetCycleCap ensures that no value is present for CycleCap, not even an explicit nil
### GetDeliversCycles

`func (o *ProjectEntryProject) GetDeliversCycles() bool`

GetDeliversCycles returns the DeliversCycles field if non-nil, zero value otherwise.

### GetDeliversCyclesOk

`func (o *ProjectEntryProject) GetDeliversCyclesOk() (*bool, bool)`

GetDeliversCyclesOk returns a tuple with the DeliversCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliversCycles

`func (o *ProjectEntryProject) SetDeliversCycles(v bool)`

SetDeliversCycles sets DeliversCycles field to given value.


### GetDeliveryMode

`func (o *ProjectEntryProject) GetDeliveryMode() string`

GetDeliveryMode returns the DeliveryMode field if non-nil, zero value otherwise.

### GetDeliveryModeOk

`func (o *ProjectEntryProject) GetDeliveryModeOk() (*string, bool)`

GetDeliveryModeOk returns a tuple with the DeliveryMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryMode

`func (o *ProjectEntryProject) SetDeliveryMode(v string)`

SetDeliveryMode sets DeliveryMode field to given value.


### SetDeliveryModeNil

`func (o *ProjectEntryProject) SetDeliveryModeNil(b bool)`

 SetDeliveryModeNil sets the value for DeliveryMode to be an explicit nil

### UnsetDeliveryMode
`func (o *ProjectEntryProject) UnsetDeliveryMode()`

UnsetDeliveryMode ensures that no value is present for DeliveryMode, not even an explicit nil
### GetDeploymentPreviewsEnabled

`func (o *ProjectEntryProject) GetDeploymentPreviewsEnabled() bool`

GetDeploymentPreviewsEnabled returns the DeploymentPreviewsEnabled field if non-nil, zero value otherwise.

### GetDeploymentPreviewsEnabledOk

`func (o *ProjectEntryProject) GetDeploymentPreviewsEnabledOk() (*bool, bool)`

GetDeploymentPreviewsEnabledOk returns a tuple with the DeploymentPreviewsEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentPreviewsEnabled

`func (o *ProjectEntryProject) SetDeploymentPreviewsEnabled(v bool)`

SetDeploymentPreviewsEnabled sets DeploymentPreviewsEnabled field to given value.


### GetDesignFirst

`func (o *ProjectEntryProject) GetDesignFirst() bool`

GetDesignFirst returns the DesignFirst field if non-nil, zero value otherwise.

### GetDesignFirstOk

`func (o *ProjectEntryProject) GetDesignFirstOk() (*bool, bool)`

GetDesignFirstOk returns a tuple with the DesignFirst field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesignFirst

`func (o *ProjectEntryProject) SetDesignFirst(v bool)`

SetDesignFirst sets DesignFirst field to given value.


### GetDetectedCommands

`func (o *ProjectEntryProject) GetDetectedCommands() ProjectDetectedCommands`

GetDetectedCommands returns the DetectedCommands field if non-nil, zero value otherwise.

### GetDetectedCommandsOk

`func (o *ProjectEntryProject) GetDetectedCommandsOk() (*ProjectDetectedCommands, bool)`

GetDetectedCommandsOk returns a tuple with the DetectedCommands field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedCommands

`func (o *ProjectEntryProject) SetDetectedCommands(v ProjectDetectedCommands)`

SetDetectedCommands sets DetectedCommands field to given value.


### SetDetectedCommandsNil

`func (o *ProjectEntryProject) SetDetectedCommandsNil(b bool)`

 SetDetectedCommandsNil sets the value for DetectedCommands to be an explicit nil

### UnsetDetectedCommands
`func (o *ProjectEntryProject) UnsetDetectedCommands()`

UnsetDetectedCommands ensures that no value is present for DetectedCommands, not even an explicit nil
### GetDetectedStack

`func (o *ProjectEntryProject) GetDetectedStack() ProjectDetectedStack`

GetDetectedStack returns the DetectedStack field if non-nil, zero value otherwise.

### GetDetectedStackOk

`func (o *ProjectEntryProject) GetDetectedStackOk() (*ProjectDetectedStack, bool)`

GetDetectedStackOk returns a tuple with the DetectedStack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedStack

`func (o *ProjectEntryProject) SetDetectedStack(v ProjectDetectedStack)`

SetDetectedStack sets DetectedStack field to given value.


### SetDetectedStackNil

`func (o *ProjectEntryProject) SetDetectedStackNil(b bool)`

 SetDetectedStackNil sets the value for DetectedStack to be an explicit nil

### UnsetDetectedStack
`func (o *ProjectEntryProject) UnsetDetectedStack()`

UnsetDetectedStack ensures that no value is present for DetectedStack, not even an explicit nil
### GetEnvironmentSnapshot

`func (o *ProjectEntryProject) GetEnvironmentSnapshot() ProjectEnvironmentSnapshot`

GetEnvironmentSnapshot returns the EnvironmentSnapshot field if non-nil, zero value otherwise.

### GetEnvironmentSnapshotOk

`func (o *ProjectEntryProject) GetEnvironmentSnapshotOk() (*ProjectEnvironmentSnapshot, bool)`

GetEnvironmentSnapshotOk returns a tuple with the EnvironmentSnapshot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentSnapshot

`func (o *ProjectEntryProject) SetEnvironmentSnapshot(v ProjectEnvironmentSnapshot)`

SetEnvironmentSnapshot sets EnvironmentSnapshot field to given value.


### SetEnvironmentSnapshotNil

`func (o *ProjectEntryProject) SetEnvironmentSnapshotNil(b bool)`

 SetEnvironmentSnapshotNil sets the value for EnvironmentSnapshot to be an explicit nil

### UnsetEnvironmentSnapshot
`func (o *ProjectEntryProject) UnsetEnvironmentSnapshot()`

UnsetEnvironmentSnapshot ensures that no value is present for EnvironmentSnapshot, not even an explicit nil
### GetGrowthAutopilot

`func (o *ProjectEntryProject) GetGrowthAutopilot() bool`

GetGrowthAutopilot returns the GrowthAutopilot field if non-nil, zero value otherwise.

### GetGrowthAutopilotOk

`func (o *ProjectEntryProject) GetGrowthAutopilotOk() (*bool, bool)`

GetGrowthAutopilotOk returns a tuple with the GrowthAutopilot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrowthAutopilot

`func (o *ProjectEntryProject) SetGrowthAutopilot(v bool)`

SetGrowthAutopilot sets GrowthAutopilot field to given value.


### GetGrowthDailyBudgetMicros

`func (o *ProjectEntryProject) GetGrowthDailyBudgetMicros() int64`

GetGrowthDailyBudgetMicros returns the GrowthDailyBudgetMicros field if non-nil, zero value otherwise.

### GetGrowthDailyBudgetMicrosOk

`func (o *ProjectEntryProject) GetGrowthDailyBudgetMicrosOk() (*int64, bool)`

GetGrowthDailyBudgetMicrosOk returns a tuple with the GrowthDailyBudgetMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrowthDailyBudgetMicros

`func (o *ProjectEntryProject) SetGrowthDailyBudgetMicros(v int64)`

SetGrowthDailyBudgetMicros sets GrowthDailyBudgetMicros field to given value.


### SetGrowthDailyBudgetMicrosNil

`func (o *ProjectEntryProject) SetGrowthDailyBudgetMicrosNil(b bool)`

 SetGrowthDailyBudgetMicrosNil sets the value for GrowthDailyBudgetMicros to be an explicit nil

### UnsetGrowthDailyBudgetMicros
`func (o *ProjectEntryProject) UnsetGrowthDailyBudgetMicros()`

UnsetGrowthDailyBudgetMicros ensures that no value is present for GrowthDailyBudgetMicros, not even an explicit nil
### GetGrowthSendingSchedule

`func (o *ProjectEntryProject) GetGrowthSendingSchedule() ClusterGrowthCampaignsCampaignsInnerSendingSchedule`

GetGrowthSendingSchedule returns the GrowthSendingSchedule field if non-nil, zero value otherwise.

### GetGrowthSendingScheduleOk

`func (o *ProjectEntryProject) GetGrowthSendingScheduleOk() (*ClusterGrowthCampaignsCampaignsInnerSendingSchedule, bool)`

GetGrowthSendingScheduleOk returns a tuple with the GrowthSendingSchedule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrowthSendingSchedule

`func (o *ProjectEntryProject) SetGrowthSendingSchedule(v ClusterGrowthCampaignsCampaignsInnerSendingSchedule)`

SetGrowthSendingSchedule sets GrowthSendingSchedule field to given value.


### SetGrowthSendingScheduleNil

`func (o *ProjectEntryProject) SetGrowthSendingScheduleNil(b bool)`

 SetGrowthSendingScheduleNil sets the value for GrowthSendingSchedule to be an explicit nil

### UnsetGrowthSendingSchedule
`func (o *ProjectEntryProject) UnsetGrowthSendingSchedule()`

UnsetGrowthSendingSchedule ensures that no value is present for GrowthSendingSchedule, not even an explicit nil
### GetHasCampaigns

`func (o *ProjectEntryProject) GetHasCampaigns() bool`

GetHasCampaigns returns the HasCampaigns field if non-nil, zero value otherwise.

### GetHasCampaignsOk

`func (o *ProjectEntryProject) GetHasCampaignsOk() (*bool, bool)`

GetHasCampaignsOk returns a tuple with the HasCampaigns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasCampaigns

`func (o *ProjectEntryProject) SetHasCampaigns(v bool)`

SetHasCampaigns sets HasCampaigns field to given value.


### GetHomeAgentId

`func (o *ProjectEntryProject) GetHomeAgentId() string`

GetHomeAgentId returns the HomeAgentId field if non-nil, zero value otherwise.

### GetHomeAgentIdOk

`func (o *ProjectEntryProject) GetHomeAgentIdOk() (*string, bool)`

GetHomeAgentIdOk returns a tuple with the HomeAgentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHomeAgentId

`func (o *ProjectEntryProject) SetHomeAgentId(v string)`

SetHomeAgentId sets HomeAgentId field to given value.


### SetHomeAgentIdNil

`func (o *ProjectEntryProject) SetHomeAgentIdNil(b bool)`

 SetHomeAgentIdNil sets the value for HomeAgentId to be an explicit nil

### UnsetHomeAgentId
`func (o *ProjectEntryProject) UnsetHomeAgentId()`

UnsetHomeAgentId ensures that no value is present for HomeAgentId, not even an explicit nil
### GetId

`func (o *ProjectEntryProject) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectEntryProject) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectEntryProject) SetId(v string)`

SetId sets Id field to given value.


### GetInitialProposalRequired

`func (o *ProjectEntryProject) GetInitialProposalRequired() bool`

GetInitialProposalRequired returns the InitialProposalRequired field if non-nil, zero value otherwise.

### GetInitialProposalRequiredOk

`func (o *ProjectEntryProject) GetInitialProposalRequiredOk() (*bool, bool)`

GetInitialProposalRequiredOk returns a tuple with the InitialProposalRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitialProposalRequired

`func (o *ProjectEntryProject) SetInitialProposalRequired(v bool)`

SetInitialProposalRequired sets InitialProposalRequired field to given value.


### GetIsDefault

`func (o *ProjectEntryProject) GetIsDefault() bool`

GetIsDefault returns the IsDefault field if non-nil, zero value otherwise.

### GetIsDefaultOk

`func (o *ProjectEntryProject) GetIsDefaultOk() (*bool, bool)`

GetIsDefaultOk returns a tuple with the IsDefault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDefault

`func (o *ProjectEntryProject) SetIsDefault(v bool)`

SetIsDefault sets IsDefault field to given value.


### GetIsSample

`func (o *ProjectEntryProject) GetIsSample() bool`

GetIsSample returns the IsSample field if non-nil, zero value otherwise.

### GetIsSampleOk

`func (o *ProjectEntryProject) GetIsSampleOk() (*bool, bool)`

GetIsSampleOk returns a tuple with the IsSample field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSample

`func (o *ProjectEntryProject) SetIsSample(v bool)`

SetIsSample sets IsSample field to given value.


### GetIteration

`func (o *ProjectEntryProject) GetIteration() int32`

GetIteration returns the Iteration field if non-nil, zero value otherwise.

### GetIterationOk

`func (o *ProjectEntryProject) GetIterationOk() (*int32, bool)`

GetIterationOk returns a tuple with the Iteration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIteration

`func (o *ProjectEntryProject) SetIteration(v int32)`

SetIteration sets Iteration field to given value.


### GetMachineSize

`func (o *ProjectEntryProject) GetMachineSize() string`

GetMachineSize returns the MachineSize field if non-nil, zero value otherwise.

### GetMachineSizeOk

`func (o *ProjectEntryProject) GetMachineSizeOk() (*string, bool)`

GetMachineSizeOk returns a tuple with the MachineSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachineSize

`func (o *ProjectEntryProject) SetMachineSize(v string)`

SetMachineSize sets MachineSize field to given value.


### SetMachineSizeNil

`func (o *ProjectEntryProject) SetMachineSizeNil(b bool)`

 SetMachineSizeNil sets the value for MachineSize to be an explicit nil

### UnsetMachineSize
`func (o *ProjectEntryProject) UnsetMachineSize()`

UnsetMachineSize ensures that no value is present for MachineSize, not even an explicit nil
### GetMaxRevisions

`func (o *ProjectEntryProject) GetMaxRevisions() int32`

GetMaxRevisions returns the MaxRevisions field if non-nil, zero value otherwise.

### GetMaxRevisionsOk

`func (o *ProjectEntryProject) GetMaxRevisionsOk() (*int32, bool)`

GetMaxRevisionsOk returns a tuple with the MaxRevisions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxRevisions

`func (o *ProjectEntryProject) SetMaxRevisions(v int32)`

SetMaxRevisions sets MaxRevisions field to given value.


### SetMaxRevisionsNil

`func (o *ProjectEntryProject) SetMaxRevisionsNil(b bool)`

 SetMaxRevisionsNil sets the value for MaxRevisions to be an explicit nil

### UnsetMaxRevisions
`func (o *ProjectEntryProject) UnsetMaxRevisions()`

UnsetMaxRevisions ensures that no value is present for MaxRevisions, not even an explicit nil
### GetMayStop

`func (o *ProjectEntryProject) GetMayStop() bool`

GetMayStop returns the MayStop field if non-nil, zero value otherwise.

### GetMayStopOk

`func (o *ProjectEntryProject) GetMayStopOk() (*bool, bool)`

GetMayStopOk returns a tuple with the MayStop field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMayStop

`func (o *ProjectEntryProject) SetMayStop(v bool)`

SetMayStop sets MayStop field to given value.


### GetMobileTargetsInitialized

`func (o *ProjectEntryProject) GetMobileTargetsInitialized() bool`

GetMobileTargetsInitialized returns the MobileTargetsInitialized field if non-nil, zero value otherwise.

### GetMobileTargetsInitializedOk

`func (o *ProjectEntryProject) GetMobileTargetsInitializedOk() (*bool, bool)`

GetMobileTargetsInitializedOk returns a tuple with the MobileTargetsInitialized field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMobileTargetsInitialized

`func (o *ProjectEntryProject) SetMobileTargetsInitialized(v bool)`

SetMobileTargetsInitialized sets MobileTargetsInitialized field to given value.


### GetName

`func (o *ProjectEntryProject) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ProjectEntryProject) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ProjectEntryProject) SetName(v string)`

SetName sets Name field to given value.


### GetOrganizationId

`func (o *ProjectEntryProject) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ProjectEntryProject) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ProjectEntryProject) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetPauseReason

`func (o *ProjectEntryProject) GetPauseReason() string`

GetPauseReason returns the PauseReason field if non-nil, zero value otherwise.

### GetPauseReasonOk

`func (o *ProjectEntryProject) GetPauseReasonOk() (*string, bool)`

GetPauseReasonOk returns a tuple with the PauseReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPauseReason

`func (o *ProjectEntryProject) SetPauseReason(v string)`

SetPauseReason sets PauseReason field to given value.


### SetPauseReasonNil

`func (o *ProjectEntryProject) SetPauseReasonNil(b bool)`

 SetPauseReasonNil sets the value for PauseReason to be an explicit nil

### UnsetPauseReason
`func (o *ProjectEntryProject) UnsetPauseReason()`

UnsetPauseReason ensures that no value is present for PauseReason, not even an explicit nil
### GetPausedAt

`func (o *ProjectEntryProject) GetPausedAt() string`

GetPausedAt returns the PausedAt field if non-nil, zero value otherwise.

### GetPausedAtOk

`func (o *ProjectEntryProject) GetPausedAtOk() (*string, bool)`

GetPausedAtOk returns a tuple with the PausedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedAt

`func (o *ProjectEntryProject) SetPausedAt(v string)`

SetPausedAt sets PausedAt field to given value.


### SetPausedAtNil

`func (o *ProjectEntryProject) SetPausedAtNil(b bool)`

 SetPausedAtNil sets the value for PausedAt to be an explicit nil

### UnsetPausedAt
`func (o *ProjectEntryProject) UnsetPausedAt()`

UnsetPausedAt ensures that no value is present for PausedAt, not even an explicit nil
### GetPausedByUserId

`func (o *ProjectEntryProject) GetPausedByUserId() string`

GetPausedByUserId returns the PausedByUserId field if non-nil, zero value otherwise.

### GetPausedByUserIdOk

`func (o *ProjectEntryProject) GetPausedByUserIdOk() (*string, bool)`

GetPausedByUserIdOk returns a tuple with the PausedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedByUserId

`func (o *ProjectEntryProject) SetPausedByUserId(v string)`

SetPausedByUserId sets PausedByUserId field to given value.


### SetPausedByUserIdNil

`func (o *ProjectEntryProject) SetPausedByUserIdNil(b bool)`

 SetPausedByUserIdNil sets the value for PausedByUserId to be an explicit nil

### UnsetPausedByUserId
`func (o *ProjectEntryProject) UnsetPausedByUserId()`

UnsetPausedByUserId ensures that no value is present for PausedByUserId, not even an explicit nil
### GetPrUrl

`func (o *ProjectEntryProject) GetPrUrl() string`

GetPrUrl returns the PrUrl field if non-nil, zero value otherwise.

### GetPrUrlOk

`func (o *ProjectEntryProject) GetPrUrlOk() (*string, bool)`

GetPrUrlOk returns a tuple with the PrUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrUrl

`func (o *ProjectEntryProject) SetPrUrl(v string)`

SetPrUrl sets PrUrl field to given value.


### SetPrUrlNil

`func (o *ProjectEntryProject) SetPrUrlNil(b bool)`

 SetPrUrlNil sets the value for PrUrl to be an explicit nil

### UnsetPrUrl
`func (o *ProjectEntryProject) UnsetPrUrl()`

UnsetPrUrl ensures that no value is present for PrUrl, not even an explicit nil
### GetPreviewCommand

`func (o *ProjectEntryProject) GetPreviewCommand() string`

GetPreviewCommand returns the PreviewCommand field if non-nil, zero value otherwise.

### GetPreviewCommandOk

`func (o *ProjectEntryProject) GetPreviewCommandOk() (*string, bool)`

GetPreviewCommandOk returns a tuple with the PreviewCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewCommand

`func (o *ProjectEntryProject) SetPreviewCommand(v string)`

SetPreviewCommand sets PreviewCommand field to given value.


### SetPreviewCommandNil

`func (o *ProjectEntryProject) SetPreviewCommandNil(b bool)`

 SetPreviewCommandNil sets the value for PreviewCommand to be an explicit nil

### UnsetPreviewCommand
`func (o *ProjectEntryProject) UnsetPreviewCommand()`

UnsetPreviewCommand ensures that no value is present for PreviewCommand, not even an explicit nil
### GetPreviewMergedAt

`func (o *ProjectEntryProject) GetPreviewMergedAt() string`

GetPreviewMergedAt returns the PreviewMergedAt field if non-nil, zero value otherwise.

### GetPreviewMergedAtOk

`func (o *ProjectEntryProject) GetPreviewMergedAtOk() (*string, bool)`

GetPreviewMergedAtOk returns a tuple with the PreviewMergedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewMergedAt

`func (o *ProjectEntryProject) SetPreviewMergedAt(v string)`

SetPreviewMergedAt sets PreviewMergedAt field to given value.


### SetPreviewMergedAtNil

`func (o *ProjectEntryProject) SetPreviewMergedAtNil(b bool)`

 SetPreviewMergedAtNil sets the value for PreviewMergedAt to be an explicit nil

### UnsetPreviewMergedAt
`func (o *ProjectEntryProject) UnsetPreviewMergedAt()`

UnsetPreviewMergedAt ensures that no value is present for PreviewMergedAt, not even an explicit nil
### GetPreviewPort

`func (o *ProjectEntryProject) GetPreviewPort() int32`

GetPreviewPort returns the PreviewPort field if non-nil, zero value otherwise.

### GetPreviewPortOk

`func (o *ProjectEntryProject) GetPreviewPortOk() (*int32, bool)`

GetPreviewPortOk returns a tuple with the PreviewPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewPort

`func (o *ProjectEntryProject) SetPreviewPort(v int32)`

SetPreviewPort sets PreviewPort field to given value.


### SetPreviewPortNil

`func (o *ProjectEntryProject) SetPreviewPortNil(b bool)`

 SetPreviewPortNil sets the value for PreviewPort to be an explicit nil

### UnsetPreviewPort
`func (o *ProjectEntryProject) UnsetPreviewPort()`

UnsetPreviewPort ensures that no value is present for PreviewPort, not even an explicit nil
### GetProjectMirrorPolicy

`func (o *ProjectEntryProject) GetProjectMirrorPolicy() ProjectProjectMirrorPolicy`

GetProjectMirrorPolicy returns the ProjectMirrorPolicy field if non-nil, zero value otherwise.

### GetProjectMirrorPolicyOk

`func (o *ProjectEntryProject) GetProjectMirrorPolicyOk() (*ProjectProjectMirrorPolicy, bool)`

GetProjectMirrorPolicyOk returns a tuple with the ProjectMirrorPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectMirrorPolicy

`func (o *ProjectEntryProject) SetProjectMirrorPolicy(v ProjectProjectMirrorPolicy)`

SetProjectMirrorPolicy sets ProjectMirrorPolicy field to given value.


### SetProjectMirrorPolicyNil

`func (o *ProjectEntryProject) SetProjectMirrorPolicyNil(b bool)`

 SetProjectMirrorPolicyNil sets the value for ProjectMirrorPolicy to be an explicit nil

### UnsetProjectMirrorPolicy
`func (o *ProjectEntryProject) UnsetProjectMirrorPolicy()`

UnsetProjectMirrorPolicy ensures that no value is present for ProjectMirrorPolicy, not even an explicit nil
### GetRepos

`func (o *ProjectEntryProject) GetRepos() []ProjectReposInner`

GetRepos returns the Repos field if non-nil, zero value otherwise.

### GetReposOk

`func (o *ProjectEntryProject) GetReposOk() (*[]ProjectReposInner, bool)`

GetReposOk returns a tuple with the Repos field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepos

`func (o *ProjectEntryProject) SetRepos(v []ProjectReposInner)`

SetRepos sets Repos field to given value.


### GetRound

`func (o *ProjectEntryProject) GetRound() int32`

GetRound returns the Round field if non-nil, zero value otherwise.

### GetRoundOk

`func (o *ProjectEntryProject) GetRoundOk() (*int32, bool)`

GetRoundOk returns a tuple with the Round field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRound

`func (o *ProjectEntryProject) SetRound(v int32)`

SetRound sets Round field to given value.


### GetRuntime

`func (o *ProjectEntryProject) GetRuntime() ProjectRuntime`

GetRuntime returns the Runtime field if non-nil, zero value otherwise.

### GetRuntimeOk

`func (o *ProjectEntryProject) GetRuntimeOk() (*ProjectRuntime, bool)`

GetRuntimeOk returns a tuple with the Runtime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuntime

`func (o *ProjectEntryProject) SetRuntime(v ProjectRuntime)`

SetRuntime sets Runtime field to given value.


### GetSetupReport

`func (o *ProjectEntryProject) GetSetupReport() ProjectSetupReport`

GetSetupReport returns the SetupReport field if non-nil, zero value otherwise.

### GetSetupReportOk

`func (o *ProjectEntryProject) GetSetupReportOk() (*ProjectSetupReport, bool)`

GetSetupReportOk returns a tuple with the SetupReport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetupReport

`func (o *ProjectEntryProject) SetSetupReport(v ProjectSetupReport)`

SetSetupReport sets SetupReport field to given value.


### SetSetupReportNil

`func (o *ProjectEntryProject) SetSetupReportNil(b bool)`

 SetSetupReportNil sets the value for SetupReport to be an explicit nil

### UnsetSetupReport
`func (o *ProjectEntryProject) UnsetSetupReport()`

UnsetSetupReport ensures that no value is present for SetupReport, not even an explicit nil
### GetSlug

`func (o *ProjectEntryProject) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *ProjectEntryProject) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *ProjectEntryProject) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetSources

`func (o *ProjectEntryProject) GetSources() ProjectSources`

GetSources returns the Sources field if non-nil, zero value otherwise.

### GetSourcesOk

`func (o *ProjectEntryProject) GetSourcesOk() (*ProjectSources, bool)`

GetSourcesOk returns a tuple with the Sources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSources

`func (o *ProjectEntryProject) SetSources(v ProjectSources)`

SetSources sets Sources field to given value.


### GetStack

`func (o *ProjectEntryProject) GetStack() string`

GetStack returns the Stack field if non-nil, zero value otherwise.

### GetStackOk

`func (o *ProjectEntryProject) GetStackOk() (*string, bool)`

GetStackOk returns a tuple with the Stack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStack

`func (o *ProjectEntryProject) SetStack(v string)`

SetStack sets Stack field to given value.


### GetStalledRevisions

`func (o *ProjectEntryProject) GetStalledRevisions() int32`

GetStalledRevisions returns the StalledRevisions field if non-nil, zero value otherwise.

### GetStalledRevisionsOk

`func (o *ProjectEntryProject) GetStalledRevisionsOk() (*int32, bool)`

GetStalledRevisionsOk returns a tuple with the StalledRevisions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStalledRevisions

`func (o *ProjectEntryProject) SetStalledRevisions(v int32)`

SetStalledRevisions sets StalledRevisions field to given value.


### GetStatus

`func (o *ProjectEntryProject) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProjectEntryProject) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProjectEntryProject) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetStopState

`func (o *ProjectEntryProject) GetStopState() string`

GetStopState returns the StopState field if non-nil, zero value otherwise.

### GetStopStateOk

`func (o *ProjectEntryProject) GetStopStateOk() (*string, bool)`

GetStopStateOk returns a tuple with the StopState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStopState

`func (o *ProjectEntryProject) SetStopState(v string)`

SetStopState sets StopState field to given value.


### GetTier

`func (o *ProjectEntryProject) GetTier() string`

GetTier returns the Tier field if non-nil, zero value otherwise.

### GetTierOk

`func (o *ProjectEntryProject) GetTierOk() (*string, bool)`

GetTierOk returns a tuple with the Tier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTier

`func (o *ProjectEntryProject) SetTier(v string)`

SetTier sets Tier field to given value.


### SetTierNil

`func (o *ProjectEntryProject) SetTierNil(b bool)`

 SetTierNil sets the value for Tier to be an explicit nil

### UnsetTier
`func (o *ProjectEntryProject) UnsetTier()`

UnsetTier ensures that no value is present for Tier, not even an explicit nil
### GetUseWorkspaceBrand

`func (o *ProjectEntryProject) GetUseWorkspaceBrand() bool`

GetUseWorkspaceBrand returns the UseWorkspaceBrand field if non-nil, zero value otherwise.

### GetUseWorkspaceBrandOk

`func (o *ProjectEntryProject) GetUseWorkspaceBrandOk() (*bool, bool)`

GetUseWorkspaceBrandOk returns a tuple with the UseWorkspaceBrand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseWorkspaceBrand

`func (o *ProjectEntryProject) SetUseWorkspaceBrand(v bool)`

SetUseWorkspaceBrand sets UseWorkspaceBrand field to given value.


### GetVerifyCommand

`func (o *ProjectEntryProject) GetVerifyCommand() string`

GetVerifyCommand returns the VerifyCommand field if non-nil, zero value otherwise.

### GetVerifyCommandOk

`func (o *ProjectEntryProject) GetVerifyCommandOk() (*string, bool)`

GetVerifyCommandOk returns a tuple with the VerifyCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerifyCommand

`func (o *ProjectEntryProject) SetVerifyCommand(v string)`

SetVerifyCommand sets VerifyCommand field to given value.


### SetVerifyCommandNil

`func (o *ProjectEntryProject) SetVerifyCommandNil(b bool)`

 SetVerifyCommandNil sets the value for VerifyCommand to be an explicit nil

### UnsetVerifyCommand
`func (o *ProjectEntryProject) UnsetVerifyCommand()`

UnsetVerifyCommand ensures that no value is present for VerifyCommand, not even an explicit nil
### GetViewerCanAccessCanvas

`func (o *ProjectEntryProject) GetViewerCanAccessCanvas() bool`

GetViewerCanAccessCanvas returns the ViewerCanAccessCanvas field if non-nil, zero value otherwise.

### GetViewerCanAccessCanvasOk

`func (o *ProjectEntryProject) GetViewerCanAccessCanvasOk() (*bool, bool)`

GetViewerCanAccessCanvasOk returns a tuple with the ViewerCanAccessCanvas field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViewerCanAccessCanvas

`func (o *ProjectEntryProject) SetViewerCanAccessCanvas(v bool)`

SetViewerCanAccessCanvas sets ViewerCanAccessCanvas field to given value.


### GetViewerCanMessage

`func (o *ProjectEntryProject) GetViewerCanMessage() bool`

GetViewerCanMessage returns the ViewerCanMessage field if non-nil, zero value otherwise.

### GetViewerCanMessageOk

`func (o *ProjectEntryProject) GetViewerCanMessageOk() (*bool, bool)`

GetViewerCanMessageOk returns a tuple with the ViewerCanMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViewerCanMessage

`func (o *ProjectEntryProject) SetViewerCanMessage(v bool)`

SetViewerCanMessage sets ViewerCanMessage field to given value.


### GetViewerCanSeeInsights

`func (o *ProjectEntryProject) GetViewerCanSeeInsights() bool`

GetViewerCanSeeInsights returns the ViewerCanSeeInsights field if non-nil, zero value otherwise.

### GetViewerCanSeeInsightsOk

`func (o *ProjectEntryProject) GetViewerCanSeeInsightsOk() (*bool, bool)`

GetViewerCanSeeInsightsOk returns a tuple with the ViewerCanSeeInsights field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViewerCanSeeInsights

`func (o *ProjectEntryProject) SetViewerCanSeeInsights(v bool)`

SetViewerCanSeeInsights sets ViewerCanSeeInsights field to given value.


### GetVisibility

`func (o *ProjectEntryProject) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *ProjectEntryProject) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *ProjectEntryProject) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


