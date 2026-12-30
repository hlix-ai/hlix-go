# ProjectCreated

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ArchivedAt** | **NullableString** |  |
**AssignedUserId** | **NullableString** |  |
**AutopilotName** | **NullableString** |  |
**AutopilotState** | [**NullableProjectAutopilotState**](ProjectAutopilotState.md) |  |
**BranchNames** | **string** |  |
**BranchPrefix** | **NullableString** |  |
**BranchPrefixLockedAt** | **NullableString** |  |
**Brief** | **NullableString** |  |
**ClaudeMd** | **NullableString** |  |
**ClientAccountId** | **NullableString** |  |
**ClustersNotAttached** | Pointer to **string** |  | [optional]
**CompletedAtLastRevision** | **int32** |  |
**CostCapMicros** | **NullableInt64** |  |
**CreatedAt** | **string** |  |
**CustomDomain** | **NullableString** |  |
**CycleCap** | **NullableInt32** |  |
**DeliversCycles** | **bool** |  |
**DeliveryMode** | **NullableString** |  |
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
**MobileTargetsInitialized** | **bool** |  |
**Name** | **string** |  |
**OrganizationId** | **string** |  |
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
**Tier** | **NullableString** |  |
**UseWorkspaceBrand** | **bool** |  |
**VerifyCommand** | **NullableString** |  |
**Visibility** | **string** |  |

## Methods

### NewProjectCreated

`func NewProjectCreated(archivedAt NullableString, assignedUserId NullableString, autopilotName NullableString, autopilotState NullableProjectAutopilotState, branchNames string, branchPrefix NullableString, branchPrefixLockedAt NullableString, brief NullableString, claudeMd NullableString, clientAccountId NullableString, completedAtLastRevision int32, costCapMicros NullableInt64, createdAt string, customDomain NullableString, cycleCap NullableInt32, deliversCycles bool, deliveryMode NullableString, designFirst bool, detectedCommands NullableProjectDetectedCommands, detectedStack NullableProjectDetectedStack, environmentSnapshot NullableProjectEnvironmentSnapshot, growthAutopilot bool, growthDailyBudgetMicros NullableInt64, growthSendingSchedule NullableClusterGrowthCampaignsCampaignsInnerSendingSchedule, hasCampaigns bool, homeAgentId NullableString, id string, initialProposalRequired bool, isDefault bool, isSample bool, iteration int32, machineSize NullableString, maxRevisions NullableInt32, mobileTargetsInitialized bool, name string, organizationId string, pausedAt NullableString, pausedByUserId NullableString, prUrl NullableString, previewCommand NullableString, previewMergedAt NullableString, previewPort NullableInt32, projectMirrorPolicy NullableProjectProjectMirrorPolicy, repos []ProjectReposInner, round int32, runtime ProjectRuntime, setupReport NullableProjectSetupReport, slug string, sources ProjectSources, stack string, stalledRevisions int32, tier NullableString, useWorkspaceBrand bool, verifyCommand NullableString, visibility string, ) *ProjectCreated`

NewProjectCreated instantiates a new ProjectCreated object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectCreatedWithDefaults

`func NewProjectCreatedWithDefaults() *ProjectCreated`

NewProjectCreatedWithDefaults instantiates a new ProjectCreated object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetArchivedAt

`func (o *ProjectCreated) GetArchivedAt() string`

GetArchivedAt returns the ArchivedAt field if non-nil, zero value otherwise.

### GetArchivedAtOk

`func (o *ProjectCreated) GetArchivedAtOk() (*string, bool)`

GetArchivedAtOk returns a tuple with the ArchivedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchivedAt

`func (o *ProjectCreated) SetArchivedAt(v string)`

SetArchivedAt sets ArchivedAt field to given value.


### SetArchivedAtNil

`func (o *ProjectCreated) SetArchivedAtNil(b bool)`

 SetArchivedAtNil sets the value for ArchivedAt to be an explicit nil

### UnsetArchivedAt
`func (o *ProjectCreated) UnsetArchivedAt()`

UnsetArchivedAt ensures that no value is present for ArchivedAt, not even an explicit nil
### GetAssignedUserId

`func (o *ProjectCreated) GetAssignedUserId() string`

GetAssignedUserId returns the AssignedUserId field if non-nil, zero value otherwise.

### GetAssignedUserIdOk

`func (o *ProjectCreated) GetAssignedUserIdOk() (*string, bool)`

GetAssignedUserIdOk returns a tuple with the AssignedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedUserId

`func (o *ProjectCreated) SetAssignedUserId(v string)`

SetAssignedUserId sets AssignedUserId field to given value.


### SetAssignedUserIdNil

`func (o *ProjectCreated) SetAssignedUserIdNil(b bool)`

 SetAssignedUserIdNil sets the value for AssignedUserId to be an explicit nil

### UnsetAssignedUserId
`func (o *ProjectCreated) UnsetAssignedUserId()`

UnsetAssignedUserId ensures that no value is present for AssignedUserId, not even an explicit nil
### GetAutopilotName

`func (o *ProjectCreated) GetAutopilotName() string`

GetAutopilotName returns the AutopilotName field if non-nil, zero value otherwise.

### GetAutopilotNameOk

`func (o *ProjectCreated) GetAutopilotNameOk() (*string, bool)`

