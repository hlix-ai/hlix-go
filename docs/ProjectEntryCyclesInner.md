# ProjectEntryCyclesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssignedUser** | [**NullableCycleSummaryAssignedUser**](CycleSummaryAssignedUser.md) |  |
**AssignedUserId** | **NullableString** |  |
**BaseRef** | **NullableString** |  |
**Branch** | **NullableString** |  |
**BranchSlug** | **NullableString** |  |
**Campaign** | Pointer to [**CycleSummaryCampaign**](CycleSummaryCampaign.md) |  | [optional]
**ClusterId** | **NullableString** |  |
**Cost** | Pointer to [**CycleDetailCost**](CycleDetailCost.md) |  | [optional]
**CreatedAt** | **string** |  |
**CreatedByRunId** | **NullableString** |  |
**DependsOn** | **[]string** |  |
**Description** | **string** |  |
**DeviceId** | **NullableString** |  |
**DeviceName** | **NullableString** |  |
**E2eVideoUrl** | **NullableString** |  |
**EndedWithoutMerge** | Pointer to **bool** |  | [optional]
**EstimateMicros** | Pointer to **int64** |  | [optional]
**EstimateSamples** | Pointer to **int32** |  | [optional]
**EstimateSource** | Pointer to **string** |  | [optional]
**Following** | **bool** |  |
**Handling** | **NullableString** |  |
**Harness** | **NullableString** |  |
**Id** | **string** |  |
**Kind** | **string** |  |
**LinearIssueIdentifier** | **NullableString** |  |
**LinearIssueUrl** | **NullableString** |  |
**LocalActivity** | **NullableString** |  |
**LocalActivityAt** | **NullableString** |  |
**OrganizationId** | **string** |  |
**OriginCycleId** | **NullableString** |  |
**OutcomeSummary** | **NullableString** |  |
**PrUrl** | **NullableString** |  |
**PreviewBranch** | **NullableString** |  |
**Priority** | **int32** |  |
**ProjectId** | **string** |  |
**ProjectName** | **string** |  |
**ProjectStatus** | **string** |  |
**RefinedReqs** | **NullableString** |  |
**ReplannedThroughRun** | **NullableInt32** |  |
**RepoId** | **NullableString** |  |
**RequestedByUserId** | **NullableString** |  |
**Revision** | **int32** |  |
**Role** | **NullableString** |  |
**RunPin** | [**NullableCycleRunPin**](CycleRunPin.md) |  |
**RunningMachines** | Pointer to [**[]CycleDetailRunningMachinesInner**](CycleDetailRunningMachinesInner.md) |  | [optional]
**Runs** | Pointer to [**[]CycleSummaryRunsInner**](CycleSummaryRunsInner.md) |  | [optional]
**Source** | **NullableString** |  |
**Stage** | **NullableString** |  |
**StageColumn** | **NullableString** |  |
**StageHistory** | [**[]CycleStageHistoryInner**](CycleStageHistoryInner.md) |  |
**Status** | **string** |  |
**Takeover** | [**NullableCycleTakeover**](CycleTakeover.md) |  |
**TargetBranch** | **NullableString** |  |
**TaskTimeoutMinutes** | **int32** |  |
**TasksDone** | **int32** |  |
**TasksTotal** | **int32** |  |
**Title** | **string** |  |
**TotalCostMicros** | **NullableInt64** |  |
**UpdatedAt** | **string** |  |
**UserDriven** | **NullableBool** |  |

## Methods

### NewProjectEntryCyclesInner

`func NewProjectEntryCyclesInner(assignedUser NullableCycleSummaryAssignedUser, assignedUserId NullableString, baseRef NullableString, branch NullableString, branchSlug NullableString, clusterId NullableString, createdAt string, createdByRunId NullableString, dependsOn []string, description string, deviceId NullableString, deviceName NullableString, e2eVideoUrl NullableString, following bool, handling NullableString, harness NullableString, id string, kind string, linearIssueIdentifier NullableString, linearIssueUrl NullableString, localActivity NullableString, localActivityAt NullableString, organizationId string, originCycleId NullableString, outcomeSummary NullableString, prUrl NullableString, previewBranch NullableString, priority int32, projectId string, projectName string, projectStatus string, refinedReqs NullableString, replannedThroughRun NullableInt32, repoId NullableString, requestedByUserId NullableString, revision int32, role NullableString, runPin NullableCycleRunPin, source NullableString, stage NullableString, stageColumn NullableString, stageHistory []CycleStageHistoryInner, status string, takeover NullableCycleTakeover, targetBranch NullableString, taskTimeoutMinutes int32, tasksDone int32, tasksTotal int32, title string, totalCostMicros NullableInt64, updatedAt string, userDriven NullableBool, ) *ProjectEntryCyclesInner`

NewProjectEntryCyclesInner instantiates a new ProjectEntryCyclesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectEntryCyclesInnerWithDefaults

`func NewProjectEntryCyclesInnerWithDefaults() *ProjectEntryCyclesInner`

NewProjectEntryCyclesInnerWithDefaults instantiates a new ProjectEntryCyclesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAssignedUser

`func (o *ProjectEntryCyclesInner) GetAssignedUser() CycleSummaryAssignedUser`

GetAssignedUser returns the AssignedUser field if non-nil, zero value otherwise.

### GetAssignedUserOk

`func (o *ProjectEntryCyclesInner) GetAssignedUserOk() (*CycleSummaryAssignedUser, bool)`

GetAssignedUserOk returns a tuple with the AssignedUser field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedUser

`func (o *ProjectEntryCyclesInner) SetAssignedUser(v CycleSummaryAssignedUser)`

