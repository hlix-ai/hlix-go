# ProjectEntryCycle

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssignedUserId** | **NullableString** |  |
**BaseRef** | **NullableString** |  |
**BranchSlug** | **NullableString** |  |
**ClusterId** | **NullableString** |  |
**Cost** | Pointer to [**CycleDetailCost**](CycleDetailCost.md) |  | [optional]
**CreatedAt** | **string** |  |
**CreatedByRun** | [**NullableCycleDetailCreatedByRun**](CycleDetailCreatedByRun.md) |  |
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
**Handling** | **NullableString** |  |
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
**PreviewUrl** | **NullableString** |  |
**Priority** | **int32** |  |
**ProjectId** | **string** |  |
**RefinedReqs** | **NullableString** |  |
**ReplannedThroughRun** | **NullableInt32** |  |
**RepoId** | **NullableString** |  |
**RequestedByUserId** | **NullableString** |  |
**Revision** | **int32** |  |
**Role** | **NullableString** |  |
**RunPin** | [**NullableCycleRunPin**](CycleRunPin.md) |  |
**RunningMachines** | Pointer to [**[]CycleDetailRunningMachinesInner**](CycleDetailRunningMachinesInner.md) |  | [optional]
**Source** | **NullableString** |  |
**Stage** | **NullableString** |  |
**StageColumn** | **NullableString** |  |
**StageHistory** | [**[]CycleStageHistoryInner**](CycleStageHistoryInner.md) |  |
**Status** | **string** |  |
**Takeover** | [**NullableCycleTakeover**](CycleTakeover.md) |  |
**TargetBranch** | **NullableString** |  |
**TaskTimeoutMinutes** | **int32** |  |
**Tasks** | [**[]CycleDetailTasksInner**](CycleDetailTasksInner.md) |  |
**Title** | **string** |  |
**TotalCostMicros** | **NullableInt64** |  |
**UpdatedAt** | **string** |  |
**UserDriven** | **NullableBool** |  |

## Methods

### NewProjectEntryCycle

`func NewProjectEntryCycle(assignedUserId NullableString, baseRef NullableString, branchSlug NullableString, clusterId NullableString, createdAt string, createdByRun NullableCycleDetailCreatedByRun, createdByRunId NullableString, dependsOn []string, description string, deviceId NullableString, deviceName NullableString, e2eVideoUrl NullableString, handling NullableString, id string, kind string, linearIssueIdentifier NullableString, linearIssueUrl NullableString, localActivity NullableString, localActivityAt NullableString, organizationId string, originCycleId NullableString, outcomeSummary NullableString, prUrl NullableString, previewBranch NullableString, previewUrl NullableString, priority int32, projectId string, refinedReqs NullableString, replannedThroughRun NullableInt32, repoId NullableString, requestedByUserId NullableString, revision int32, role NullableString, runPin NullableCycleRunPin, source NullableString, stage NullableString, stageColumn NullableString, stageHistory []CycleStageHistoryInner, status string, takeover NullableCycleTakeover, targetBranch NullableString, taskTimeoutMinutes int32, tasks []CycleDetailTasksInner, title string, totalCostMicros NullableInt64, updatedAt string, userDriven NullableBool, ) *ProjectEntryCycle`

NewProjectEntryCycle instantiates a new ProjectEntryCycle object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectEntryCycleWithDefaults

`func NewProjectEntryCycleWithDefaults() *ProjectEntryCycle`

NewProjectEntryCycleWithDefaults instantiates a new ProjectEntryCycle object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAssignedUserId

`func (o *ProjectEntryCycle) GetAssignedUserId() string`

GetAssignedUserId returns the AssignedUserId field if non-nil, zero value otherwise.

### GetAssignedUserIdOk

`func (o *ProjectEntryCycle) GetAssignedUserIdOk() (*string, bool)`

GetAssignedUserIdOk returns a tuple with the AssignedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedUserId

`func (o *ProjectEntryCycle) SetAssignedUserId(v string)`

SetAssignedUserId sets AssignedUserId field to given value.


### SetAssignedUserIdNil

`func (o *ProjectEntryCycle) SetAssignedUserIdNil(b bool)`

 SetAssignedUserIdNil sets the value for AssignedUserId to be an explicit nil

### UnsetAssignedUserId
`func (o *ProjectEntryCycle) UnsetAssignedUserId()`

UnsetAssignedUserId ensures that no value is present for AssignedUserId, not even an explicit nil
### GetBaseRef

`func (o *ProjectEntryCycle) GetBaseRef() string`

GetBaseRef returns the BaseRef field if non-nil, zero value otherwise.

### GetBaseRefOk

`func (o *ProjectEntryCycle) GetBaseRefOk() (*string, bool)`

GetBaseRefOk returns a tuple with the BaseRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseRef

`func (o *ProjectEntryCycle) SetBaseRef(v string)`