GetAutopilotNameOk returns a tuple with the AutopilotName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutopilotName

`func (o *ProjectCreated) SetAutopilotName(v string)`

SetAutopilotName sets AutopilotName field to given value.


### SetAutopilotNameNil

`func (o *ProjectCreated) SetAutopilotNameNil(b bool)`

 SetAutopilotNameNil sets the value for AutopilotName to be an explicit nil

### UnsetAutopilotName
`func (o *ProjectCreated) UnsetAutopilotName()`

UnsetAutopilotName ensures that no value is present for AutopilotName, not even an explicit nil
### GetAutopilotState

`func (o *ProjectCreated) GetAutopilotState() ProjectAutopilotState`

GetAutopilotState returns the AutopilotState field if non-nil, zero value otherwise.

### GetAutopilotStateOk

`func (o *ProjectCreated) GetAutopilotStateOk() (*ProjectAutopilotState, bool)`

GetAutopilotStateOk returns a tuple with the AutopilotState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutopilotState

`func (o *ProjectCreated) SetAutopilotState(v ProjectAutopilotState)`

SetAutopilotState sets AutopilotState field to given value.


### SetAutopilotStateNil

`func (o *ProjectCreated) SetAutopilotStateNil(b bool)`

 SetAutopilotStateNil sets the value for AutopilotState to be an explicit nil

### UnsetAutopilotState
`func (o *ProjectCreated) UnsetAutopilotState()`

UnsetAutopilotState ensures that no value is present for AutopilotState, not even an explicit nil
### GetBranchNames

`func (o *ProjectCreated) GetBranchNames() string`

GetBranchNames returns the BranchNames field if non-nil, zero value otherwise.

### GetBranchNamesOk

`func (o *ProjectCreated) GetBranchNamesOk() (*string, bool)`

GetBranchNamesOk returns a tuple with the BranchNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchNames

`func (o *ProjectCreated) SetBranchNames(v string)`

SetBranchNames sets BranchNames field to given value.


### GetBranchPrefix

`func (o *ProjectCreated) GetBranchPrefix() string`

GetBranchPrefix returns the BranchPrefix field if non-nil, zero value otherwise.

### GetBranchPrefixOk

`func (o *ProjectCreated) GetBranchPrefixOk() (*string, bool)`

GetBranchPrefixOk returns a tuple with the BranchPrefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchPrefix

`func (o *ProjectCreated) SetBranchPrefix(v string)`

SetBranchPrefix sets BranchPrefix field to given value.


### SetBranchPrefixNil

`func (o *ProjectCreated) SetBranchPrefixNil(b bool)`

 SetBranchPrefixNil sets the value for BranchPrefix to be an explicit nil

### UnsetBranchPrefix
`func (o *ProjectCreated) UnsetBranchPrefix()`

UnsetBranchPrefix ensures that no value is present for BranchPrefix, not even an explicit nil
### GetBranchPrefixLockedAt

`func (o *ProjectCreated) GetBranchPrefixLockedAt() string`

GetBranchPrefixLockedAt returns the BranchPrefixLockedAt field if non-nil, zero value otherwise.

### GetBranchPrefixLockedAtOk

`func (o *ProjectCreated) GetBranchPrefixLockedAtOk() (*string, bool)`

GetBranchPrefixLockedAtOk returns a tuple with the BranchPrefixLockedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchPrefixLockedAt

`func (o *ProjectCreated) SetBranchPrefixLockedAt(v string)`

SetBranchPrefixLockedAt sets BranchPrefixLockedAt field to given value.


### SetBranchPrefixLockedAtNil

`func (o *ProjectCreated) SetBranchPrefixLockedAtNil(b bool)`

 SetBranchPrefixLockedAtNil sets the value for BranchPrefixLockedAt to be an explicit nil

### UnsetBranchPrefixLockedAt
`func (o *ProjectCreated) UnsetBranchPrefixLockedAt()`

UnsetBranchPrefixLockedAt ensures that no value is present for BranchPrefixLockedAt, not even an explicit nil
### GetBrief

`func (o *ProjectCreated) GetBrief() string`

GetBrief returns the Brief field if non-nil, zero value otherwise.

### GetBriefOk

`func (o *ProjectCreated) GetBriefOk() (*string, bool)`

GetBriefOk returns a tuple with the Brief field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrief

`func (o *ProjectCreated) SetBrief(v string)`

SetBrief sets Brief field to given value.


### SetBriefNil

`func (o *ProjectCreated) SetBriefNil(b bool)`

 SetBriefNil sets the value for Brief to be an explicit nil

### UnsetBrief
`func (o *ProjectCreated) UnsetBrief()`

UnsetBrief ensures that no value is present for Brief, not even an explicit nil
### GetClaudeMd

`func (o *ProjectCreated) GetClaudeMd() string`

GetClaudeMd returns the ClaudeMd field if non-nil, zero value otherwise.

### GetClaudeMdOk

`func (o *ProjectCreated) GetClaudeMdOk() (*string, bool)`

GetClaudeMdOk returns a tuple with the ClaudeMd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaudeMd

`func (o *ProjectCreated) SetClaudeMd(v string)`

SetClaudeMd sets ClaudeMd field to given value.


### SetClaudeMdNil

`func (o *ProjectCreated) SetClaudeMdNil(b bool)`

 SetClaudeMdNil sets the value for ClaudeMd to be an explicit nil