SetAssignedUser sets AssignedUser field to given value.


### SetAssignedUserNil

`func (o *ProjectEntryCyclesInner) SetAssignedUserNil(b bool)`

 SetAssignedUserNil sets the value for AssignedUser to be an explicit nil

### UnsetAssignedUser
`func (o *ProjectEntryCyclesInner) UnsetAssignedUser()`

UnsetAssignedUser ensures that no value is present for AssignedUser, not even an explicit nil
### GetAssignedUserId

`func (o *ProjectEntryCyclesInner) GetAssignedUserId() string`

GetAssignedUserId returns the AssignedUserId field if non-nil, zero value otherwise.

### GetAssignedUserIdOk

`func (o *ProjectEntryCyclesInner) GetAssignedUserIdOk() (*string, bool)`

GetAssignedUserIdOk returns a tuple with the AssignedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedUserId

`func (o *ProjectEntryCyclesInner) SetAssignedUserId(v string)`

SetAssignedUserId sets AssignedUserId field to given value.


### SetAssignedUserIdNil

`func (o *ProjectEntryCyclesInner) SetAssignedUserIdNil(b bool)`

 SetAssignedUserIdNil sets the value for AssignedUserId to be an explicit nil

### UnsetAssignedUserId
`func (o *ProjectEntryCyclesInner) UnsetAssignedUserId()`

UnsetAssignedUserId ensures that no value is present for AssignedUserId, not even an explicit nil
### GetBaseRef

`func (o *ProjectEntryCyclesInner) GetBaseRef() string`

GetBaseRef returns the BaseRef field if non-nil, zero value otherwise.

### GetBaseRefOk

`func (o *ProjectEntryCyclesInner) GetBaseRefOk() (*string, bool)`

GetBaseRefOk returns a tuple with the BaseRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseRef

`func (o *ProjectEntryCyclesInner) SetBaseRef(v string)`

SetBaseRef sets BaseRef field to given value.


### SetBaseRefNil

`func (o *ProjectEntryCyclesInner) SetBaseRefNil(b bool)`

 SetBaseRefNil sets the value for BaseRef to be an explicit nil

### UnsetBaseRef
`func (o *ProjectEntryCyclesInner) UnsetBaseRef()`

UnsetBaseRef ensures that no value is present for BaseRef, not even an explicit nil
### GetBranch

`func (o *ProjectEntryCyclesInner) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *ProjectEntryCyclesInner) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *ProjectEntryCyclesInner) SetBranch(v string)`

SetBranch sets Branch field to given value.


### SetBranchNil

`func (o *ProjectEntryCyclesInner) SetBranchNil(b bool)`

 SetBranchNil sets the value for Branch to be an explicit nil

### UnsetBranch
`func (o *ProjectEntryCyclesInner) UnsetBranch()`

UnsetBranch ensures that no value is present for Branch, not even an explicit nil
### GetBranchSlug

`func (o *ProjectEntryCyclesInner) GetBranchSlug() string`

GetBranchSlug returns the BranchSlug field if non-nil, zero value otherwise.

### GetBranchSlugOk

`func (o *ProjectEntryCyclesInner) GetBranchSlugOk() (*string, bool)`

GetBranchSlugOk returns a tuple with the BranchSlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchSlug

`func (o *ProjectEntryCyclesInner) SetBranchSlug(v string)`

SetBranchSlug sets BranchSlug field to given value.


### SetBranchSlugNil

`func (o *ProjectEntryCyclesInner) SetBranchSlugNil(b bool)`

 SetBranchSlugNil sets the value for BranchSlug to be an explicit nil

### UnsetBranchSlug
`func (o *ProjectEntryCyclesInner) UnsetBranchSlug()`

UnsetBranchSlug ensures that no value is present for BranchSlug, not even an explicit nil
### GetCampaign

`func (o *ProjectEntryCyclesInner) GetCampaign() CycleSummaryCampaign`

GetCampaign returns the Campaign field if non-nil, zero value otherwise.

### GetCampaignOk

`func (o *ProjectEntryCyclesInner) GetCampaignOk() (*CycleSummaryCampaign, bool)`

GetCampaignOk returns a tuple with the Campaign field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaign

`func (o *ProjectEntryCyclesInner) SetCampaign(v CycleSummaryCampaign)`

SetCampaign sets Campaign field to given value.

### HasCampaign

`func (o *ProjectEntryCyclesInner) HasCampaign() bool`

HasCampaign returns a boolean if a field has been set.

### GetClusterId