SetBaseRef sets BaseRef field to given value.


### SetBaseRefNil

`func (o *ProjectEntryCycle) SetBaseRefNil(b bool)`

 SetBaseRefNil sets the value for BaseRef to be an explicit nil

### UnsetBaseRef
`func (o *ProjectEntryCycle) UnsetBaseRef()`

UnsetBaseRef ensures that no value is present for BaseRef, not even an explicit nil
### GetBranchSlug

`func (o *ProjectEntryCycle) GetBranchSlug() string`

GetBranchSlug returns the BranchSlug field if non-nil, zero value otherwise.

### GetBranchSlugOk

`func (o *ProjectEntryCycle) GetBranchSlugOk() (*string, bool)`

GetBranchSlugOk returns a tuple with the BranchSlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranchSlug

`func (o *ProjectEntryCycle) SetBranchSlug(v string)`

SetBranchSlug sets BranchSlug field to given value.


### SetBranchSlugNil

`func (o *ProjectEntryCycle) SetBranchSlugNil(b bool)`

 SetBranchSlugNil sets the value for BranchSlug to be an explicit nil

### UnsetBranchSlug
`func (o *ProjectEntryCycle) UnsetBranchSlug()`

UnsetBranchSlug ensures that no value is present for BranchSlug, not even an explicit nil
### GetClusterId

`func (o *ProjectEntryCycle) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *ProjectEntryCycle) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *ProjectEntryCycle) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### SetClusterIdNil

`func (o *ProjectEntryCycle) SetClusterIdNil(b bool)`

 SetClusterIdNil sets the value for ClusterId to be an explicit nil

### UnsetClusterId
`func (o *ProjectEntryCycle) UnsetClusterId()`

UnsetClusterId ensures that no value is present for ClusterId, not even an explicit nil
### GetCost

`func (o *ProjectEntryCycle) GetCost() CycleDetailCost`

GetCost returns the Cost field if non-nil, zero value otherwise.

### GetCostOk

`func (o *ProjectEntryCycle) GetCostOk() (*CycleDetailCost, bool)`

GetCostOk returns a tuple with the Cost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCost

`func (o *ProjectEntryCycle) SetCost(v CycleDetailCost)`

SetCost sets Cost field to given value.

### HasCost

`func (o *ProjectEntryCycle) HasCost() bool`

HasCost returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ProjectEntryCycle) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ProjectEntryCycle) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ProjectEntryCycle) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCreatedByRun

`func (o *ProjectEntryCycle) GetCreatedByRun() CycleDetailCreatedByRun`

GetCreatedByRun returns the CreatedByRun field if non-nil, zero value otherwise.

### GetCreatedByRunOk

`func (o *ProjectEntryCycle) GetCreatedByRunOk() (*CycleDetailCreatedByRun, bool)`

GetCreatedByRunOk returns a tuple with the CreatedByRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedByRun

`func (o *ProjectEntryCycle) SetCreatedByRun(v CycleDetailCreatedByRun)`

SetCreatedByRun sets CreatedByRun field to given value.


### SetCreatedByRunNil

`func (o *ProjectEntryCycle) SetCreatedByRunNil(b bool)`

 SetCreatedByRunNil sets the value for CreatedByRun to be an explicit nil

### UnsetCreatedByRun
`func (o *ProjectEntryCycle) UnsetCreatedByRun()`

UnsetCreatedByRun ensures that no value is present for CreatedByRun, not even an explicit nil
### GetCreatedByRunId

`func (o *ProjectEntryCycle) GetCreatedByRunId() string`

GetCreatedByRunId returns the CreatedByRunId field if non-nil, zero value otherwise.

### GetCreatedByRunIdOk

`func (o *ProjectEntryCycle) GetCreatedByRunIdOk() (*string, bool)`

GetCreatedByRunIdOk returns a tuple with the CreatedByRunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedByRunId

`func (o *ProjectEntryCycle) SetCreatedByRunId(v string)`

SetCreatedByRunId sets CreatedByRunId field to given value.


### SetCreatedByRunIdNil

`func (o *ProjectEntryCycle) SetCreatedByRunIdNil(b bool)`

 SetCreatedByRunIdNil sets the value for CreatedByRunId to be an explicit nil

### UnsetCreatedByRunId
`func (o *ProjectEntryCycle) UnsetCreatedByRunId()`

UnsetCreatedByRunId ensures that no value is present for CreatedByRunId, not even an explicit nil
### GetDependsOn

`func (o *ProjectEntryCycle) GetDependsOn() []string`

GetDependsOn returns the DependsOn field if non-nil, zero value otherwise.

### GetDependsOnOk

`func (o *ProjectEntryCycle) GetDependsOnOk() (*[]string, bool)`

GetDependsOnOk returns a tuple with the DependsOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependsOn

`func (o *ProjectEntryCycle) SetDependsOn(v []string)`

SetDependsOn sets DependsOn field to given value.


### GetDescription

`func (o *ProjectEntryCycle) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ProjectEntryCycle) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ProjectEntryCycle) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDeviceId

`func (o *ProjectEntryCycle) GetDeviceId() string`

GetDeviceId returns the DeviceId field if non-nil, zero value otherwise.

### GetDeviceIdOk

`func (o *ProjectEntryCycle) GetDeviceIdOk() (*string, bool)`

GetDeviceIdOk returns a tuple with the DeviceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceId

`func (o *ProjectEntryCycle) SetDeviceId(v string)`

SetDeviceId sets DeviceId field to given value.


### SetDeviceIdNil

`func (o *ProjectEntryCycle) SetDeviceIdNil(b bool)`

 SetDeviceIdNil sets the value for DeviceId to be an explicit nil

### UnsetDeviceId
`func (o *ProjectEntryCycle) UnsetDeviceId()`

UnsetDeviceId ensures that no value is present for DeviceId, not even an explicit nil
### GetDeviceName

`func (o *ProjectEntryCycle) GetDeviceName() string`

GetDeviceName returns the DeviceName field if non-nil, zero value otherwise.

### GetDeviceNameOk

`func (o *ProjectEntryCycle) GetDeviceNameOk() (*string, bool)`

GetDeviceNameOk returns a tuple with the DeviceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceName

`func (o *ProjectEntryCycle) SetDeviceName(v string)`

SetDeviceName sets DeviceName field to given value.


### SetDeviceNameNil

`func (o *ProjectEntryCycle) SetDeviceNameNil(b bool)`

 SetDeviceNameNil sets the value for DeviceName to be an explicit nil

### UnsetDeviceName
`func (o *ProjectEntryCycle) UnsetDeviceName()`

UnsetDeviceName ensures that no value is present for DeviceName, not even an explicit nil
### GetE2eVideoUrl

`func (o *ProjectEntryCycle) GetE2eVideoUrl() string`

GetE2eVideoUrl returns the E2eVideoUrl field if non-nil, zero value otherwise.

### GetE2eVideoUrlOk

`func (o *ProjectEntryCycle) GetE2eVideoUrlOk() (*string, bool)`

GetE2eVideoUrlOk returns a tuple with the E2eVideoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetE2eVideoUrl

`func (o *ProjectEntryCycle) SetE2eVideoUrl(v string)`

SetE2eVideoUrl sets E2eVideoUrl field to given value.


### SetE2eVideoUrlNil

`func (o *ProjectEntryCycle) SetE2eVideoUrlNil(b bool)`

 SetE2eVideoUrlNil sets the value for E2eVideoUrl to be an explicit nil

### UnsetE2eVideoUrl
`func (o *ProjectEntryCycle) UnsetE2eVideoUrl()`

UnsetE2eVideoUrl ensures that no value is present for E2eVideoUrl, not even an explicit nil
### GetEndedWithoutMerge

`func (o *ProjectEntryCycle) GetEndedWithoutMerge() bool`

GetEndedWithoutMerge returns the EndedWithoutMerge field if non-nil, zero value otherwise.

### GetEndedWithoutMergeOk

`func (o *ProjectEntryCycle) GetEndedWithoutMergeOk() (*bool, bool)`

GetEndedWithoutMergeOk returns a tuple with the EndedWithoutMerge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedWithoutMerge

`func (o *ProjectEntryCycle) SetEndedWithoutMerge(v bool)`

SetEndedWithoutMerge sets EndedWithoutMerge field to given value.

### HasEndedWithoutMerge

`func (o *ProjectEntryCycle) HasEndedWithoutMerge() bool`

HasEndedWithoutMerge returns a boolean if a field has been set.

### GetEstimateMicros

`func (o *ProjectEntryCycle) GetEstimateMicros() int64`

GetEstimateMicros returns the EstimateMicros field if non-nil, zero value otherwise.

### GetEstimateMicrosOk

`func (o *ProjectEntryCycle) GetEstimateMicrosOk() (*int64, bool)`

GetEstimateMicrosOk returns a tuple with the EstimateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateMicros

`func (o *ProjectEntryCycle) SetEstimateMicros(v int64)`

SetEstimateMicros sets EstimateMicros field to given value.

### HasEstimateMicros

`func (o *ProjectEntryCycle) HasEstimateMicros() bool`

HasEstimateMicros returns a boolean if a field has been set.

### GetEstimateSamples

`func (o *ProjectEntryCycle) GetEstimateSamples() int32`

GetEstimateSamples returns the EstimateSamples field if non-nil, zero value otherwise.

### GetEstimateSamplesOk

`func (o *ProjectEntryCycle) GetEstimateSamplesOk() (*int32, bool)`

GetEstimateSamplesOk returns a tuple with the EstimateSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSamples

`func (o *ProjectEntryCycle) SetEstimateSamples(v int32)`

SetEstimateSamples sets EstimateSamples field to given value.

### HasEstimateSamples

`func (o *ProjectEntryCycle) HasEstimateSamples() bool`

HasEstimateSamples returns a boolean if a field has been set.

### GetEstimateSource

`func (o *ProjectEntryCycle) GetEstimateSource() string`

GetEstimateSource returns the EstimateSource field if non-nil, zero value otherwise.

### GetEstimateSourceOk

`func (o *ProjectEntryCycle) GetEstimateSourceOk() (*string, bool)`

GetEstimateSourceOk returns a tuple with the EstimateSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSource

`func (o *ProjectEntryCycle) SetEstimateSource(v string)`

SetEstimateSource sets EstimateSource field to given value.

### HasEstimateSource

`func (o *ProjectEntryCycle) HasEstimateSource() bool`

HasEstimateSource returns a boolean if a field has been set.

### GetHandling

`func (o *ProjectEntryCycle) GetHandling() string`

GetHandling returns the Handling field if non-nil, zero value otherwise.

### GetHandlingOk

`func (o *ProjectEntryCycle) GetHandlingOk() (*string, bool)`

GetHandlingOk returns a tuple with the Handling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHandling

`func (o *ProjectEntryCycle) SetHandling(v string)`

SetHandling sets Handling field to given value.


### SetHandlingNil

`func (o *ProjectEntryCycle) SetHandlingNil(b bool)`

 SetHandlingNil sets the value for Handling to be an explicit nil

### UnsetHandling
`func (o *ProjectEntryCycle) UnsetHandling()`

UnsetHandling ensures that no value is present for Handling, not even an explicit nil
### GetId

`func (o *ProjectEntryCycle) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectEntryCycle) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectEntryCycle) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *ProjectEntryCycle) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ProjectEntryCycle) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ProjectEntryCycle) SetKind(v string)`

SetKind sets Kind field to given value.


### GetLinearIssueIdentifier

`func (o *ProjectEntryCycle) GetLinearIssueIdentifier() string`

GetLinearIssueIdentifier returns the LinearIssueIdentifier field if non-nil, zero value otherwise.

### GetLinearIssueIdentifierOk

`func (o *ProjectEntryCycle) GetLinearIssueIdentifierOk() (*string, bool)`

GetLinearIssueIdentifierOk returns a tuple with the LinearIssueIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinearIssueIdentifier

`func (o *ProjectEntryCycle) SetLinearIssueIdentifier(v string)`

SetLinearIssueIdentifier sets LinearIssueIdentifier field to given value.


### SetLinearIssueIdentifierNil

`func (o *ProjectEntryCycle) SetLinearIssueIdentifierNil(b bool)`

 SetLinearIssueIdentifierNil sets the value for LinearIssueIdentifier to be an explicit nil

### UnsetLinearIssueIdentifier
`func (o *ProjectEntryCycle) UnsetLinearIssueIdentifier()`

UnsetLinearIssueIdentifier ensures that no value is present for LinearIssueIdentifier, not even an explicit nil
### GetLinearIssueUrl

`func (o *ProjectEntryCycle) GetLinearIssueUrl() string`

GetLinearIssueUrl returns the LinearIssueUrl field if non-nil, zero value otherwise.

### GetLinearIssueUrlOk

`func (o *ProjectEntryCycle) GetLinearIssueUrlOk() (*string, bool)`

GetLinearIssueUrlOk returns a tuple with the LinearIssueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinearIssueUrl

`func (o *ProjectEntryCycle) SetLinearIssueUrl(v string)`

SetLinearIssueUrl sets LinearIssueUrl field to given value.


### SetLinearIssueUrlNil

`func (o *ProjectEntryCycle) SetLinearIssueUrlNil(b bool)`

 SetLinearIssueUrlNil sets the value for LinearIssueUrl to be an explicit nil

### UnsetLinearIssueUrl
`func (o *ProjectEntryCycle) UnsetLinearIssueUrl()`

UnsetLinearIssueUrl ensures that no value is present for LinearIssueUrl, not even an explicit nil
### GetLocalActivity

`func (o *ProjectEntryCycle) GetLocalActivity() string`

GetLocalActivity returns the LocalActivity field if non-nil, zero value otherwise.

### GetLocalActivityOk

`func (o *ProjectEntryCycle) GetLocalActivityOk() (*string, bool)`

GetLocalActivityOk returns a tuple with the LocalActivity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalActivity

`func (o *ProjectEntryCycle) SetLocalActivity(v string)`

SetLocalActivity sets LocalActivity field to given value.


### SetLocalActivityNil

`func (o *ProjectEntryCycle) SetLocalActivityNil(b bool)`

 SetLocalActivityNil sets the value for LocalActivity to be an explicit nil