### UnsetClaudeMd
`func (o *ProjectCreated) UnsetClaudeMd()`

UnsetClaudeMd ensures that no value is present for ClaudeMd, not even an explicit nil
### GetClientAccountId

`func (o *ProjectCreated) GetClientAccountId() string`

GetClientAccountId returns the ClientAccountId field if non-nil, zero value otherwise.

### GetClientAccountIdOk

`func (o *ProjectCreated) GetClientAccountIdOk() (*string, bool)`

GetClientAccountIdOk returns a tuple with the ClientAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientAccountId

`func (o *ProjectCreated) SetClientAccountId(v string)`

SetClientAccountId sets ClientAccountId field to given value.


### SetClientAccountIdNil

`func (o *ProjectCreated) SetClientAccountIdNil(b bool)`

 SetClientAccountIdNil sets the value for ClientAccountId to be an explicit nil

### UnsetClientAccountId
`func (o *ProjectCreated) UnsetClientAccountId()`

UnsetClientAccountId ensures that no value is present for ClientAccountId, not even an explicit nil
### GetClustersNotAttached

`func (o *ProjectCreated) GetClustersNotAttached() string`

GetClustersNotAttached returns the ClustersNotAttached field if non-nil, zero value otherwise.

### GetClustersNotAttachedOk

`func (o *ProjectCreated) GetClustersNotAttachedOk() (*string, bool)`

GetClustersNotAttachedOk returns a tuple with the ClustersNotAttached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClustersNotAttached

`func (o *ProjectCreated) SetClustersNotAttached(v string)`

SetClustersNotAttached sets ClustersNotAttached field to given value.

### HasClustersNotAttached

`func (o *ProjectCreated) HasClustersNotAttached() bool`

HasClustersNotAttached returns a boolean if a field has been set.

### GetCompletedAtLastRevision

`func (o *ProjectCreated) GetCompletedAtLastRevision() int32`

GetCompletedAtLastRevision returns the CompletedAtLastRevision field if non-nil, zero value otherwise.

### GetCompletedAtLastRevisionOk

`func (o *ProjectCreated) GetCompletedAtLastRevisionOk() (*int32, bool)`

GetCompletedAtLastRevisionOk returns a tuple with the CompletedAtLastRevision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletedAtLastRevision

`func (o *ProjectCreated) SetCompletedAtLastRevision(v int32)`

SetCompletedAtLastRevision sets CompletedAtLastRevision field to given value.


### GetCostCapMicros

`func (o *ProjectCreated) GetCostCapMicros() int64`

GetCostCapMicros returns the CostCapMicros field if non-nil, zero value otherwise.

### GetCostCapMicrosOk

`func (o *ProjectCreated) GetCostCapMicrosOk() (*int64, bool)`

GetCostCapMicrosOk returns a tuple with the CostCapMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostCapMicros

`func (o *ProjectCreated) SetCostCapMicros(v int64)`

SetCostCapMicros sets CostCapMicros field to given value.


### SetCostCapMicrosNil

`func (o *ProjectCreated) SetCostCapMicrosNil(b bool)`

 SetCostCapMicrosNil sets the value for CostCapMicros to be an explicit nil

### UnsetCostCapMicros
`func (o *ProjectCreated) UnsetCostCapMicros()`

UnsetCostCapMicros ensures that no value is present for CostCapMicros, not even an explicit nil
### GetCreatedAt