`func (o *ProjectEntryCyclesInner) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *ProjectEntryCyclesInner) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *ProjectEntryCyclesInner) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### SetClusterIdNil

`func (o *ProjectEntryCyclesInner) SetClusterIdNil(b bool)`

 SetClusterIdNil sets the value for ClusterId to be an explicit nil

### UnsetClusterId
`func (o *ProjectEntryCyclesInner) UnsetClusterId()`

UnsetClusterId ensures that no value is present for ClusterId, not even an explicit nil
### GetCost

`func (o *ProjectEntryCyclesInner) GetCost() CycleDetailCost`

GetCost returns the Cost field if non-nil, zero value otherwise.

### GetCostOk

`func (o *ProjectEntryCyclesInner) GetCostOk() (*CycleDetailCost, bool)`

GetCostOk returns a tuple with the Cost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCost

`func (o *ProjectEntryCyclesInner) SetCost(v CycleDetailCost)`

SetCost sets Cost field to given value.

### HasCost

`func (o *ProjectEntryCyclesInner) HasCost() bool`

HasCost returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ProjectEntryCyclesInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ProjectEntryCyclesInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ProjectEntryCyclesInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCreatedByRunId

`func (o *ProjectEntryCyclesInner) GetCreatedByRunId() string`

GetCreatedByRunId returns the CreatedByRunId field if non-nil, zero value otherwise.

### GetCreatedByRunIdOk

`func (o *ProjectEntryCyclesInner) GetCreatedByRunIdOk() (*string, bool)`

GetCreatedByRunIdOk returns a tuple with the CreatedByRunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedByRunId

`func (o *ProjectEntryCyclesInner) SetCreatedByRunId(v string)`

SetCreatedByRunId sets CreatedByRunId field to given value.


### SetCreatedByRunIdNil

`func (o *ProjectEntryCyclesInner) SetCreatedByRunIdNil(b bool)`

 SetCreatedByRunIdNil sets the value for CreatedByRunId to be an explicit nil

### UnsetCreatedByRunId
`func (o *ProjectEntryCyclesInner) UnsetCreatedByRunId()`

UnsetCreatedByRunId ensures that no value is present for CreatedByRunId, not even an explicit nil
### GetDependsOn

`func (o *ProjectEntryCyclesInner) GetDependsOn() []string`

GetDependsOn returns the DependsOn field if non-nil, zero value otherwise.

### GetDependsOnOk

`func (o *ProjectEntryCyclesInner) GetDependsOnOk() (*[]string, bool)`

GetDependsOnOk returns a tuple with the DependsOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependsOn

`func (o *ProjectEntryCyclesInner) SetDependsOn(v []string)`

SetDependsOn sets DependsOn field to given value.


### GetDescription

`func (o *ProjectEntryCyclesInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ProjectEntryCyclesInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ProjectEntryCyclesInner) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDeviceId

`func (o *ProjectEntryCyclesInner) GetDeviceId() string`

GetDeviceId returns the DeviceId field if non-nil, zero value otherwise.

### GetDeviceIdOk

`func (o *ProjectEntryCyclesInner) GetDeviceIdOk() (*string, bool)`

GetDeviceIdOk returns a tuple with the DeviceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceId

`func (o *ProjectEntryCyclesInner) SetDeviceId(v string)`

SetDeviceId sets DeviceId field to given value.


### SetDeviceIdNil

`func (o *ProjectEntryCyclesInner) SetDeviceIdNil(b bool)`

 SetDeviceIdNil sets the value for DeviceId to be an explicit nil

### UnsetDeviceId
`func (o *ProjectEntryCyclesInner) UnsetDeviceId()`

UnsetDeviceId ensures that no value is present for DeviceId, not even an explicit nil
### GetDeviceName

`func (o *ProjectEntryCyclesInner) GetDeviceName() string`

GetDeviceName returns the DeviceName field if non-nil, zero value otherwise.

### GetDeviceNameOk

`func (o *ProjectEntryCyclesInner) GetDeviceNameOk() (*string, bool)`

GetDeviceNameOk returns a tuple with the DeviceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceName

`func (o *ProjectEntryCyclesInner) SetDeviceName(v string)`

SetDeviceName sets DeviceName field to given value.


### SetDeviceNameNil

`func (o *ProjectEntryCyclesInner) SetDeviceNameNil(b bool)`

 SetDeviceNameNil sets the value for DeviceName to be an explicit nil

### UnsetDeviceName
`func (o *ProjectEntryCyclesInner) UnsetDeviceName()`

UnsetDeviceName ensures that no value is present for DeviceName, not even an explicit nil
### GetE2eVideoUrl

`func (o *ProjectEntryCyclesInner) GetE2eVideoUrl() string`

GetE2eVideoUrl returns the E2eVideoUrl field if non-nil, zero value otherwise.

### GetE2eVideoUrlOk

`func (o *ProjectEntryCyclesInner) GetE2eVideoUrlOk() (*string, bool)`

GetE2eVideoUrlOk returns a tuple with the E2eVideoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetE2eVideoUrl

`func (o *ProjectEntryCyclesInner) SetE2eVideoUrl(v string)`

SetE2eVideoUrl sets E2eVideoUrl field to given value.


### SetE2eVideoUrlNil

`func (o *ProjectEntryCyclesInner) SetE2eVideoUrlNil(b bool)`

 SetE2eVideoUrlNil sets the value for E2eVideoUrl to be an explicit nil

### UnsetE2eVideoUrl
`func (o *ProjectEntryCyclesInner) UnsetE2eVideoUrl()`

UnsetE2eVideoUrl ensures that no value is present for E2eVideoUrl, not even an explicit nil
### GetEndedWithoutMerge

`func (o *ProjectEntryCyclesInner) GetEndedWithoutMerge() bool`

GetEndedWithoutMerge returns the EndedWithoutMerge field if non-nil, zero value otherwise.

### GetEndedWithoutMergeOk

`func (o *ProjectEntryCyclesInner) GetEndedWithoutMergeOk() (*bool, bool)`

GetEndedWithoutMergeOk returns a tuple with the EndedWithoutMerge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedWithoutMerge

`func (o *ProjectEntryCyclesInner) SetEndedWithoutMerge(v bool)`

SetEndedWithoutMerge sets EndedWithoutMerge field to given value.

### HasEndedWithoutMerge

`func (o *ProjectEntryCyclesInner) HasEndedWithoutMerge() bool`

HasEndedWithoutMerge returns a boolean if a field has been set.

### GetEstimateMicros

`func (o *ProjectEntryCyclesInner) GetEstimateMicros() int64`

GetEstimateMicros returns the EstimateMicros field if non-nil, zero value otherwise.

### GetEstimateMicrosOk

`func (o *ProjectEntryCyclesInner) GetEstimateMicrosOk() (*int64, bool)`

