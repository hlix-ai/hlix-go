# LocalCycleCreated

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssignedUserId** | **NullableString** |  |
**BaseRef** | **NullableString** |  |
**Branch** | **string** |  |
**BranchSlug** | **NullableString** |  |
**ClusterId** | **NullableString** |  |
**CreatedAt** | **string** |  |
**CreatedByRunId** | **NullableString** |  |
**DependsOn** | **[]string** |  |
**Description** | **string** |  |
**DeviceId** | **NullableString** |  |
**DeviceName** | **NullableString** |  |
**E2eVideoUrl** | **NullableString** |  |
**Handling** | **NullableString** |  |
**Id** | **string** |  |
**Kind** | **string** |  |
**LinearIssueIdentifier** | **NullableString** |  |
**LocalActivity** | **NullableString** |  |
**LocalActivityAt** | **NullableString** |  |
**OrganizationId** | **string** |  |
**OriginCycleId** | **NullableString** |  |
**OutcomeSummary** | **NullableString** |  |
**PrUrl** | **NullableString** |  |
**PreviewBranch** | **NullableString** |  |
**Priority** | **int32** |  |
**ProjectId** | **string** |  |
**RefinedReqs** | **NullableString** |  |
**ReplannedThroughRun** | **NullableInt32** |  |
**RepoId** | **NullableString** |  |
**RequestedByUserId** | **NullableString** |  |
**Revision** | **int32** |  |
**Role** | **NullableString** |  |
**RunPin** | [**NullableCycleRunPin**](CycleRunPin.md) |  |
**Source** | **NullableString** |  |
**Stage** | **NullableString** |  |
**StageColumn** | **NullableString** |  |
**StageHistory** | [**[]CycleStageHistoryInner**](CycleStageHistoryInner.md) |  |
**Status** | **string** |  |
**Takeover** | [**NullableCycleTakeover**](CycleTakeover.md) |  |
**TargetBranch** | **NullableString** |  |
**TaskTimeoutMinutes** | **int32** |  |
**Title** | **string** |  |
**TotalCostMicros** | **NullableInt64** |  |
**UpdatedAt** | **string** |  |
**UserDriven** | **bool** |  |

## Methods

### NewLocalCycleCreated

`func NewLocalCycleCreated(assignedUserId NullableString, baseRef NullableString, branch string, branchSlug NullableString, clusterId NullableString, createdAt string, createdByRunId NullableString, dependsOn []string, description string, deviceId NullableString, deviceName NullableString, e2eVideoUrl NullableString, handling NullableString, id string, kind string, linearIssueIdentifier NullableString, localActivity NullableString, localActivityAt NullableString, organizationId string, originCycleId NullableString, outcomeSummary NullableString, prUrl NullableString, previewBranch NullableString, priority int32, projectId string, refinedReqs NullableString, replannedThroughRun NullableInt32, repoId NullableString, requestedByUserId NullableString, revision int32, role NullableString, runPin NullableCycleRunPin, source NullableString, stage NullableString, stageColumn NullableString, stageHistory []CycleStageHistoryInner, status string, takeover NullableCycleTakeover, targetBranch NullableString, taskTimeoutMinutes int32, title string, totalCostMicros NullableInt64, updatedAt string, userDriven bool, ) *LocalCycleCreated`

NewLocalCycleCreated instantiates a new LocalCycleCreated object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewLocalCycleCreatedWithDefaults

`func NewLocalCycleCreatedWithDefaults() *LocalCycleCreated`

NewLocalCycleCreatedWithDefaults instantiates a new LocalCycleCreated object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAssignedUserId

`func (o *LocalCycleCreated) GetAssignedUserId() string`

GetAssignedUserId returns the AssignedUserId field if non-nil, zero value otherwise.

### GetAssignedUserIdOk

`func (o *LocalCycleCreated) GetAssignedUserIdOk() (*string, bool)`

GetAssignedUserIdOk returns a tuple with the AssignedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedUserId

`func (o *LocalCycleCreated) SetAssignedUserId(v string)`

SetAssignedUserId sets AssignedUserId field to given value.


### SetAssignedUserIdNil

`func (o *LocalCycleCreated) SetAssignedUserIdNil(b bool)`

 SetAssignedUserIdNil sets the value for AssignedUserId to be an explicit nil

### UnsetAssignedUserId
`func (o *LocalCycleCreated) UnsetAssignedUserId()`