`func (o *ProjectCreated) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ProjectCreated) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ProjectCreated) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCustomDomain

`func (o *ProjectCreated) GetCustomDomain() string`

GetCustomDomain returns the CustomDomain field if non-nil, zero value otherwise.

### GetCustomDomainOk

`func (o *ProjectCreated) GetCustomDomainOk() (*string, bool)`

GetCustomDomainOk returns a tuple with the CustomDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomDomain

`func (o *ProjectCreated) SetCustomDomain(v string)`

SetCustomDomain sets CustomDomain field to given value.


### SetCustomDomainNil

`func (o *ProjectCreated) SetCustomDomainNil(b bool)`

 SetCustomDomainNil sets the value for CustomDomain to be an explicit nil

### UnsetCustomDomain
`func (o *ProjectCreated) UnsetCustomDomain()`

UnsetCustomDomain ensures that no value is present for CustomDomain, not even an explicit nil
### GetCycleCap

`func (o *ProjectCreated) GetCycleCap() int32`

GetCycleCap returns the CycleCap field if non-nil, zero value otherwise.

### GetCycleCapOk

`func (o *ProjectCreated) GetCycleCapOk() (*int32, bool)`

GetCycleCapOk returns a tuple with the CycleCap field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleCap

`func (o *ProjectCreated) SetCycleCap(v int32)`

SetCycleCap sets CycleCap field to given value.


### SetCycleCapNil

`func (o *ProjectCreated) SetCycleCapNil(b bool)`

 SetCycleCapNil sets the value for CycleCap to be an explicit nil

### UnsetCycleCap
`func (o *ProjectCreated) UnsetCycleCap()`

UnsetCycleCap ensures that no value is present for CycleCap, not even an explicit nil
### GetDeliversCycles

`func (o *ProjectCreated) GetDeliversCycles() bool`

GetDeliversCycles returns the DeliversCycles field if non-nil, zero value otherwise.

### GetDeliversCyclesOk

`func (o *ProjectCreated) GetDeliversCyclesOk() (*bool, bool)`

GetDeliversCyclesOk returns a tuple with the DeliversCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliversCycles

`func (o *ProjectCreated) SetDeliversCycles(v bool)`

SetDeliversCycles sets DeliversCycles field to given value.


### GetDeliveryMode

`func (o *ProjectCreated) GetDeliveryMode() string`

GetDeliveryMode returns the DeliveryMode field if non-nil, zero value otherwise.

### GetDeliveryModeOk

`func (o *ProjectCreated) GetDeliveryModeOk() (*string, bool)`

GetDeliveryModeOk returns a tuple with the DeliveryMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryMode

`func (o *ProjectCreated) SetDeliveryMode(v string)`

SetDeliveryMode sets DeliveryMode field to given value.


### SetDeliveryModeNil

`func (o *ProjectCreated) SetDeliveryModeNil(b bool)`

 SetDeliveryModeNil sets the value for DeliveryMode to be an explicit nil

### UnsetDeliveryMode
`func (o *ProjectCreated) UnsetDeliveryMode()`

UnsetDeliveryMode ensures that no value is present for DeliveryMode, not even an explicit nil
### GetDesignFirst

`func (o *ProjectCreated) GetDesignFirst() bool`

GetDesignFirst returns the DesignFirst field if non-nil, zero value otherwise.

### GetDesignFirstOk

`func (o *ProjectCreated) GetDesignFirstOk() (*bool, bool)`

GetDesignFirstOk returns a tuple with the DesignFirst field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesignFirst

`func (o *ProjectCreated) SetDesignFirst(v bool)`

SetDesignFirst sets DesignFirst field to given value.


### GetDetectedCommands

`func (o *ProjectCreated) GetDetectedCommands() ProjectDetectedCommands`

GetDetectedCommands returns the DetectedCommands field if non-nil, zero value otherwise.

### GetDetectedCommandsOk

`func (o *ProjectCreated) GetDetectedCommandsOk() (*ProjectDetectedCommands, bool)`

GetDetectedCommandsOk returns a tuple with the DetectedCommands field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedCommands

`func (o *ProjectCreated) SetDetectedCommands(v ProjectDetectedCommands)`

SetDetectedCommands sets DetectedCommands field to given value.


### SetDetectedCommandsNil

`func (o *ProjectCreated) SetDetectedCommandsNil(b bool)`

 SetDetectedCommandsNil sets the value for DetectedCommands to be an explicit nil

### UnsetDetectedCommands
`func (o *ProjectCreated) UnsetDetectedCommands()`

UnsetDetectedCommands ensures that no value is present for DetectedCommands, not even an explicit nil
### GetDetectedStack

`func (o *ProjectCreated) GetDetectedStack() ProjectDetectedStack`

GetDetectedStack returns the DetectedStack field if non-nil, zero value otherwise.

### GetDetectedStackOk

`func (o *ProjectCreated) GetDetectedStackOk() (*ProjectDetectedStack, bool)`

GetDetectedStackOk returns a tuple with the DetectedStack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedStack

`func (o *ProjectCreated) SetDetectedStack(v ProjectDetectedStack)`

SetDetectedStack sets DetectedStack field to given value.


### SetDetectedStackNil

`func (o *ProjectCreated) SetDetectedStackNil(b bool)`

 SetDetectedStackNil sets the value for DetectedStack to be an explicit nil

### UnsetDetectedStack
`func (o *ProjectCreated) UnsetDetectedStack()`

UnsetDetectedStack ensures that no value is present for DetectedStack, not even an explicit nil
### GetEnvironmentSnapshot

`func (o *ProjectCreated) GetEnvironmentSnapshot() ProjectEnvironmentSnapshot`

GetEnvironmentSnapshot returns the EnvironmentSnapshot field if non-nil, zero value otherwise.

### GetEnvironmentSnapshotOk

`func (o *ProjectCreated) GetEnvironmentSnapshotOk() (*ProjectEnvironmentSnapshot, bool)`

GetEnvironmentSnapshotOk returns a tuple with the EnvironmentSnapshot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentSnapshot

`func (o *ProjectCreated) SetEnvironmentSnapshot(v ProjectEnvironmentSnapshot)`

SetEnvironmentSnapshot sets EnvironmentSnapshot field to given value.


### SetEnvironmentSnapshotNil

`func (o *ProjectCreated) SetEnvironmentSnapshotNil(b bool)`

 SetEnvironmentSnapshotNil sets the value for EnvironmentSnapshot to be an explicit nil

### UnsetEnvironmentSnapshot
`func (o *ProjectCreated) UnsetEnvironmentSnapshot()`

UnsetEnvironmentSnapshot ensures that no value is present for EnvironmentSnapshot, not even an explicit nil
### GetGrowthAutopilot

`func (o *ProjectCreated) GetGrowthAutopilot() bool`

GetGrowthAutopilot returns the GrowthAutopilot field if non-nil, zero value otherwise.

### GetGrowthAutopilotOk

`func (o *ProjectCreated) GetGrowthAutopilotOk() (*bool, bool)`

GetGrowthAutopilotOk returns a tuple with the GrowthAutopilot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrowthAutopilot

`func (o *ProjectCreated) SetGrowthAutopilot(v bool)`

SetGrowthAutopilot sets GrowthAutopilot field to given value.


### GetGrowthDailyBudgetMicros

`func (o *ProjectCreated) GetGrowthDailyBudgetMicros() int64`

GetGrowthDailyBudgetMicros returns the GrowthDailyBudgetMicros field if non-nil, zero value otherwise.

### GetGrowthDailyBudgetMicrosOk

`func (o *ProjectCreated) GetGrowthDailyBudgetMicrosOk() (*int64, bool)`

GetGrowthDailyBudgetMicrosOk returns a tuple with the GrowthDailyBudgetMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrowthDailyBudgetMicros

`func (o *ProjectCreated) SetGrowthDailyBudgetMicros(v int64)`

SetGrowthDailyBudgetMicros sets GrowthDailyBudgetMicros field to given value.


### SetGrowthDailyBudgetMicrosNil

`func (o *ProjectCreated) SetGrowthDailyBudgetMicrosNil(b bool)`

 SetGrowthDailyBudgetMicrosNil sets the value for GrowthDailyBudgetMicros to be an explicit nil

### UnsetGrowthDailyBudgetMicros
`func (o *ProjectCreated) UnsetGrowthDailyBudgetMicros()`

UnsetGrowthDailyBudgetMicros ensures that no value is present for GrowthDailyBudgetMicros, not even an explicit nil
### GetGrowthSendingSchedule

`func (o *ProjectCreated) GetGrowthSendingSchedule() ClusterGrowthCampaignsCampaignsInnerSendingSchedule`

GetGrowthSendingSchedule returns the GrowthSendingSchedule field if non-nil, zero value otherwise.

### GetGrowthSendingScheduleOk

`func (o *ProjectCreated) GetGrowthSendingScheduleOk() (*ClusterGrowthCampaignsCampaignsInnerSendingSchedule, bool)`

GetGrowthSendingScheduleOk returns a tuple with the GrowthSendingSchedule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrowthSendingSchedule

`func (o *ProjectCreated) SetGrowthSendingSchedule(v ClusterGrowthCampaignsCampaignsInnerSendingSchedule)`

SetGrowthSendingSchedule sets GrowthSendingSchedule field to given value.


### SetGrowthSendingScheduleNil

`func (o *ProjectCreated) SetGrowthSendingScheduleNil(b bool)`

 SetGrowthSendingScheduleNil sets the value for GrowthSendingSchedule to be an explicit nil

### UnsetGrowthSendingSchedule
`func (o *ProjectCreated) UnsetGrowthSendingSchedule()`

UnsetGrowthSendingSchedule ensures that no value is present for GrowthSendingSchedule, not even an explicit nil
### GetHasCampaigns

`func (o *ProjectCreated) GetHasCampaigns() bool`

GetHasCampaigns returns the HasCampaigns field if non-nil, zero value otherwise.

### GetHasCampaignsOk

`func (o *ProjectCreated) GetHasCampaignsOk() (*bool, bool)`

GetHasCampaignsOk returns a tuple with the HasCampaigns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasCampaigns

`func (o *ProjectCreated) SetHasCampaigns(v bool)`

SetHasCampaigns sets HasCampaigns field to given value.


### GetHomeAgentId

`func (o *ProjectCreated) GetHomeAgentId() string`

GetHomeAgentId returns the HomeAgentId field if non-nil, zero value otherwise.

### GetHomeAgentIdOk

`func (o *ProjectCreated) GetHomeAgentIdOk() (*string, bool)`

GetHomeAgentIdOk returns a tuple with the HomeAgentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHomeAgentId

`func (o *ProjectCreated) SetHomeAgentId(v string)`

SetHomeAgentId sets HomeAgentId field to given value.


### SetHomeAgentIdNil

`func (o *ProjectCreated) SetHomeAgentIdNil(b bool)`

 SetHomeAgentIdNil sets the value for HomeAgentId to be an explicit nil

### UnsetHomeAgentId
`func (o *ProjectCreated) UnsetHomeAgentId()`

UnsetHomeAgentId ensures that no value is present for HomeAgentId, not even an explicit nil
### GetId

`func (o *ProjectCreated) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectCreated) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectCreated) SetId(v string)`

SetId sets Id field to given value.


### GetInitialProposalRequired

`func (o *ProjectCreated) GetInitialProposalRequired() bool`

GetInitialProposalRequired returns the InitialProposalRequired field if non-nil, zero value otherwise.

### GetInitialProposalRequiredOk

`func (o *ProjectCreated) GetInitialProposalRequiredOk() (*bool, bool)`

GetInitialProposalRequiredOk returns a tuple with the InitialProposalRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitialProposalRequired

`func (o *ProjectCreated) SetInitialProposalRequired(v bool)`

SetInitialProposalRequired sets InitialProposalRequired field to given value.


### GetIsDefault

`func (o *ProjectCreated) GetIsDefault() bool`

GetIsDefault returns the IsDefault field if non-nil, zero value otherwise.

### GetIsDefaultOk

`func (o *ProjectCreated) GetIsDefaultOk() (*bool, bool)`

GetIsDefaultOk returns a tuple with the IsDefault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDefault

`func (o *ProjectCreated) SetIsDefault(v bool)`

SetIsDefault sets IsDefault field to given value.


### GetIsSample

`func (o *ProjectCreated) GetIsSample() bool`

GetIsSample returns the IsSample field if non-nil, zero value otherwise.

### GetIsSampleOk

`func (o *ProjectCreated) GetIsSampleOk() (*bool, bool)`

GetIsSampleOk returns a tuple with the IsSample field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSample

`func (o *ProjectCreated) SetIsSample(v bool)`

SetIsSample sets IsSample field to given value.


### GetIteration

`func (o *ProjectCreated) GetIteration() int32`

GetIteration returns the Iteration field if non-nil, zero value otherwise.

### GetIterationOk

`func (o *ProjectCreated) GetIterationOk() (*int32, bool)`

GetIterationOk returns a tuple with the Iteration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIteration

`func (o *ProjectCreated) SetIteration(v int32)`

SetIteration sets Iteration field to given value.


### GetMachineSize

`func (o *ProjectCreated) GetMachineSize() string`

GetMachineSize returns the MachineSize field if non-nil, zero value otherwise.

### GetMachineSizeOk

`func (o *ProjectCreated) GetMachineSizeOk() (*string, bool)`

GetMachineSizeOk returns a tuple with the MachineSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachineSize

`func (o *ProjectCreated) SetMachineSize(v string)`

SetMachineSize sets MachineSize field to given value.


### SetMachineSizeNil

`func (o *ProjectCreated) SetMachineSizeNil(b bool)`

 SetMachineSizeNil sets the value for MachineSize to be an explicit nil

### UnsetMachineSize
`func (o *ProjectCreated) UnsetMachineSize()`

UnsetMachineSize ensures that no value is present for MachineSize, not even an explicit nil
### GetMaxRevisions

`func (o *ProjectCreated) GetMaxRevisions() int32`

GetMaxRevisions returns the MaxRevisions field if non-nil, zero value otherwise.

### GetMaxRevisionsOk

`func (o *ProjectCreated) GetMaxRevisionsOk() (*int32, bool)`

GetMaxRevisionsOk returns a tuple with the MaxRevisions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxRevisions

`func (o *ProjectCreated) SetMaxRevisions(v int32)`

SetMaxRevisions sets MaxRevisions field to given value.


### SetMaxRevisionsNil

`func (o *ProjectCreated) SetMaxRevisionsNil(b bool)`

 SetMaxRevisionsNil sets the value for MaxRevisions to be an explicit nil

### UnsetMaxRevisions
`func (o *ProjectCreated) UnsetMaxRevisions()`

UnsetMaxRevisions ensures that no value is present for MaxRevisions, not even an explicit nil
### GetMobileTargetsInitialized

`func (o *ProjectCreated) GetMobileTargetsInitialized() bool`

GetMobileTargetsInitialized returns the MobileTargetsInitialized field if non-nil, zero value otherwise.

### GetMobileTargetsInitializedOk

`func (o *ProjectCreated) GetMobileTargetsInitializedOk() (*bool, bool)`

GetMobileTargetsInitializedOk returns a tuple with the MobileTargetsInitialized field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMobileTargetsInitialized

`func (o *ProjectCreated) SetMobileTargetsInitialized(v bool)`

SetMobileTargetsInitialized sets MobileTargetsInitialized field to given value.


### GetName

`func (o *ProjectCreated) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ProjectCreated) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ProjectCreated) SetName(v string)`

SetName sets Name field to given value.


### GetOrganizationId

`func (o *ProjectCreated) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ProjectCreated) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ProjectCreated) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetPausedAt

`func (o *ProjectCreated) GetPausedAt() string`

GetPausedAt returns the PausedAt field if non-nil, zero value otherwise.

### GetPausedAtOk

`func (o *ProjectCreated) GetPausedAtOk() (*string, bool)`

GetPausedAtOk returns a tuple with the PausedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedAt

`func (o *ProjectCreated) SetPausedAt(v string)`

SetPausedAt sets PausedAt field to given value.


### SetPausedAtNil

`func (o *ProjectCreated) SetPausedAtNil(b bool)`

 SetPausedAtNil sets the value for PausedAt to be an explicit nil

### UnsetPausedAt
`func (o *ProjectCreated) UnsetPausedAt()`

UnsetPausedAt ensures that no value is present for PausedAt, not even an explicit nil
### GetPausedByUserId

`func (o *ProjectCreated) GetPausedByUserId() string`

GetPausedByUserId returns the PausedByUserId field if non-nil, zero value otherwise.

### GetPausedByUserIdOk

`func (o *ProjectCreated) GetPausedByUserIdOk() (*string, bool)`

GetPausedByUserIdOk returns a tuple with the PausedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedByUserId

`func (o *ProjectCreated) SetPausedByUserId(v string)`

SetPausedByUserId sets PausedByUserId field to given value.


### SetPausedByUserIdNil