GetEstimateMicrosOk returns a tuple with the EstimateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateMicros

`func (o *ProjectEntryCyclesInner) SetEstimateMicros(v int64)`

SetEstimateMicros sets EstimateMicros field to given value.

### HasEstimateMicros

`func (o *ProjectEntryCyclesInner) HasEstimateMicros() bool`

HasEstimateMicros returns a boolean if a field has been set.

### GetEstimateSamples

`func (o *ProjectEntryCyclesInner) GetEstimateSamples() int32`

GetEstimateSamples returns the EstimateSamples field if non-nil, zero value otherwise.

### GetEstimateSamplesOk

`func (o *ProjectEntryCyclesInner) GetEstimateSamplesOk() (*int32, bool)`

GetEstimateSamplesOk returns a tuple with the EstimateSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSamples

`func (o *ProjectEntryCyclesInner) SetEstimateSamples(v int32)`

SetEstimateSamples sets EstimateSamples field to given value.

### HasEstimateSamples

`func (o *ProjectEntryCyclesInner) HasEstimateSamples() bool`

HasEstimateSamples returns a boolean if a field has been set.

### GetEstimateSource

`func (o *ProjectEntryCyclesInner) GetEstimateSource() string`

GetEstimateSource returns the EstimateSource field if non-nil, zero value otherwise.

### GetEstimateSourceOk

`func (o *ProjectEntryCyclesInner) GetEstimateSourceOk() (*string, bool)`

GetEstimateSourceOk returns a tuple with the EstimateSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSource

`func (o *ProjectEntryCyclesInner) SetEstimateSource(v string)`

SetEstimateSource sets EstimateSource field to given value.

### HasEstimateSource

`func (o *ProjectEntryCyclesInner) HasEstimateSource() bool`

HasEstimateSource returns a boolean if a field has been set.

### GetFollowing

`func (o *ProjectEntryCyclesInner) GetFollowing() bool`

GetFollowing returns the Following field if non-nil, zero value otherwise.

### GetFollowingOk

`func (o *ProjectEntryCyclesInner) GetFollowingOk() (*bool, bool)`

GetFollowingOk returns a tuple with the Following field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFollowing

`func (o *ProjectEntryCyclesInner) SetFollowing(v bool)`

SetFollowing sets Following field to given value.


### GetHandling

`func (o *ProjectEntryCyclesInner) GetHandling() string`

GetHandling returns the Handling field if non-nil, zero value otherwise.

### GetHandlingOk

`func (o *ProjectEntryCyclesInner) GetHandlingOk() (*string, bool)`

GetHandlingOk returns a tuple with the Handling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHandling

`func (o *ProjectEntryCyclesInner) SetHandling(v string)`

SetHandling sets Handling field to given value.


### SetHandlingNil

`func (o *ProjectEntryCyclesInner) SetHandlingNil(b bool)`

 SetHandlingNil sets the value for Handling to be an explicit nil

### UnsetHandling
`func (o *ProjectEntryCyclesInner) UnsetHandling()`

UnsetHandling ensures that no value is present for Handling, not even an explicit nil
### GetHarness

`func (o *ProjectEntryCyclesInner) GetHarness() string`

GetHarness returns the Harness field if non-nil, zero value otherwise.

### GetHarnessOk

`func (o *ProjectEntryCyclesInner) GetHarnessOk() (*string, bool)`

GetHarnessOk returns a tuple with the Harness field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHarness

`func (o *ProjectEntryCyclesInner) SetHarness(v string)`

SetHarness sets Harness field to given value.


### SetHarnessNil

`func (o *ProjectEntryCyclesInner) SetHarnessNil(b bool)`

 SetHarnessNil sets the value for Harness to be an explicit nil

### UnsetHarness
`func (o *ProjectEntryCyclesInner) UnsetHarness()`

UnsetHarness ensures that no value is present for Harness, not even an explicit nil
### GetId

`func (o *ProjectEntryCyclesInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectEntryCyclesInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectEntryCyclesInner) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *ProjectEntryCyclesInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ProjectEntryCyclesInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ProjectEntryCyclesInner) SetKind(v string)`

SetKind sets Kind field to given value.


### GetLinearIssueIdentifier

`func (o *ProjectEntryCyclesInner) GetLinearIssueIdentifier() string`

GetLinearIssueIdentifier returns the LinearIssueIdentifier field if non-nil, zero value otherwise.

### GetLinearIssueIdentifierOk

`func (o *ProjectEntryCyclesInner) GetLinearIssueIdentifierOk() (*string, bool)`

GetLinearIssueIdentifierOk returns a tuple with the LinearIssueIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinearIssueIdentifier

`func (o *ProjectEntryCyclesInner) SetLinearIssueIdentifier(v string)`

SetLinearIssueIdentifier sets LinearIssueIdentifier field to given value.


### SetLinearIssueIdentifierNil

`func (o *ProjectEntryCyclesInner) SetLinearIssueIdentifierNil(b bool)`

 SetLinearIssueIdentifierNil sets the value for LinearIssueIdentifier to be an explicit nil

### UnsetLinearIssueIdentifier
`func (o *ProjectEntryCyclesInner) UnsetLinearIssueIdentifier()`

UnsetLinearIssueIdentifier ensures that no value is present for LinearIssueIdentifier, not even an explicit nil
### GetLinearIssueUrl

`func (o *ProjectEntryCyclesInner) GetLinearIssueUrl() string`

GetLinearIssueUrl returns the LinearIssueUrl field if non-nil, zero value otherwise.

### GetLinearIssueUrlOk

`func (o *ProjectEntryCyclesInner) GetLinearIssueUrlOk() (*string, bool)`