UnsetAssignedUserId ensures that no value is present for AssignedUserId, not even an explicit nil
### GetBaseRef

`func (o *LocalCycleCreated) GetBaseRef() string`

GetBaseRef returns the BaseRef field if non-nil, zero value otherwise.

### GetBaseRefOk

`func (o *LocalCycleCreated) GetBaseRefOk() (*string, bool)`

GetBaseRefOk returns a tuple with the BaseRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseRef

`func (o *LocalCycleCreated) SetBaseRef(v string)`

SetBaseRef sets BaseRef field to given value.


### SetBaseRefNil

`func (o *LocalCycleCreated) SetBaseRefNil(b bool)`

 SetBaseRefNil sets the value for BaseRef to be an explicit nil

### UnsetBaseRef
`func (o *LocalCycleCreated) UnsetBaseRef()`

UnsetBaseRef ensures that no value is present for BaseRef, not even an explicit nil
### GetBranch

`func (o *LocalCycleCreated) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *LocalCycleCreated) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *LocalCycleCreated) SetBranch(v string)`

SetBranch sets Branch field to given value.


### GetBranchSlug

`func (o *LocalCycleCreated) GetBranchSlug() string`

GetBranchSlug returns the BranchSlug field if non-nil, zero value otherwise.

### GetBranchSlugOk

`func (o *LocalCycleCreated) GetBranchSlugOk() (*string, bool)`

GetBranchSlugOk returns a tuple with the BranchSlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchSlug

`func (o *LocalCycleCreated) SetBranchSlug(v string)`

SetBranchSlug sets BranchSlug field to given value.


### SetBranchSlugNil

`func (o *LocalCycleCreated) SetBranchSlugNil(b bool)`

 SetBranchSlugNil sets the value for BranchSlug to be an explicit nil

### UnsetBranchSlug
`func (o *LocalCycleCreated) UnsetBranchSlug()`

UnsetBranchSlug ensures that no value is present for BranchSlug, not even an explicit nil
### GetClusterId

`func (o *LocalCycleCreated) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *LocalCycleCreated) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *LocalCycleCreated) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### SetClusterIdNil

`func (o *LocalCycleCreated) SetClusterIdNil(b bool)`

 SetClusterIdNil sets the value for ClusterId to be an explicit nil

### UnsetClusterId
`func (o *LocalCycleCreated) UnsetClusterId()`

UnsetClusterId ensures that no value is present for ClusterId, not even an explicit nil
### GetCreatedAt

`func (o *LocalCycleCreated) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *LocalCycleCreated) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *LocalCycleCreated) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCreatedByRunId

`func (o *LocalCycleCreated) GetCreatedByRunId() string`

GetCreatedByRunId returns the CreatedByRunId field if non-nil, zero value otherwise.

### GetCreatedByRunIdOk

`func (o *LocalCycleCreated) GetCreatedByRunIdOk() (*string, bool)`

GetCreatedByRunIdOk returns a tuple with the CreatedByRunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedByRunId

`func (o *LocalCycleCreated) SetCreatedByRunId(v string)`

SetCreatedByRunId sets CreatedByRunId field to given value.


### SetCreatedByRunIdNil

`func (o *LocalCycleCreated) SetCreatedByRunIdNil(b bool)`

 SetCreatedByRunIdNil sets the value for CreatedByRunId to be an explicit nil

### UnsetCreatedByRunId
`func (o *LocalCycleCreated) UnsetCreatedByRunId()`

UnsetCreatedByRunId ensures that no value is present for CreatedByRunId, not even an explicit nil
### GetDependsOn

`func (o *LocalCycleCreated) GetDependsOn() []string`

GetDependsOn returns the DependsOn field if non-nil, zero value otherwise.

### GetDependsOnOk

`func (o *LocalCycleCreated) GetDependsOnOk() (*[]string, bool)`

GetDependsOnOk returns a tuple with the DependsOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependsOn

`func (o *LocalCycleCreated) SetDependsOn(v []string)`

SetDependsOn sets DependsOn field to given value.


### GetDescription