`func (o *ProjectCreated) SetPausedByUserIdNil(b bool)`

 SetPausedByUserIdNil sets the value for PausedByUserId to be an explicit nil

### UnsetPausedByUserId
`func (o *ProjectCreated) UnsetPausedByUserId()`

UnsetPausedByUserId ensures that no value is present for PausedByUserId, not even an explicit nil
### GetPrUrl

`func (o *ProjectCreated) GetPrUrl() string`

GetPrUrl returns the PrUrl field if non-nil, zero value otherwise.

### GetPrUrlOk

`func (o *ProjectCreated) GetPrUrlOk() (*string, bool)`

GetPrUrlOk returns a tuple with the PrUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrUrl

`func (o *ProjectCreated) SetPrUrl(v string)`

SetPrUrl sets PrUrl field to given value.


### SetPrUrlNil

`func (o *ProjectCreated) SetPrUrlNil(b bool)`

 SetPrUrlNil sets the value for PrUrl to be an explicit nil

### UnsetPrUrl
`func (o *ProjectCreated) UnsetPrUrl()`

UnsetPrUrl ensures that no value is present for PrUrl, not even an explicit nil
### GetPreviewCommand

`func (o *ProjectCreated) GetPreviewCommand() string`

GetPreviewCommand returns the PreviewCommand field if non-nil, zero value otherwise.