GetLinearIssueUrlOk returns a tuple with the LinearIssueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinearIssueUrl

`func (o *ProjectEntryCyclesInner) SetLinearIssueUrl(v string)`

SetLinearIssueUrl sets LinearIssueUrl field to given value.


### SetLinearIssueUrlNil

`func (o *ProjectEntryCyclesInner) SetLinearIssueUrlNil(b bool)`

 SetLinearIssueUrlNil sets the value for LinearIssueUrl to be an explicit nil

### UnsetLinearIssueUrl
`func (o *ProjectEntryCyclesInner) UnsetLinearIssueUrl()`

UnsetLinearIssueUrl ensures that no value is present for LinearIssueUrl, not even an explicit nil
### GetLocalActivity

`func (o *ProjectEntryCyclesInner) GetLocalActivity() string`

GetLocalActivity returns the LocalActivity field if non-nil, zero value otherwise.

### GetLocalActivityOk

`func (o *ProjectEntryCyclesInner) GetLocalActivityOk() (*string, bool)`

GetLocalActivityOk returns a tuple with the LocalActivity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalActivity

`func (o *ProjectEntryCyclesInner) SetLocalActivity(v string)`

SetLocalActivity sets LocalActivity field to given value.


### SetLocalActivityNil

`func (o *ProjectEntryCyclesInner) SetLocalActivityNil(b bool)`

 SetLocalActivityNil sets the value for LocalActivity to be an explicit nil

### UnsetLocalActivity
`func (o *ProjectEntryCyclesInner) UnsetLocalActivity()`

UnsetLocalActivity ensures that no value is present for LocalActivity, not even an explicit nil
### GetLocalActivityAt

`func (o *ProjectEntryCyclesInner) GetLocalActivityAt() string`

GetLocalActivityAt returns the LocalActivityAt field if non-nil, zero value otherwise.

### GetLocalActivityAtOk

`func (o *ProjectEntryCyclesInner) GetLocalActivityAtOk() (*string, bool)`

GetLocalActivityAtOk returns a tuple with the LocalActivityAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalActivityAt

`func (o *ProjectEntryCyclesInner) SetLocalActivityAt(v string)`

SetLocalActivityAt sets LocalActivityAt field to given value.


### SetLocalActivityAtNil

`func (o *ProjectEntryCyclesInner) SetLocalActivityAtNil(b bool)`

 SetLocalActivityAtNil sets the value for LocalActivityAt to be an explicit nil

### UnsetLocalActivityAt
`func (o *ProjectEntryCyclesInner) UnsetLocalActivityAt()`

UnsetLocalActivityAt ensures that no value is present for LocalActivityAt, not even an explicit nil
### GetOrganizationId