`func (o *LocalCycleCreated) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LocalCycleCreated) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LocalCycleCreated) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDeviceId

`func (o *LocalCycleCreated) GetDeviceId() string`

GetDeviceId returns the DeviceId field if non-nil, zero value otherwise.

### GetDeviceIdOk

`func (o *LocalCycleCreated) GetDeviceIdOk() (*string, bool)`

GetDeviceIdOk returns a tuple with the DeviceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceId

`func (o *LocalCycleCreated) SetDeviceId(v string)`

SetDeviceId sets DeviceId field to given value.


### SetDeviceIdNil

`func (o *LocalCycleCreated) SetDeviceIdNil(b bool)`

 SetDeviceIdNil sets the value for DeviceId to be an explicit nil

### UnsetDeviceId
`func (o *LocalCycleCreated) UnsetDeviceId()`

UnsetDeviceId ensures that no value is present for DeviceId, not even an explicit nil
### GetDeviceName

`func (o *LocalCycleCreated) GetDeviceName() string`

GetDeviceName returns the DeviceName field if non-nil, zero value otherwise.

### GetDeviceNameOk

`func (o *LocalCycleCreated) GetDeviceNameOk() (*string, bool)`

GetDeviceNameOk returns a tuple with the DeviceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceName

`func (o *LocalCycleCreated) SetDeviceName(v string)`

SetDeviceName sets DeviceName field to given value.


### SetDeviceNameNil

`func (o *LocalCycleCreated) SetDeviceNameNil(b bool)`

 SetDeviceNameNil sets the value for DeviceName to be an explicit nil

### UnsetDeviceName
`func (o *LocalCycleCreated) UnsetDeviceName()`

UnsetDeviceName ensures that no value is present for DeviceName, not even an explicit nil
### GetE2eVideoUrl

`func (o *LocalCycleCreated) GetE2eVideoUrl() string`

GetE2eVideoUrl returns the E2eVideoUrl field if non-nil, zero value otherwise.

### GetE2eVideoUrlOk

`func (o *LocalCycleCreated) GetE2eVideoUrlOk() (*string, bool)`

GetE2eVideoUrlOk returns a tuple with the E2eVideoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetE2eVideoUrl

`func (o *LocalCycleCreated) SetE2eVideoUrl(v string)`

SetE2eVideoUrl sets E2eVideoUrl field to given value.


### SetE2eVideoUrlNil

`func (o *LocalCycleCreated) SetE2eVideoUrlNil(b bool)`

 SetE2eVideoUrlNil sets the value for E2eVideoUrl to be an explicit nil

### UnsetE2eVideoUrl
`func (o *LocalCycleCreated) UnsetE2eVideoUrl()`

UnsetE2eVideoUrl ensures that no value is present for E2eVideoUrl, not even an explicit nil
### GetHandling

`func (o *LocalCycleCreated) GetHandling() string`

GetHandling returns the Handling field if non-nil, zero value otherwise.

### GetHandlingOk

`func (o *LocalCycleCreated) GetHandlingOk() (*string, bool)`

GetHandlingOk returns a tuple with the Handling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHandling

`func (o *LocalCycleCreated) SetHandling(v string)`

SetHandling sets Handling field to given value.


### SetHandlingNil

`func (o *LocalCycleCreated) SetHandlingNil(b bool)`

 SetHandlingNil sets the value for Handling to be an explicit nil

### UnsetHandling
`func (o *LocalCycleCreated) UnsetHandling()`

UnsetHandling ensures that no value is present for Handling, not even an explicit nil
### GetId

`func (o *LocalCycleCreated) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *LocalCycleCreated) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *LocalCycleCreated) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *LocalCycleCreated) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *LocalCycleCreated) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *LocalCycleCreated) SetKind(v string)`

SetKind sets Kind field to given value.


### GetLinearIssueIdentifier

`func (o *LocalCycleCreated) GetLinearIssueIdentifier() string`

GetLinearIssueIdentifier returns the LinearIssueIdentifier field if non-nil, zero value otherwise.

### GetLinearIssueIdentifierOk

`func (o *LocalCycleCreated) GetLinearIssueIdentifierOk() (*string, bool)`

GetLinearIssueIdentifierOk returns a tuple with the LinearIssueIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinearIssueIdentifier

`func (o *LocalCycleCreated) SetLinearIssueIdentifier(v string)`

SetLinearIssueIdentifier sets LinearIssueIdentifier field to given value.


### SetLinearIssueIdentifierNil

`func (o *LocalCycleCreated) SetLinearIssueIdentifierNil(b bool)`

 SetLinearIssueIdentifierNil sets the value for LinearIssueIdentifier to be an explicit nil

### UnsetLinearIssueIdentifier
`func (o *LocalCycleCreated) UnsetLinearIssueIdentifier()`

UnsetLinearIssueIdentifier ensures that no value is present for LinearIssueIdentifier, not even an explicit nil
### GetLocalActivity

`func (o *LocalCycleCreated) GetLocalActivity() string`

GetLocalActivity returns the LocalActivity field if non-nil, zero value otherwise.

### GetLocalActivityOk

`func (o *LocalCycleCreated) GetLocalActivityOk() (*string, bool)`

GetLocalActivityOk returns a tuple with the LocalActivity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalActivity

`func (o *LocalCycleCreated) SetLocalActivity(v string)`

SetLocalActivity sets LocalActivity field to given value.


### SetLocalActivityNil

`func (o *LocalCycleCreated) SetLocalActivityNil(b bool)`

 SetLocalActivityNil sets the value for LocalActivity to be an explicit nil

### UnsetLocalActivity
`func (o *LocalCycleCreated) UnsetLocalActivity()`

UnsetLocalActivity ensures that no value is present for LocalActivity, not even an explicit nil
### GetLocalActivityAt

`func (o *LocalCycleCreated) GetLocalActivityAt() string`

GetLocalActivityAt returns the LocalActivityAt field if non-nil, zero value otherwise.

### GetLocalActivityAtOk

`func (o *LocalCycleCreated) GetLocalActivityAtOk() (*string, bool)`

GetLocalActivityAtOk returns a tuple with the LocalActivityAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalActivityAt

`func (o *LocalCycleCreated) SetLocalActivityAt(v string)`

SetLocalActivityAt sets LocalActivityAt field to given value.


### SetLocalActivityAtNil

`func (o *LocalCycleCreated) SetLocalActivityAtNil(b bool)`

 SetLocalActivityAtNil sets the value for LocalActivityAt to be an explicit nil

### UnsetLocalActivityAt
`func (o *LocalCycleCreated) UnsetLocalActivityAt()`

UnsetLocalActivityAt ensures that no value is present for LocalActivityAt, not even an explicit nil
### GetOrganizationId

`func (o *LocalCycleCreated) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *LocalCycleCreated) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *LocalCycleCreated) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetOriginCycleId

`func (o *LocalCycleCreated) GetOriginCycleId() string`

GetOriginCycleId returns the OriginCycleId field if non-nil, zero value otherwise.

### GetOriginCycleIdOk

`func (o *LocalCycleCreated) GetOriginCycleIdOk() (*string, bool)`

GetOriginCycleIdOk returns a tuple with the OriginCycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginCycleId

`func (o *LocalCycleCreated) SetOriginCycleId(v string)`

SetOriginCycleId sets OriginCycleId field to given value.


### SetOriginCycleIdNil

`func (o *LocalCycleCreated) SetOriginCycleIdNil(b bool)`

 SetOriginCycleIdNil sets the value for OriginCycleId to be an explicit nil

### UnsetOriginCycleId
`func (o *LocalCycleCreated) UnsetOriginCycleId()`

UnsetOriginCycleId ensures that no value is present for OriginCycleId, not even an explicit nil
### GetOutcomeSummary

`func (o *LocalCycleCreated) GetOutcomeSummary() string`

GetOutcomeSummary returns the OutcomeSummary field if non-nil, zero value otherwise.

### GetOutcomeSummaryOk

`func (o *LocalCycleCreated) GetOutcomeSummaryOk() (*string, bool)`

GetOutcomeSummaryOk returns a tuple with the OutcomeSummary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcomeSummary

`func (o *LocalCycleCreated) SetOutcomeSummary(v string)`

SetOutcomeSummary sets OutcomeSummary field to given value.


### SetOutcomeSummaryNil

`func (o *LocalCycleCreated) SetOutcomeSummaryNil(b bool)`

 SetOutcomeSummaryNil sets the value for OutcomeSummary to be an explicit nil

### UnsetOutcomeSummary
`func (o *LocalCycleCreated) UnsetOutcomeSummary()`

UnsetOutcomeSummary ensures that no value is present for OutcomeSummary, not even an explicit nil
### GetPrUrl

`func (o *LocalCycleCreated) GetPrUrl() string`

GetPrUrl returns the PrUrl field if non-nil, zero value otherwise.

### GetPrUrlOk