### UnsetLocalActivity
`func (o *ProjectEntryCycle) UnsetLocalActivity()`

UnsetLocalActivity ensures that no value is present for LocalActivity, not even an explicit nil
### GetLocalActivityAt

`func (o *ProjectEntryCycle) GetLocalActivityAt() string`

GetLocalActivityAt returns the LocalActivityAt field if non-nil, zero value otherwise.

### GetLocalActivityAtOk

`func (o *ProjectEntryCycle) GetLocalActivityAtOk() (*string, bool)`

GetLocalActivityAtOk returns a tuple with the LocalActivityAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalActivityAt

`func (o *ProjectEntryCycle) SetLocalActivityAt(v string)`

SetLocalActivityAt sets LocalActivityAt field to given value.


### SetLocalActivityAtNil

`func (o *ProjectEntryCycle) SetLocalActivityAtNil(b bool)`

 SetLocalActivityAtNil sets the value for LocalActivityAt to be an explicit nil

### UnsetLocalActivityAt
`func (o *ProjectEntryCycle) UnsetLocalActivityAt()`

UnsetLocalActivityAt ensures that no value is present for LocalActivityAt, not even an explicit nil
### GetOrganizationId

`func (o *ProjectEntryCycle) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ProjectEntryCycle) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ProjectEntryCycle) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetOriginCycleId

`func (o *ProjectEntryCycle) GetOriginCycleId() string`

GetOriginCycleId returns the OriginCycleId field if non-nil, zero value otherwise.

### GetOriginCycleIdOk

`func (o *ProjectEntryCycle) GetOriginCycleIdOk() (*string, bool)`

GetOriginCycleIdOk returns a tuple with the OriginCycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginCycleId

`func (o *ProjectEntryCycle) SetOriginCycleId(v string)`

SetOriginCycleId sets OriginCycleId field to given value.


### SetOriginCycleIdNil

`func (o *ProjectEntryCycle) SetOriginCycleIdNil(b bool)`

 SetOriginCycleIdNil sets the value for OriginCycleId to be an explicit nil

### UnsetOriginCycleId
`func (o *ProjectEntryCycle) UnsetOriginCycleId()`

UnsetOriginCycleId ensures that no value is present for OriginCycleId, not even an explicit nil
### GetOutcomeSummary

`func (o *ProjectEntryCycle) GetOutcomeSummary() string`

GetOutcomeSummary returns the OutcomeSummary field if non-nil, zero value otherwise.

### GetOutcomeSummaryOk

`func (o *ProjectEntryCycle) GetOutcomeSummaryOk() (*string, bool)`

GetOutcomeSummaryOk returns a tuple with the OutcomeSummary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcomeSummary

`func (o *ProjectEntryCycle) SetOutcomeSummary(v string)`

SetOutcomeSummary sets OutcomeSummary field to given value.


### SetOutcomeSummaryNil

`func (o *ProjectEntryCycle) SetOutcomeSummaryNil(b bool)`

 SetOutcomeSummaryNil sets the value for OutcomeSummary to be an explicit nil

### UnsetOutcomeSummary
`func (o *ProjectEntryCycle) UnsetOutcomeSummary()`

UnsetOutcomeSummary ensures that no value is present for OutcomeSummary, not even an explicit nil
### GetPrUrl

`func (o *ProjectEntryCycle) GetPrUrl() string`

GetPrUrl returns the PrUrl field if non-nil, zero value otherwise.

### GetPrUrlOk

`func (o *ProjectEntryCycle) GetPrUrlOk() (*string, bool)`

GetPrUrlOk returns a tuple with the PrUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrUrl

`func (o *ProjectEntryCycle) SetPrUrl(v string)`

SetPrUrl sets PrUrl field to given value.


### SetPrUrlNil

`func (o *ProjectEntryCycle) SetPrUrlNil(b bool)`

 SetPrUrlNil sets the value for PrUrl to be an explicit nil

### UnsetPrUrl
`func (o *ProjectEntryCycle) UnsetPrUrl()`

UnsetPrUrl ensures that no value is present for PrUrl, not even an explicit nil
### GetPreviewBranch

`func (o *ProjectEntryCycle) GetPreviewBranch() string`

GetPreviewBranch returns the PreviewBranch field if non-nil, zero value otherwise.

### GetPreviewBranchOk

`func (o *ProjectEntryCycle) GetPreviewBranchOk() (*string, bool)`

GetPreviewBranchOk returns a tuple with the PreviewBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewBranch

`func (o *ProjectEntryCycle) SetPreviewBranch(v string)`

SetPreviewBranch sets PreviewBranch field to given value.


### SetPreviewBranchNil

`func (o *ProjectEntryCycle) SetPreviewBranchNil(b bool)`

 SetPreviewBranchNil sets the value for PreviewBranch to be an explicit nil

### UnsetPreviewBranch
`func (o *ProjectEntryCycle) UnsetPreviewBranch()`

UnsetPreviewBranch ensures that no value is present for PreviewBranch, not even an explicit nil
### GetPreviewUrl

`func (o *ProjectEntryCycle) GetPreviewUrl() string`

GetPreviewUrl returns the PreviewUrl field if non-nil, zero value otherwise.

### GetPreviewUrlOk

`func (o *ProjectEntryCycle) GetPreviewUrlOk() (*string, bool)`

GetPreviewUrlOk returns a tuple with the PreviewUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewUrl

`func (o *ProjectEntryCycle) SetPreviewUrl(v string)`

SetPreviewUrl sets PreviewUrl field to given value.


### SetPreviewUrlNil

`func (o *ProjectEntryCycle) SetPreviewUrlNil(b bool)`

 SetPreviewUrlNil sets the value for PreviewUrl to be an explicit nil

### UnsetPreviewUrl
`func (o *ProjectEntryCycle) UnsetPreviewUrl()`

UnsetPreviewUrl ensures that no value is present for PreviewUrl, not even an explicit nil
### GetPriority

`func (o *ProjectEntryCycle) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *ProjectEntryCycle) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *ProjectEntryCycle) SetPriority(v int32)`

SetPriority sets Priority field to given value.


### GetProjectId

`func (o *ProjectEntryCycle) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ProjectEntryCycle) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ProjectEntryCycle) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRefinedReqs

`func (o *ProjectEntryCycle) GetRefinedReqs() string`

GetRefinedReqs returns the RefinedReqs field if non-nil, zero value otherwise.

### GetRefinedReqsOk

`func (o *ProjectEntryCycle) GetRefinedReqsOk() (*string, bool)`

GetRefinedReqsOk returns a tuple with the RefinedReqs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefinedReqs

`func (o *ProjectEntryCycle) SetRefinedReqs(v string)`

SetRefinedReqs sets RefinedReqs field to given value.


### SetRefinedReqsNil

`func (o *ProjectEntryCycle) SetRefinedReqsNil(b bool)`

 SetRefinedReqsNil sets the value for RefinedReqs to be an explicit nil

### UnsetRefinedReqs
`func (o *ProjectEntryCycle) UnsetRefinedReqs()`

UnsetRefinedReqs ensures that no value is present for RefinedReqs, not even an explicit nil
### GetReplannedThroughRun

`func (o *ProjectEntryCycle) GetReplannedThroughRun() int32`

GetReplannedThroughRun returns the ReplannedThroughRun field if non-nil, zero value otherwise.

### GetReplannedThroughRunOk

`func (o *ProjectEntryCycle) GetReplannedThroughRunOk() (*int32, bool)`

GetReplannedThroughRunOk returns a tuple with the ReplannedThroughRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplannedThroughRun

`func (o *ProjectEntryCycle) SetReplannedThroughRun(v int32)`

SetReplannedThroughRun sets ReplannedThroughRun field to given value.


### SetReplannedThroughRunNil

`func (o *ProjectEntryCycle) SetReplannedThroughRunNil(b bool)`

 SetReplannedThroughRunNil sets the value for ReplannedThroughRun to be an explicit nil

### UnsetReplannedThroughRun
`func (o *ProjectEntryCycle) UnsetReplannedThroughRun()`

UnsetReplannedThroughRun ensures that no value is present for ReplannedThroughRun, not even an explicit nil
### GetRepoId