`func (o *ProjectEntryCyclesInner) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ProjectEntryCyclesInner) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ProjectEntryCyclesInner) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetOriginCycleId

`func (o *ProjectEntryCyclesInner) GetOriginCycleId() string`

GetOriginCycleId returns the OriginCycleId field if non-nil, zero value otherwise.

### GetOriginCycleIdOk

`func (o *ProjectEntryCyclesInner) GetOriginCycleIdOk() (*string, bool)`

GetOriginCycleIdOk returns a tuple with the OriginCycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginCycleId

`func (o *ProjectEntryCyclesInner) SetOriginCycleId(v string)`

SetOriginCycleId sets OriginCycleId field to given value.


### SetOriginCycleIdNil

`func (o *ProjectEntryCyclesInner) SetOriginCycleIdNil(b bool)`

 SetOriginCycleIdNil sets the value for OriginCycleId to be an explicit nil

### UnsetOriginCycleId
`func (o *ProjectEntryCyclesInner) UnsetOriginCycleId()`

UnsetOriginCycleId ensures that no value is present for OriginCycleId, not even an explicit nil
### GetOutcomeSummary

`func (o *ProjectEntryCyclesInner) GetOutcomeSummary() string`

GetOutcomeSummary returns the OutcomeSummary field if non-nil, zero value otherwise.

### GetOutcomeSummaryOk

`func (o *ProjectEntryCyclesInner) GetOutcomeSummaryOk() (*string, bool)`

GetOutcomeSummaryOk returns a tuple with the OutcomeSummary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcomeSummary

`func (o *ProjectEntryCyclesInner) SetOutcomeSummary(v string)`

SetOutcomeSummary sets OutcomeSummary field to given value.


### SetOutcomeSummaryNil

`func (o *ProjectEntryCyclesInner) SetOutcomeSummaryNil(b bool)`

 SetOutcomeSummaryNil sets the value for OutcomeSummary to be an explicit nil

### UnsetOutcomeSummary
`func (o *ProjectEntryCyclesInner) UnsetOutcomeSummary()`

UnsetOutcomeSummary ensures that no value is present for OutcomeSummary, not even an explicit nil
### GetPrUrl

`func (o *ProjectEntryCyclesInner) GetPrUrl() string`

GetPrUrl returns the PrUrl field if non-nil, zero value otherwise.

### GetPrUrlOk

`func (o *ProjectEntryCyclesInner) GetPrUrlOk() (*string, bool)`

GetPrUrlOk returns a tuple with the PrUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrUrl

`func (o *ProjectEntryCyclesInner) SetPrUrl(v string)`

SetPrUrl sets PrUrl field to given value.


### SetPrUrlNil

`func (o *ProjectEntryCyclesInner) SetPrUrlNil(b bool)`

 SetPrUrlNil sets the value for PrUrl to be an explicit nil

### UnsetPrUrl
`func (o *ProjectEntryCyclesInner) UnsetPrUrl()`

UnsetPrUrl ensures that no value is present for PrUrl, not even an explicit nil
### GetPreviewBranch

`func (o *ProjectEntryCyclesInner) GetPreviewBranch() string`

GetPreviewBranch returns the PreviewBranch field if non-nil, zero value otherwise.

### GetPreviewBranchOk

`func (o *ProjectEntryCyclesInner) GetPreviewBranchOk() (*string, bool)`

GetPreviewBranchOk returns a tuple with the PreviewBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewBranch

`func (o *ProjectEntryCyclesInner) SetPreviewBranch(v string)`

SetPreviewBranch sets PreviewBranch field to given value.


### SetPreviewBranchNil

`func (o *ProjectEntryCyclesInner) SetPreviewBranchNil(b bool)`

 SetPreviewBranchNil sets the value for PreviewBranch to be an explicit nil

### UnsetPreviewBranch
`func (o *ProjectEntryCyclesInner) UnsetPreviewBranch()`

UnsetPreviewBranch ensures that no value is present for PreviewBranch, not even an explicit nil
### GetPriority

`func (o *ProjectEntryCyclesInner) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *ProjectEntryCyclesInner) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *ProjectEntryCyclesInner) SetPriority(v int32)`

SetPriority sets Priority field to given value.


### GetProjectId

`func (o *ProjectEntryCyclesInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ProjectEntryCyclesInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ProjectEntryCyclesInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *ProjectEntryCyclesInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *ProjectEntryCyclesInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *ProjectEntryCyclesInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetProjectStatus

`func (o *ProjectEntryCyclesInner) GetProjectStatus() string`

GetProjectStatus returns the ProjectStatus field if non-nil, zero value otherwise.

### GetProjectStatusOk

`func (o *ProjectEntryCyclesInner) GetProjectStatusOk() (*string, bool)`

GetProjectStatusOk returns a tuple with the ProjectStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectStatus

`func (o *ProjectEntryCyclesInner) SetProjectStatus(v string)`

SetProjectStatus sets ProjectStatus field to given value.


### GetRefinedReqs

`func (o *ProjectEntryCyclesInner) GetRefinedReqs() string`

GetRefinedReqs returns the RefinedReqs field if non-nil, zero value otherwise.

### GetRefinedReqsOk

`func (o *ProjectEntryCyclesInner) GetRefinedReqsOk() (*string, bool)`

GetRefinedReqsOk returns a tuple with the RefinedReqs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefinedReqs

`func (o *ProjectEntryCyclesInner) SetRefinedReqs(v string)`

SetRefinedReqs sets RefinedReqs field to given value.


### SetRefinedReqsNil

`func (o *ProjectEntryCyclesInner) SetRefinedReqsNil(b bool)`

 SetRefinedReqsNil sets the value for RefinedReqs to be an explicit nil

### UnsetRefinedReqs
`func (o *ProjectEntryCyclesInner) UnsetRefinedReqs()`

UnsetRefinedReqs ensures that no value is present for RefinedReqs, not even an explicit nil
### GetReplannedThroughRun

`func (o *ProjectEntryCyclesInner) GetReplannedThroughRun() int32`

GetReplannedThroughRun returns the ReplannedThroughRun field if non-nil, zero value otherwise.

### GetReplannedThroughRunOk

`func (o *ProjectEntryCyclesInner) GetReplannedThroughRunOk() (*int32, bool)`

GetReplannedThroughRunOk returns a tuple with the ReplannedThroughRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplannedThroughRun

`func (o *ProjectEntryCyclesInner) SetReplannedThroughRun(v int32)`

SetReplannedThroughRun sets ReplannedThroughRun field to given value.


### SetReplannedThroughRunNil

`func (o *ProjectEntryCyclesInner) SetReplannedThroughRunNil(b bool)`

 SetReplannedThroughRunNil sets the value for ReplannedThroughRun to be an explicit nil

### UnsetReplannedThroughRun
`func (o *ProjectEntryCyclesInner) UnsetReplannedThroughRun()`

UnsetReplannedThroughRun ensures that no value is present for ReplannedThroughRun, not even an explicit nil
### GetRepoId

`func (o *ProjectEntryCyclesInner) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *ProjectEntryCyclesInner) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *ProjectEntryCyclesInner) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.


### SetRepoIdNil

`func (o *ProjectEntryCyclesInner) SetRepoIdNil(b bool)`

 SetRepoIdNil sets the value for RepoId to be an explicit nil

### UnsetRepoId
`func (o *ProjectEntryCyclesInner) UnsetRepoId()`

UnsetRepoId ensures that no value is present for RepoId, not even an explicit nil
### GetRequestedByUserId

`func (o *ProjectEntryCyclesInner) GetRequestedByUserId() string`

GetRequestedByUserId returns the RequestedByUserId field if non-nil, zero value otherwise.

### GetRequestedByUserIdOk

`func (o *ProjectEntryCyclesInner) GetRequestedByUserIdOk() (*string, bool)`

GetRequestedByUserIdOk returns a tuple with the RequestedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedByUserId

`func (o *ProjectEntryCyclesInner) SetRequestedByUserId(v string)`

SetRequestedByUserId sets RequestedByUserId field to given value.


### SetRequestedByUserIdNil

`func (o *ProjectEntryCyclesInner) SetRequestedByUserIdNil(b bool)`

 SetRequestedByUserIdNil sets the value for RequestedByUserId to be an explicit nil

### UnsetRequestedByUserId
`func (o *ProjectEntryCyclesInner) UnsetRequestedByUserId()`

UnsetRequestedByUserId ensures that no value is present for RequestedByUserId, not even an explicit nil
### GetRevision

`func (o *ProjectEntryCyclesInner) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *ProjectEntryCyclesInner) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *ProjectEntryCyclesInner) SetRevision(v int32)`

SetRevision sets Revision field to given value.


### GetRole

`func (o *ProjectEntryCyclesInner) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *ProjectEntryCyclesInner) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *ProjectEntryCyclesInner) SetRole(v string)`

SetRole sets Role field to given value.


### SetRoleNil

`func (o *ProjectEntryCyclesInner) SetRoleNil(b bool)`

 SetRoleNil sets the value for Role to be an explicit nil

### UnsetRole
`func (o *ProjectEntryCyclesInner) UnsetRole()`

UnsetRole ensures that no value is present for Role, not even an explicit nil
### GetRunPin

`func (o *ProjectEntryCyclesInner) GetRunPin() CycleRunPin`

GetRunPin returns the RunPin field if non-nil, zero value otherwise.

### GetRunPinOk

`func (o *ProjectEntryCyclesInner) GetRunPinOk() (*CycleRunPin, bool)`

GetRunPinOk returns a tuple with the RunPin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunPin

`func (o *ProjectEntryCyclesInner) SetRunPin(v CycleRunPin)`

SetRunPin sets RunPin field to given value.


### SetRunPinNil

`func (o *ProjectEntryCyclesInner) SetRunPinNil(b bool)`

 SetRunPinNil sets the value for RunPin to be an explicit nil

### UnsetRunPin
`func (o *ProjectEntryCyclesInner) UnsetRunPin()`

UnsetRunPin ensures that no value is present for RunPin, not even an explicit nil
### GetRunningMachines

`func (o *ProjectEntryCyclesInner) GetRunningMachines() []CycleDetailRunningMachinesInner`

GetRunningMachines returns the RunningMachines field if non-nil, zero value otherwise.

### GetRunningMachinesOk

`func (o *ProjectEntryCyclesInner) GetRunningMachinesOk() (*[]CycleDetailRunningMachinesInner, bool)`

GetRunningMachinesOk returns a tuple with the RunningMachines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunningMachines

`func (o *ProjectEntryCyclesInner) SetRunningMachines(v []CycleDetailRunningMachinesInner)`

SetRunningMachines sets RunningMachines field to given value.

### HasRunningMachines

`func (o *ProjectEntryCyclesInner) HasRunningMachines() bool`

HasRunningMachines returns a boolean if a field has been set.

### GetRuns

`func (o *ProjectEntryCyclesInner) GetRuns() []CycleSummaryRunsInner`

GetRuns returns the Runs field if non-nil, zero value otherwise.

### GetRunsOk

`func (o *ProjectEntryCyclesInner) GetRunsOk() (*[]CycleSummaryRunsInner, bool)`

GetRunsOk returns a tuple with the Runs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuns

`func (o *ProjectEntryCyclesInner) SetRuns(v []CycleSummaryRunsInner)`

SetRuns sets Runs field to given value.

### HasRuns

`func (o *ProjectEntryCyclesInner) HasRuns() bool`

HasRuns returns a boolean if a field has been set.

### GetSource

`func (o *ProjectEntryCyclesInner) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ProjectEntryCyclesInner) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ProjectEntryCyclesInner) SetSource(v string)`

SetSource sets Source field to given value.


### SetSourceNil

`func (o *ProjectEntryCyclesInner) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *ProjectEntryCyclesInner) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil
### GetStage