`func (o *LocalCycleCreated) GetPrUrlOk() (*string, bool)`

GetPrUrlOk returns a tuple with the PrUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrUrl

`func (o *LocalCycleCreated) SetPrUrl(v string)`

SetPrUrl sets PrUrl field to given value.


### SetPrUrlNil

`func (o *LocalCycleCreated) SetPrUrlNil(b bool)`

 SetPrUrlNil sets the value for PrUrl to be an explicit nil

### UnsetPrUrl
`func (o *LocalCycleCreated) UnsetPrUrl()`

UnsetPrUrl ensures that no value is present for PrUrl, not even an explicit nil
### GetPreviewBranch

`func (o *LocalCycleCreated) GetPreviewBranch() string`

GetPreviewBranch returns the PreviewBranch field if non-nil, zero value otherwise.

### GetPreviewBranchOk

`func (o *LocalCycleCreated) GetPreviewBranchOk() (*string, bool)`

GetPreviewBranchOk returns a tuple with the PreviewBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewBranch

`func (o *LocalCycleCreated) SetPreviewBranch(v string)`

SetPreviewBranch sets PreviewBranch field to given value.


### SetPreviewBranchNil

`func (o *LocalCycleCreated) SetPreviewBranchNil(b bool)`

 SetPreviewBranchNil sets the value for PreviewBranch to be an explicit nil

### UnsetPreviewBranch
`func (o *LocalCycleCreated) UnsetPreviewBranch()`

UnsetPreviewBranch ensures that no value is present for PreviewBranch, not even an explicit nil
### GetPriority

`func (o *LocalCycleCreated) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *LocalCycleCreated) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *LocalCycleCreated) SetPriority(v int32)`

SetPriority sets Priority field to given value.


### GetProjectId

`func (o *LocalCycleCreated) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *LocalCycleCreated) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *LocalCycleCreated) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRefinedReqs

`func (o *LocalCycleCreated) GetRefinedReqs() string`

GetRefinedReqs returns the RefinedReqs field if non-nil, zero value otherwise.

### GetRefinedReqsOk

`func (o *LocalCycleCreated) GetRefinedReqsOk() (*string, bool)`

GetRefinedReqsOk returns a tuple with the RefinedReqs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefinedReqs

`func (o *LocalCycleCreated) SetRefinedReqs(v string)`

SetRefinedReqs sets RefinedReqs field to given value.


### SetRefinedReqsNil

`func (o *LocalCycleCreated) SetRefinedReqsNil(b bool)`

 SetRefinedReqsNil sets the value for RefinedReqs to be an explicit nil

### UnsetRefinedReqs
`func (o *LocalCycleCreated) UnsetRefinedReqs()`

UnsetRefinedReqs ensures that no value is present for RefinedReqs, not even an explicit nil
### GetReplannedThroughRun

`func (o *LocalCycleCreated) GetReplannedThroughRun() int32`

GetReplannedThroughRun returns the ReplannedThroughRun field if non-nil, zero value otherwise.

### GetReplannedThroughRunOk

`func (o *LocalCycleCreated) GetReplannedThroughRunOk() (*int32, bool)`

GetReplannedThroughRunOk returns a tuple with the ReplannedThroughRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplannedThroughRun

`func (o *LocalCycleCreated) SetReplannedThroughRun(v int32)`

SetReplannedThroughRun sets ReplannedThroughRun field to given value.


### SetReplannedThroughRunNil

`func (o *LocalCycleCreated) SetReplannedThroughRunNil(b bool)`

 SetReplannedThroughRunNil sets the value for ReplannedThroughRun to be an explicit nil

### UnsetReplannedThroughRun
`func (o *LocalCycleCreated) UnsetReplannedThroughRun()`

UnsetReplannedThroughRun ensures that no value is present for ReplannedThroughRun, not even an explicit nil
### GetRepoId

`func (o *LocalCycleCreated) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *LocalCycleCreated) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *LocalCycleCreated) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.


### SetRepoIdNil

`func (o *LocalCycleCreated) SetRepoIdNil(b bool)`

 SetRepoIdNil sets the value for RepoId to be an explicit nil

### UnsetRepoId
`func (o *LocalCycleCreated) UnsetRepoId()`

UnsetRepoId ensures that no value is present for RepoId, not even an explicit nil
### GetRequestedByUserId

`func (o *LocalCycleCreated) GetRequestedByUserId() string`