### GetPreviewCommandOk

`func (o *ProjectCreated) GetPreviewCommandOk() (*string, bool)`

GetPreviewCommandOk returns a tuple with the PreviewCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewCommand

`func (o *ProjectCreated) SetPreviewCommand(v string)`

SetPreviewCommand sets PreviewCommand field to given value.


### SetPreviewCommandNil

`func (o *ProjectCreated) SetPreviewCommandNil(b bool)`

 SetPreviewCommandNil sets the value for PreviewCommand to be an explicit nil

### UnsetPreviewCommand
`func (o *ProjectCreated) UnsetPreviewCommand()`

UnsetPreviewCommand ensures that no value is present for PreviewCommand, not even an explicit nil
### GetPreviewMergedAt

`func (o *ProjectCreated) GetPreviewMergedAt() string`

GetPreviewMergedAt returns the PreviewMergedAt field if non-nil, zero value otherwise.

### GetPreviewMergedAtOk

`func (o *ProjectCreated) GetPreviewMergedAtOk() (*string, bool)`

GetPreviewMergedAtOk returns a tuple with the PreviewMergedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewMergedAt

`func (o *ProjectCreated) SetPreviewMergedAt(v string)`

SetPreviewMergedAt sets PreviewMergedAt field to given value.


### SetPreviewMergedAtNil

`func (o *ProjectCreated) SetPreviewMergedAtNil(b bool)`

 SetPreviewMergedAtNil sets the value for PreviewMergedAt to be an explicit nil

### UnsetPreviewMergedAt
`func (o *ProjectCreated) UnsetPreviewMergedAt()`

UnsetPreviewMergedAt ensures that no value is present for PreviewMergedAt, not even an explicit nil
### GetPreviewPort

`func (o *ProjectCreated) GetPreviewPort() int32`

GetPreviewPort returns the PreviewPort field if non-nil, zero value otherwise.

### GetPreviewPortOk

`func (o *ProjectCreated) GetPreviewPortOk() (*int32, bool)`

GetPreviewPortOk returns a tuple with the PreviewPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewPort

`func (o *ProjectCreated) SetPreviewPort(v int32)`

SetPreviewPort sets PreviewPort field to given value.


### SetPreviewPortNil

`func (o *ProjectCreated) SetPreviewPortNil(b bool)`

 SetPreviewPortNil sets the value for PreviewPort to be an explicit nil

### UnsetPreviewPort
`func (o *ProjectCreated) UnsetPreviewPort()`

UnsetPreviewPort ensures that no value is present for PreviewPort, not even an explicit nil
### GetProjectMirrorPolicy

`func (o *ProjectCreated) GetProjectMirrorPolicy() ProjectProjectMirrorPolicy`

GetProjectMirrorPolicy returns the ProjectMirrorPolicy field if non-nil, zero value otherwise.

### GetProjectMirrorPolicyOk

`func (o *ProjectCreated) GetProjectMirrorPolicyOk() (*ProjectProjectMirrorPolicy, bool)`

GetProjectMirrorPolicyOk returns a tuple with the ProjectMirrorPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectMirrorPolicy

`func (o *ProjectCreated) SetProjectMirrorPolicy(v ProjectProjectMirrorPolicy)`

SetProjectMirrorPolicy sets ProjectMirrorPolicy field to given value.


### SetProjectMirrorPolicyNil

`func (o *ProjectCreated) SetProjectMirrorPolicyNil(b bool)`

 SetProjectMirrorPolicyNil sets the value for ProjectMirrorPolicy to be an explicit nil

### UnsetProjectMirrorPolicy
`func (o *ProjectCreated) UnsetProjectMirrorPolicy()`

UnsetProjectMirrorPolicy ensures that no value is present for ProjectMirrorPolicy, not even an explicit nil
### GetRepos

`func (o *ProjectCreated) GetRepos() []ProjectReposInner`

GetRepos returns the Repos field if non-nil, zero value otherwise.

### GetReposOk

`func (o *ProjectCreated) GetReposOk() (*[]ProjectReposInner, bool)`

GetReposOk returns a tuple with the Repos field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepos

`func (o *ProjectCreated) SetRepos(v []ProjectReposInner)`

SetRepos sets Repos field to given value.


### GetRound

`func (o *ProjectCreated) GetRound() int32`

GetRound returns the Round field if non-nil, zero value otherwise.

### GetRoundOk