`func (o *ProjectEntryCycle) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *ProjectEntryCycle) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *ProjectEntryCycle) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.


### SetRepoIdNil

`func (o *ProjectEntryCycle) SetRepoIdNil(b bool)`

 SetRepoIdNil sets the value for RepoId to be an explicit nil

### UnsetRepoId
`func (o *ProjectEntryCycle) UnsetRepoId()`

UnsetRepoId ensures that no value is present for RepoId, not even an explicit nil
### GetRequestedByUserId

`func (o *ProjectEntryCycle) GetRequestedByUserId() string`

GetRequestedByUserId returns the RequestedByUserId field if non-nil, zero value otherwise.

### GetRequestedByUserIdOk

`func (o *ProjectEntryCycle) GetRequestedByUserIdOk() (*string, bool)`

GetRequestedByUserIdOk returns a tuple with the RequestedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedByUserId

`func (o *ProjectEntryCycle) SetRequestedByUserId(v string)`

SetRequestedByUserId sets RequestedByUserId field to given value.


### SetRequestedByUserIdNil

`func (o *ProjectEntryCycle) SetRequestedByUserIdNil(b bool)`

 SetRequestedByUserIdNil sets the value for RequestedByUserId to be an explicit nil

### UnsetRequestedByUserId
`func (o *ProjectEntryCycle) UnsetRequestedByUserId()`

UnsetRequestedByUserId ensures that no value is present for RequestedByUserId, not even an explicit nil
### GetRevision

`func (o *ProjectEntryCycle) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *ProjectEntryCycle) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *ProjectEntryCycle) SetRevision(v int32)`

SetRevision sets Revision field to given value.


### GetRole

`func (o *ProjectEntryCycle) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *ProjectEntryCycle) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *ProjectEntryCycle) SetRole(v string)`

SetRole sets Role field to given value.


### SetRoleNil

`func (o *ProjectEntryCycle) SetRoleNil(b bool)`

 SetRoleNil sets the value for Role to be an explicit nil

### UnsetRole
`func (o *ProjectEntryCycle) UnsetRole()`

UnsetRole ensures that no value is present for Role, not even an explicit nil
### GetRunPin

`func (o *ProjectEntryCycle) GetRunPin() CycleRunPin`

GetRunPin returns the RunPin field if non-nil, zero value otherwise.

### GetRunPinOk

`func (o *ProjectEntryCycle) GetRunPinOk() (*CycleRunPin, bool)`

GetRunPinOk returns a tuple with the RunPin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunPin

`func (o *ProjectEntryCycle) SetRunPin(v CycleRunPin)`

SetRunPin sets RunPin field to given value.


### SetRunPinNil

`func (o *ProjectEntryCycle) SetRunPinNil(b bool)`

 SetRunPinNil sets the value for RunPin to be an explicit nil

### UnsetRunPin
`func (o *ProjectEntryCycle) UnsetRunPin()`

UnsetRunPin ensures that no value is present for RunPin, not even an explicit nil
### GetRunningMachines

`func (o *ProjectEntryCycle) GetRunningMachines() []CycleDetailRunningMachinesInner`

GetRunningMachines returns the RunningMachines field if non-nil, zero value otherwise.

### GetRunningMachinesOk

`func (o *ProjectEntryCycle) GetRunningMachinesOk() (*[]CycleDetailRunningMachinesInner, bool)`

GetRunningMachinesOk returns a tuple with the RunningMachines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunningMachines

`func (o *ProjectEntryCycle) SetRunningMachines(v []CycleDetailRunningMachinesInner)`

SetRunningMachines sets RunningMachines field to given value.

### HasRunningMachines

`func (o *ProjectEntryCycle) HasRunningMachines() bool`

HasRunningMachines returns a boolean if a field has been set.

### GetSource

`func (o *ProjectEntryCycle) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ProjectEntryCycle) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ProjectEntryCycle) SetSource(v string)`

SetSource sets Source field to given value.


### SetSourceNil

`func (o *ProjectEntryCycle) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *ProjectEntryCycle) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil
### GetStage

`func (o *ProjectEntryCycle) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *ProjectEntryCycle) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *ProjectEntryCycle) SetStage(v string)`

SetStage sets Stage field to given value.


### SetStageNil

`func (o *ProjectEntryCycle) SetStageNil(b bool)`

 SetStageNil sets the value for Stage to be an explicit nil

### UnsetStage
`func (o *ProjectEntryCycle) UnsetStage()`

UnsetStage ensures that no value is present for Stage, not even an explicit nil
### GetStageColumn

`func (o *ProjectEntryCycle) GetStageColumn() string`

GetStageColumn returns the StageColumn field if non-nil, zero value otherwise.

### GetStageColumnOk

`func (o *ProjectEntryCycle) GetStageColumnOk() (*string, bool)`

GetStageColumnOk returns a tuple with the StageColumn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStageColumn

`func (o *ProjectEntryCycle) SetStageColumn(v string)`

SetStageColumn sets StageColumn field to given value.


### SetStageColumnNil

`func (o *ProjectEntryCycle) SetStageColumnNil(b bool)`

 SetStageColumnNil sets the value for StageColumn to be an explicit nil

### UnsetStageColumn
`func (o *ProjectEntryCycle) UnsetStageColumn()`

UnsetStageColumn ensures that no value is present for StageColumn, not even an explicit nil
### GetStageHistory

`func (o *ProjectEntryCycle) GetStageHistory() []CycleStageHistoryInner`

GetStageHistory returns the StageHistory field if non-nil, zero value otherwise.

### GetStageHistoryOk

`func (o *ProjectEntryCycle) GetStageHistoryOk() (*[]CycleStageHistoryInner, bool)`

GetStageHistoryOk returns a tuple with the StageHistory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStageHistory

`func (o *ProjectEntryCycle) SetStageHistory(v []CycleStageHistoryInner)`

SetStageHistory sets StageHistory field to given value.


### GetStatus