GetRequestedByUserId returns the RequestedByUserId field if non-nil, zero value otherwise.

### GetRequestedByUserIdOk

`func (o *LocalCycleCreated) GetRequestedByUserIdOk() (*string, bool)`

GetRequestedByUserIdOk returns a tuple with the RequestedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedByUserId

`func (o *LocalCycleCreated) SetRequestedByUserId(v string)`

SetRequestedByUserId sets RequestedByUserId field to given value.


### SetRequestedByUserIdNil

`func (o *LocalCycleCreated) SetRequestedByUserIdNil(b bool)`

 SetRequestedByUserIdNil sets the value for RequestedByUserId to be an explicit nil

### UnsetRequestedByUserId
`func (o *LocalCycleCreated) UnsetRequestedByUserId()`

UnsetRequestedByUserId ensures that no value is present for RequestedByUserId, not even an explicit nil
### GetRevision

`func (o *LocalCycleCreated) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *LocalCycleCreated) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *LocalCycleCreated) SetRevision(v int32)`

SetRevision sets Revision field to given value.


### GetRole

`func (o *LocalCycleCreated) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *LocalCycleCreated) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *LocalCycleCreated) SetRole(v string)`

SetRole sets Role field to given value.


### SetRoleNil

`func (o *LocalCycleCreated) SetRoleNil(b bool)`

 SetRoleNil sets the value for Role to be an explicit nil

### UnsetRole
`func (o *LocalCycleCreated) UnsetRole()`

UnsetRole ensures that no value is present for Role, not even an explicit nil
### GetRunPin

`func (o *LocalCycleCreated) GetRunPin() CycleRunPin`

GetRunPin returns the RunPin field if non-nil, zero value otherwise.

### GetRunPinOk

`func (o *LocalCycleCreated) GetRunPinOk() (*CycleRunPin, bool)`

GetRunPinOk returns a tuple with the RunPin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunPin

`func (o *LocalCycleCreated) SetRunPin(v CycleRunPin)`

SetRunPin sets RunPin field to given value.


### SetRunPinNil

`func (o *LocalCycleCreated) SetRunPinNil(b bool)`

 SetRunPinNil sets the value for RunPin to be an explicit nil

### UnsetRunPin
`func (o *LocalCycleCreated) UnsetRunPin()`

UnsetRunPin ensures that no value is present for RunPin, not even an explicit nil
### GetSource

`func (o *LocalCycleCreated) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *LocalCycleCreated) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *LocalCycleCreated) SetSource(v string)`

SetSource sets Source field to given value.


### SetSourceNil

`func (o *LocalCycleCreated) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *LocalCycleCreated) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil
### GetStage

`func (o *LocalCycleCreated) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *LocalCycleCreated) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *LocalCycleCreated) SetStage(v string)`

SetStage sets Stage field to given value.


### SetStageNil

`func (o *LocalCycleCreated) SetStageNil(b bool)`

 SetStageNil sets the value for Stage to be an explicit nil

### UnsetStage
`func (o *LocalCycleCreated) UnsetStage()`

UnsetStage ensures that no value is present for Stage, not even an explicit nil
### GetStageColumn

`func (o *LocalCycleCreated) GetStageColumn() string`

GetStageColumn returns the StageColumn field if non-nil, zero value otherwise.

### GetStageColumnOk

`func (o *LocalCycleCreated) GetStageColumnOk() (*string, bool)`

GetStageColumnOk returns a tuple with the StageColumn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStageColumn

`func (o *LocalCycleCreated) SetStageColumn(v string)`

SetStageColumn sets StageColumn field to given value.


### SetStageColumnNil

`func (o *LocalCycleCreated) SetStageColumnNil(b bool)`

 SetStageColumnNil sets the value for StageColumn to be an explicit nil

### UnsetStageColumn
`func (o *LocalCycleCreated) UnsetStageColumn()`

UnsetStageColumn ensures that no value is present for StageColumn, not even an explicit nil
### GetStageHistory

`func (o *LocalCycleCreated) GetStageHistory() []CycleStageHistoryInner`

GetStageHistory returns the StageHistory field if non-nil, zero value otherwise.

### GetStageHistoryOk

`func (o *LocalCycleCreated) GetStageHistoryOk() (*[]CycleStageHistoryInner, bool)`

GetStageHistoryOk returns a tuple with the StageHistory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStageHistory

`func (o *LocalCycleCreated) SetStageHistory(v []CycleStageHistoryInner)`

SetStageHistory sets StageHistory field to given value.


### GetStatus

`func (o *LocalCycleCreated) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *LocalCycleCreated) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *LocalCycleCreated) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTakeover

`func (o *LocalCycleCreated) GetTakeover() CycleTakeover`

GetTakeover returns the Takeover field if non-nil, zero value otherwise.

### GetTakeoverOk

`func (o *LocalCycleCreated) GetTakeoverOk() (*CycleTakeover, bool)`

GetTakeoverOk returns a tuple with the Takeover field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTakeover

`func (o *LocalCycleCreated) SetTakeover(v CycleTakeover)`

SetTakeover sets Takeover field to given value.


### SetTakeoverNil

`func (o *LocalCycleCreated) SetTakeoverNil(b bool)`

 SetTakeoverNil sets the value for Takeover to be an explicit nil

### UnsetTakeover
`func (o *LocalCycleCreated) UnsetTakeover()`

UnsetTakeover ensures that no value is present for Takeover, not even an explicit nil
### GetTargetBranch

`func (o *LocalCycleCreated) GetTargetBranch() string`

GetTargetBranch returns the TargetBranch field if non-nil, zero value otherwise.

### GetTargetBranchOk

`func (o *LocalCycleCreated) GetTargetBranchOk() (*string, bool)`

GetTargetBranchOk returns a tuple with the TargetBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetBranch

`func (o *LocalCycleCreated) SetTargetBranch(v string)`

SetTargetBranch sets TargetBranch field to given value.


### SetTargetBranchNil

`func (o *LocalCycleCreated) SetTargetBranchNil(b bool)`

 SetTargetBranchNil sets the value for TargetBranch to be an explicit nil

### UnsetTargetBranch
`func (o *LocalCycleCreated) UnsetTargetBranch()`

UnsetTargetBranch ensures that no value is present for TargetBranch, not even an explicit nil
### GetTaskTimeoutMinutes

`func (o *LocalCycleCreated) GetTaskTimeoutMinutes() int32`

GetTaskTimeoutMinutes returns the TaskTimeoutMinutes field if non-nil, zero value otherwise.

### GetTaskTimeoutMinutesOk

`func (o *LocalCycleCreated) GetTaskTimeoutMinutesOk() (*int32, bool)`

GetTaskTimeoutMinutesOk returns a tuple with the TaskTimeoutMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskTimeoutMinutes

`func (o *LocalCycleCreated) SetTaskTimeoutMinutes(v int32)`

SetTaskTimeoutMinutes sets TaskTimeoutMinutes field to given value.


### GetTitle

`func (o *LocalCycleCreated) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *LocalCycleCreated) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *LocalCycleCreated) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetTotalCostMicros

`func (o *LocalCycleCreated) GetTotalCostMicros() int64`

GetTotalCostMicros returns the TotalCostMicros field if non-nil, zero value otherwise.

### GetTotalCostMicrosOk

`func (o *LocalCycleCreated) GetTotalCostMicrosOk() (*int64, bool)`

GetTotalCostMicrosOk returns a tuple with the TotalCostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCostMicros

`func (o *LocalCycleCreated) SetTotalCostMicros(v int64)`

SetTotalCostMicros sets TotalCostMicros field to given value.


### SetTotalCostMicrosNil

`func (o *LocalCycleCreated) SetTotalCostMicrosNil(b bool)`

 SetTotalCostMicrosNil sets the value for TotalCostMicros to be an explicit nil

### UnsetTotalCostMicros
`func (o *LocalCycleCreated) UnsetTotalCostMicros()`

UnsetTotalCostMicros ensures that no value is present for TotalCostMicros, not even an explicit nil
### GetUpdatedAt

`func (o *LocalCycleCreated) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *LocalCycleCreated) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *LocalCycleCreated) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetUserDriven

`func (o *LocalCycleCreated) GetUserDriven() bool`

GetUserDriven returns the UserDriven field if non-nil, zero value otherwise.

### GetUserDrivenOk

`func (o *LocalCycleCreated) GetUserDrivenOk() (*bool, bool)`

GetUserDrivenOk returns a tuple with the UserDriven field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserDriven

`func (o *LocalCycleCreated) SetUserDriven(v bool)`

SetUserDriven sets UserDriven field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