`func (o *ProjectCreated) GetRoundOk() (*int32, bool)`

GetRoundOk returns a tuple with the Round field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRound

`func (o *ProjectCreated) SetRound(v int32)`

SetRound sets Round field to given value.


### GetRuntime

`func (o *ProjectCreated) GetRuntime() ProjectRuntime`

GetRuntime returns the Runtime field if non-nil, zero value otherwise.

### GetRuntimeOk

`func (o *ProjectCreated) GetRuntimeOk() (*ProjectRuntime, bool)`

GetRuntimeOk returns a tuple with the Runtime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuntime

`func (o *ProjectCreated) SetRuntime(v ProjectRuntime)`

SetRuntime sets Runtime field to given value.


### GetSetupReport

`func (o *ProjectCreated) GetSetupReport() ProjectSetupReport`

GetSetupReport returns the SetupReport field if non-nil, zero value otherwise.

### GetSetupReportOk

`func (o *ProjectCreated) GetSetupReportOk() (*ProjectSetupReport, bool)`

GetSetupReportOk returns a tuple with the SetupReport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetupReport

`func (o *ProjectCreated) SetSetupReport(v ProjectSetupReport)`

SetSetupReport sets SetupReport field to given value.


### SetSetupReportNil

`func (o *ProjectCreated) SetSetupReportNil(b bool)`

 SetSetupReportNil sets the value for SetupReport to be an explicit nil

### UnsetSetupReport
`func (o *ProjectCreated) UnsetSetupReport()`

UnsetSetupReport ensures that no value is present for SetupReport, not even an explicit nil
### GetSlug

`func (o *ProjectCreated) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *ProjectCreated) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *ProjectCreated) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetSources

`func (o *ProjectCreated) GetSources() ProjectSources`

GetSources returns the Sources field if non-nil, zero value otherwise.

### GetSourcesOk

`func (o *ProjectCreated) GetSourcesOk() (*ProjectSources, bool)`

GetSourcesOk returns a tuple with the Sources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSources

`func (o *ProjectCreated) SetSources(v ProjectSources)`

SetSources sets Sources field to given value.


### GetStack

`func (o *ProjectCreated) GetStack() string`

GetStack returns the Stack field if non-nil, zero value otherwise.

### GetStackOk

`func (o *ProjectCreated) GetStackOk() (*string, bool)`

GetStackOk returns a tuple with the Stack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStack

`func (o *ProjectCreated) SetStack(v string)`

SetStack sets Stack field to given value.


### GetStalledRevisions

`func (o *ProjectCreated) GetStalledRevisions() int32`

GetStalledRevisions returns the StalledRevisions field if non-nil, zero value otherwise.

### GetStalledRevisionsOk

`func (o *ProjectCreated) GetStalledRevisionsOk() (*int32, bool)`

GetStalledRevisionsOk returns a tuple with the StalledRevisions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStalledRevisions

`func (o *ProjectCreated) SetStalledRevisions(v int32)`

SetStalledRevisions sets StalledRevisions field to given value.


### GetTier

`func (o *ProjectCreated) GetTier() string`

GetTier returns the Tier field if non-nil, zero value otherwise.

### GetTierOk

`func (o *ProjectCreated) GetTierOk() (*string, bool)`

GetTierOk returns a tuple with the Tier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTier

`func (o *ProjectCreated) SetTier(v string)`

SetTier sets Tier field to given value.


### SetTierNil

`func (o *ProjectCreated) SetTierNil(b bool)`

 SetTierNil sets the value for Tier to be an explicit nil

### UnsetTier
`func (o *ProjectCreated) UnsetTier()`

UnsetTier ensures that no value is present for Tier, not even an explicit nil
### GetUseWorkspaceBrand

`func (o *ProjectCreated) GetUseWorkspaceBrand() bool`

GetUseWorkspaceBrand returns the UseWorkspaceBrand field if non-nil, zero value otherwise.

### GetUseWorkspaceBrandOk

`func (o *ProjectCreated) GetUseWorkspaceBrandOk() (*bool, bool)`

GetUseWorkspaceBrandOk returns a tuple with the UseWorkspaceBrand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseWorkspaceBrand

`func (o *ProjectCreated) SetUseWorkspaceBrand(v bool)`

SetUseWorkspaceBrand sets UseWorkspaceBrand field to given value.


### GetVerifyCommand

`func (o *ProjectCreated) GetVerifyCommand() string`

GetVerifyCommand returns the VerifyCommand field if non-nil, zero value otherwise.

### GetVerifyCommandOk

`func (o *ProjectCreated) GetVerifyCommandOk() (*string, bool)`

GetVerifyCommandOk returns a tuple with the VerifyCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerifyCommand

`func (o *ProjectCreated) SetVerifyCommand(v string)`

SetVerifyCommand sets VerifyCommand field to given value.


### SetVerifyCommandNil

`func (o *ProjectCreated) SetVerifyCommandNil(b bool)`

 SetVerifyCommandNil sets the value for VerifyCommand to be an explicit nil

### UnsetVerifyCommand
`func (o *ProjectCreated) UnsetVerifyCommand()`

UnsetVerifyCommand ensures that no value is present for VerifyCommand, not even an explicit nil
### GetVisibility

`func (o *ProjectCreated) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *ProjectCreated) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *ProjectCreated) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