`func (o *ProjectEntryCycle) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProjectEntryCycle) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProjectEntryCycle) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTakeover

`func (o *ProjectEntryCycle) GetTakeover() CycleTakeover`

GetTakeover returns the Takeover field if non-nil, zero value otherwise.

### GetTakeoverOk

`func (o *ProjectEntryCycle) GetTakeoverOk() (*CycleTakeover, bool)`

GetTakeoverOk returns a tuple with the Takeover field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTakeover

`func (o *ProjectEntryCycle) SetTakeover(v CycleTakeover)`

SetTakeover sets Takeover field to given value.


### SetTakeoverNil

`func (o *ProjectEntryCycle) SetTakeoverNil(b bool)`

 SetTakeoverNil sets the value for Takeover to be an explicit nil

### UnsetTakeover
`func (o *ProjectEntryCycle) UnsetTakeover()`

UnsetTakeover ensures that no value is present for Takeover, not even an explicit nil
### GetTargetBranch

`func (o *ProjectEntryCycle) GetTargetBranch() string`

GetTargetBranch returns the TargetBranch field if non-nil, zero value otherwise.

### GetTargetBranchOk

`func (o *ProjectEntryCycle) GetTargetBranchOk() (*string, bool)`

GetTargetBranchOk returns a tuple with the TargetBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetBranch

`func (o *ProjectEntryCycle) SetTargetBranch(v string)`

SetTargetBranch sets TargetBranch field to given value.


### SetTargetBranchNil

`func (o *ProjectEntryCycle) SetTargetBranchNil(b bool)`

 SetTargetBranchNil sets the value for TargetBranch to be an explicit nil

### UnsetTargetBranch
`func (o *ProjectEntryCycle) UnsetTargetBranch()`

UnsetTargetBranch ensures that no value is present for TargetBranch, not even an explicit nil
### GetTaskTimeoutMinutes

`func (o *ProjectEntryCycle) GetTaskTimeoutMinutes() int32`

GetTaskTimeoutMinutes returns the TaskTimeoutMinutes field if non-nil, zero value otherwise.

### GetTaskTimeoutMinutesOk

`func (o *ProjectEntryCycle) GetTaskTimeoutMinutesOk() (*int32, bool)`

GetTaskTimeoutMinutesOk returns a tuple with the TaskTimeoutMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskTimeoutMinutes

`func (o *ProjectEntryCycle) SetTaskTimeoutMinutes(v int32)`

SetTaskTimeoutMinutes sets TaskTimeoutMinutes field to given value.


### GetTasks

`func (o *ProjectEntryCycle) GetTasks() []CycleDetailTasksInner`

GetTasks returns the Tasks field if non-nil, zero value otherwise.

### GetTasksOk

`func (o *ProjectEntryCycle) GetTasksOk() (*[]CycleDetailTasksInner, bool)`

GetTasksOk returns a tuple with the Tasks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasks

`func (o *ProjectEntryCycle) SetTasks(v []CycleDetailTasksInner)`

SetTasks sets Tasks field to given value.


### GetTitle

`func (o *ProjectEntryCycle) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ProjectEntryCycle) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ProjectEntryCycle) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetTotalCostMicros

`func (o *ProjectEntryCycle) GetTotalCostMicros() int64`

GetTotalCostMicros returns the TotalCostMicros field if non-nil, zero value otherwise.

### GetTotalCostMicrosOk

`func (o *ProjectEntryCycle) GetTotalCostMicrosOk() (*int64, bool)`

GetTotalCostMicrosOk returns a tuple with the TotalCostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCostMicros

`func (o *ProjectEntryCycle) SetTotalCostMicros(v int64)`

SetTotalCostMicros sets TotalCostMicros field to given value.


### SetTotalCostMicrosNil

`func (o *ProjectEntryCycle) SetTotalCostMicrosNil(b bool)`

 SetTotalCostMicrosNil sets the value for TotalCostMicros to be an explicit nil

### UnsetTotalCostMicros
`func (o *ProjectEntryCycle) UnsetTotalCostMicros()`

UnsetTotalCostMicros ensures that no value is present for TotalCostMicros, not even an explicit nil
### GetUpdatedAt

`func (o *ProjectEntryCycle) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ProjectEntryCycle) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ProjectEntryCycle) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetUserDriven

`func (o *ProjectEntryCycle) GetUserDriven() bool`

GetUserDriven returns the UserDriven field if non-nil, zero value otherwise.

### GetUserDrivenOk

`func (o *ProjectEntryCycle) GetUserDrivenOk() (*bool, bool)`

GetUserDrivenOk returns a tuple with the UserDriven field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserDriven

`func (o *ProjectEntryCycle) SetUserDriven(v bool)`

SetUserDriven sets UserDriven field to given value.


### SetUserDrivenNil

`func (o *ProjectEntryCycle) SetUserDrivenNil(b bool)`

 SetUserDrivenNil sets the value for UserDriven to be an explicit nil

### UnsetUserDriven
`func (o *ProjectEntryCycle) UnsetUserDriven()`

UnsetUserDriven ensures that no value is present for UserDriven, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