`func (o *ProjectEntryCyclesInner) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *ProjectEntryCyclesInner) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *ProjectEntryCyclesInner) SetStage(v string)`

SetStage sets Stage field to given value.


### SetStageNil

`func (o *ProjectEntryCyclesInner) SetStageNil(b bool)`

 SetStageNil sets the value for Stage to be an explicit nil

### UnsetStage
`func (o *ProjectEntryCyclesInner) UnsetStage()`

UnsetStage ensures that no value is present for Stage, not even an explicit nil
### GetStageColumn

`func (o *ProjectEntryCyclesInner) GetStageColumn() string`

GetStageColumn returns the StageColumn field if non-nil, zero value otherwise.

### GetStageColumnOk

`func (o *ProjectEntryCyclesInner) GetStageColumnOk() (*string, bool)`

GetStageColumnOk returns a tuple with the StageColumn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStageColumn

`func (o *ProjectEntryCyclesInner) SetStageColumn(v string)`

SetStageColumn sets StageColumn field to given value.


### SetStageColumnNil

`func (o *ProjectEntryCyclesInner) SetStageColumnNil(b bool)`

 SetStageColumnNil sets the value for StageColumn to be an explicit nil

### UnsetStageColumn
`func (o *ProjectEntryCyclesInner) UnsetStageColumn()`

UnsetStageColumn ensures that no value is present for StageColumn, not even an explicit nil
### GetStageHistory

`func (o *ProjectEntryCyclesInner) GetStageHistory() []CycleStageHistoryInner`

GetStageHistory returns the StageHistory field if non-nil, zero value otherwise.

### GetStageHistoryOk

`func (o *ProjectEntryCyclesInner) GetStageHistoryOk() (*[]CycleStageHistoryInner, bool)`

GetStageHistoryOk returns a tuple with the StageHistory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStageHistory

`func (o *ProjectEntryCyclesInner) SetStageHistory(v []CycleStageHistoryInner)`

SetStageHistory sets StageHistory field to given value.


### GetStatus

`func (o *ProjectEntryCyclesInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProjectEntryCyclesInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProjectEntryCyclesInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTakeover

`func (o *ProjectEntryCyclesInner) GetTakeover() CycleTakeover`

GetTakeover returns the Takeover field if non-nil, zero value otherwise.

### GetTakeoverOk

`func (o *ProjectEntryCyclesInner) GetTakeoverOk() (*CycleTakeover, bool)`

GetTakeoverOk returns a tuple with the Takeover field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTakeover

`func (o *ProjectEntryCyclesInner) SetTakeover(v CycleTakeover)`

SetTakeover sets Takeover field to given value.


### SetTakeoverNil

`func (o *ProjectEntryCyclesInner) SetTakeoverNil(b bool)`

 SetTakeoverNil sets the value for Takeover to be an explicit nil

### UnsetTakeover
`func (o *ProjectEntryCyclesInner) UnsetTakeover()`

UnsetTakeover ensures that no value is present for Takeover, not even an explicit nil
### GetTargetBranch

`func (o *ProjectEntryCyclesInner) GetTargetBranch() string`

GetTargetBranch returns the TargetBranch field if non-nil, zero value otherwise.

### GetTargetBranchOk

`func (o *ProjectEntryCyclesInner) GetTargetBranchOk() (*string, bool)`

GetTargetBranchOk returns a tuple with the TargetBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetBranch

`func (o *ProjectEntryCyclesInner) SetTargetBranch(v string)`

SetTargetBranch sets TargetBranch field to given value.


### SetTargetBranchNil

`func (o *ProjectEntryCyclesInner) SetTargetBranchNil(b bool)`

 SetTargetBranchNil sets the value for TargetBranch to be an explicit nil

### UnsetTargetBranch
`func (o *ProjectEntryCyclesInner) UnsetTargetBranch()`

UnsetTargetBranch ensures that no value is present for TargetBranch, not even an explicit nil
### GetTaskTimeoutMinutes

`func (o *ProjectEntryCyclesInner) GetTaskTimeoutMinutes() int32`

GetTaskTimeoutMinutes returns the TaskTimeoutMinutes field if non-nil, zero value otherwise.

### GetTaskTimeoutMinutesOk

`func (o *ProjectEntryCyclesInner) GetTaskTimeoutMinutesOk() (*int32, bool)`

GetTaskTimeoutMinutesOk returns a tuple with the TaskTimeoutMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskTimeoutMinutes

`func (o *ProjectEntryCyclesInner) SetTaskTimeoutMinutes(v int32)`

SetTaskTimeoutMinutes sets TaskTimeoutMinutes field to given value.


### GetTasksDone

`func (o *ProjectEntryCyclesInner) GetTasksDone() int32`

GetTasksDone returns the TasksDone field if non-nil, zero value otherwise.

### GetTasksDoneOk

`func (o *ProjectEntryCyclesInner) GetTasksDoneOk() (*int32, bool)`

GetTasksDoneOk returns a tuple with the TasksDone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasksDone

`func (o *ProjectEntryCyclesInner) SetTasksDone(v int32)`

SetTasksDone sets TasksDone field to given value.


### GetTasksTotal

`func (o *ProjectEntryCyclesInner) GetTasksTotal() int32`

GetTasksTotal returns the TasksTotal field if non-nil, zero value otherwise.

### GetTasksTotalOk

`func (o *ProjectEntryCyclesInner) GetTasksTotalOk() (*int32, bool)`

GetTasksTotalOk returns a tuple with the TasksTotal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasksTotal

`func (o *ProjectEntryCyclesInner) SetTasksTotal(v int32)`

SetTasksTotal sets TasksTotal field to given value.


### GetTitle

`func (o *ProjectEntryCyclesInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ProjectEntryCyclesInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ProjectEntryCyclesInner) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetTotalCostMicros

`func (o *ProjectEntryCyclesInner) GetTotalCostMicros() int64`

GetTotalCostMicros returns the TotalCostMicros field if non-nil, zero value otherwise.

### GetTotalCostMicrosOk

`func (o *ProjectEntryCyclesInner) GetTotalCostMicrosOk() (*int64, bool)`

GetTotalCostMicrosOk returns a tuple with the TotalCostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCostMicros

`func (o *ProjectEntryCyclesInner) SetTotalCostMicros(v int64)`

SetTotalCostMicros sets TotalCostMicros field to given value.


### SetTotalCostMicrosNil

`func (o *ProjectEntryCyclesInner) SetTotalCostMicrosNil(b bool)`

 SetTotalCostMicrosNil sets the value for TotalCostMicros to be an explicit nil

### UnsetTotalCostMicros
`func (o *ProjectEntryCyclesInner) UnsetTotalCostMicros()`

UnsetTotalCostMicros ensures that no value is present for TotalCostMicros, not even an explicit nil
### GetUpdatedAt

`func (o *ProjectEntryCyclesInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ProjectEntryCyclesInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ProjectEntryCyclesInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetUserDriven

`func (o *ProjectEntryCyclesInner) GetUserDriven() bool`

GetUserDriven returns the UserDriven field if non-nil, zero value otherwise.

### GetUserDrivenOk

`func (o *ProjectEntryCyclesInner) GetUserDrivenOk() (*bool, bool)`

GetUserDrivenOk returns a tuple with the UserDriven field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserDriven

`func (o *ProjectEntryCyclesInner) SetUserDriven(v bool)`

SetUserDriven sets UserDriven field to given value.


### SetUserDrivenNil

`func (o *ProjectEntryCyclesInner) SetUserDrivenNil(b bool)`

 SetUserDrivenNil sets the value for UserDriven to be an explicit nil

### UnsetUserDriven
`func (o *ProjectEntryCyclesInner) UnsetUserDriven()`

UnsetUserDriven ensures that no value is present for UserDriven, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


