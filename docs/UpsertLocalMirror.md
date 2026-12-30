# UpsertLocalMirror

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentName** | Pointer to **NullableString** |  | [optional]
**AllowTeamSteer** | Pointer to **bool** |  | [optional] [default to false]
**Branch** | Pointer to **NullableString** |  | [optional]
**Checklist** | Pointer to [**[]LocalMirrorDetailResponseMirrorChecklistInner**](LocalMirrorDetailResponseMirrorChecklistInner.md) |  | [optional]
**CycleId** | Pointer to **NullableString** |  | [optional]
**DeviceId** | **NullableString** |  |
**DeviceName** | Pointer to **NullableString** |  | [optional]
**Entries** | Pointer to [**[]UpsertLocalMirrorEntriesInner**](UpsertLocalMirrorEntriesInner.md) |  | [optional]
**FollowsWorkspace** | Pointer to **bool** |  | [optional]
**ProjectId** | **string** |  |
**Status** | Pointer to **string** |  | [optional] [default to "idle"]
**SummaryText** | Pointer to **NullableString** |  | [optional]
**TouchedFiles** | Pointer to **[]string** |  | [optional]
**UpdatedAt** | Pointer to **int32** |  | [optional]
**VisibilityTier** | **string** |  |

## Methods

### NewUpsertLocalMirror

`func NewUpsertLocalMirror(deviceId NullableString, projectId string, visibilityTier string, ) *UpsertLocalMirror`

NewUpsertLocalMirror instantiates a new UpsertLocalMirror object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewUpsertLocalMirrorWithDefaults

`func NewUpsertLocalMirrorWithDefaults() *UpsertLocalMirror`

NewUpsertLocalMirrorWithDefaults instantiates a new UpsertLocalMirror object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentName

`func (o *UpsertLocalMirror) GetAgentName() string`

GetAgentName returns the AgentName field if non-nil, zero value otherwise.

### GetAgentNameOk

`func (o *UpsertLocalMirror) GetAgentNameOk() (*string, bool)`

GetAgentNameOk returns a tuple with the AgentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentName

`func (o *UpsertLocalMirror) SetAgentName(v string)`

SetAgentName sets AgentName field to given value.

### HasAgentName

`func (o *UpsertLocalMirror) HasAgentName() bool`

HasAgentName returns a boolean if a field has been set.

### SetAgentNameNil

`func (o *UpsertLocalMirror) SetAgentNameNil(b bool)`

 SetAgentNameNil sets the value for AgentName to be an explicit nil

### UnsetAgentName
`func (o *UpsertLocalMirror) UnsetAgentName()`

UnsetAgentName ensures that no value is present for AgentName, not even an explicit nil
### GetAllowTeamSteer

`func (o *UpsertLocalMirror) GetAllowTeamSteer() bool`

GetAllowTeamSteer returns the AllowTeamSteer field if non-nil, zero value otherwise.

### GetAllowTeamSteerOk

`func (o *UpsertLocalMirror) GetAllowTeamSteerOk() (*bool, bool)`

GetAllowTeamSteerOk returns a tuple with the AllowTeamSteer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowTeamSteer

`func (o *UpsertLocalMirror) SetAllowTeamSteer(v bool)`

SetAllowTeamSteer sets AllowTeamSteer field to given value.

### HasAllowTeamSteer

`func (o *UpsertLocalMirror) HasAllowTeamSteer() bool`

HasAllowTeamSteer returns a boolean if a field has been set.

### GetBranch

`func (o *UpsertLocalMirror) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *UpsertLocalMirror) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *UpsertLocalMirror) SetBranch(v string)`

SetBranch sets Branch field to given value.

### HasBranch

`func (o *UpsertLocalMirror) HasBranch() bool`

HasBranch returns a boolean if a field has been set.

### SetBranchNil

`func (o *UpsertLocalMirror) SetBranchNil(b bool)`

 SetBranchNil sets the value for Branch to be an explicit nil

### UnsetBranch
`func (o *UpsertLocalMirror) UnsetBranch()`

UnsetBranch ensures that no value is present for Branch, not even an explicit nil
### GetChecklist

`func (o *UpsertLocalMirror) GetChecklist() []LocalMirrorDetailResponseMirrorChecklistInner`

GetChecklist returns the Checklist field if non-nil, zero value otherwise.

### GetChecklistOk

`func (o *UpsertLocalMirror) GetChecklistOk() (*[]LocalMirrorDetailResponseMirrorChecklistInner, bool)`

GetChecklistOk returns a tuple with the Checklist field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecklist

`func (o *UpsertLocalMirror) SetChecklist(v []LocalMirrorDetailResponseMirrorChecklistInner)`

SetChecklist sets Checklist field to given value.

### HasChecklist

`func (o *UpsertLocalMirror) HasChecklist() bool`

HasChecklist returns a boolean if a field has been set.

### GetCycleId

`func (o *UpsertLocalMirror) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *UpsertLocalMirror) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *UpsertLocalMirror) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.

### HasCycleId

`func (o *UpsertLocalMirror) HasCycleId() bool`

HasCycleId returns a boolean if a field has been set.

### SetCycleIdNil

`func (o *UpsertLocalMirror) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *UpsertLocalMirror) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDeviceId

`func (o *UpsertLocalMirror) GetDeviceId() string`

GetDeviceId returns the DeviceId field if non-nil, zero value otherwise.

### GetDeviceIdOk

`func (o *UpsertLocalMirror) GetDeviceIdOk() (*string, bool)`

GetDeviceIdOk returns a tuple with the DeviceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceId

`func (o *UpsertLocalMirror) SetDeviceId(v string)`

SetDeviceId sets DeviceId field to given value.


### SetDeviceIdNil

`func (o *UpsertLocalMirror) SetDeviceIdNil(b bool)`

 SetDeviceIdNil sets the value for DeviceId to be an explicit nil

### UnsetDeviceId
`func (o *UpsertLocalMirror) UnsetDeviceId()`

UnsetDeviceId ensures that no value is present for DeviceId, not even an explicit nil
### GetDeviceName

`func (o *UpsertLocalMirror) GetDeviceName() string`

GetDeviceName returns the DeviceName field if non-nil, zero value otherwise.

### GetDeviceNameOk

`func (o *UpsertLocalMirror) GetDeviceNameOk() (*string, bool)`

GetDeviceNameOk returns a tuple with the DeviceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceName

`func (o *UpsertLocalMirror) SetDeviceName(v string)`

SetDeviceName sets DeviceName field to given value.

### HasDeviceName

`func (o *UpsertLocalMirror) HasDeviceName() bool`

HasDeviceName returns a boolean if a field has been set.

### SetDeviceNameNil

`func (o *UpsertLocalMirror) SetDeviceNameNil(b bool)`

 SetDeviceNameNil sets the value for DeviceName to be an explicit nil

### UnsetDeviceName
`func (o *UpsertLocalMirror) UnsetDeviceName()`

UnsetDeviceName ensures that no value is present for DeviceName, not even an explicit nil
### GetEntries

`func (o *UpsertLocalMirror) GetEntries() []UpsertLocalMirrorEntriesInner`

GetEntries returns the Entries field if non-nil, zero value otherwise.

### GetEntriesOk

`func (o *UpsertLocalMirror) GetEntriesOk() (*[]UpsertLocalMirrorEntriesInner, bool)`

GetEntriesOk returns a tuple with the Entries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntries

`func (o *UpsertLocalMirror) SetEntries(v []UpsertLocalMirrorEntriesInner)`

SetEntries sets Entries field to given value.

### HasEntries

`func (o *UpsertLocalMirror) HasEntries() bool`

HasEntries returns a boolean if a field has been set.

### GetFollowsWorkspace

`func (o *UpsertLocalMirror) GetFollowsWorkspace() bool`

GetFollowsWorkspace returns the FollowsWorkspace field if non-nil, zero value otherwise.

### GetFollowsWorkspaceOk

`func (o *UpsertLocalMirror) GetFollowsWorkspaceOk() (*bool, bool)`

GetFollowsWorkspaceOk returns a tuple with the FollowsWorkspace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFollowsWorkspace

`func (o *UpsertLocalMirror) SetFollowsWorkspace(v bool)`

SetFollowsWorkspace sets FollowsWorkspace field to given value.

### HasFollowsWorkspace

`func (o *UpsertLocalMirror) HasFollowsWorkspace() bool`

HasFollowsWorkspace returns a boolean if a field has been set.

### GetProjectId

`func (o *UpsertLocalMirror) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *UpsertLocalMirror) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *UpsertLocalMirror) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetStatus

`func (o *UpsertLocalMirror) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *UpsertLocalMirror) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *UpsertLocalMirror) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *UpsertLocalMirror) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSummaryText

`func (o *UpsertLocalMirror) GetSummaryText() string`

GetSummaryText returns the SummaryText field if non-nil, zero value otherwise.

### GetSummaryTextOk

`func (o *UpsertLocalMirror) GetSummaryTextOk() (*string, bool)`

GetSummaryTextOk returns a tuple with the SummaryText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummaryText

`func (o *UpsertLocalMirror) SetSummaryText(v string)`

SetSummaryText sets SummaryText field to given value.

### HasSummaryText

`func (o *UpsertLocalMirror) HasSummaryText() bool`

HasSummaryText returns a boolean if a field has been set.

### SetSummaryTextNil

`func (o *UpsertLocalMirror) SetSummaryTextNil(b bool)`

 SetSummaryTextNil sets the value for SummaryText to be an explicit nil

### UnsetSummaryText
`func (o *UpsertLocalMirror) UnsetSummaryText()`

UnsetSummaryText ensures that no value is present for SummaryText, not even an explicit nil
### GetTouchedFiles

`func (o *UpsertLocalMirror) GetTouchedFiles() []string`

GetTouchedFiles returns the TouchedFiles field if non-nil, zero value otherwise.

### GetTouchedFilesOk

`func (o *UpsertLocalMirror) GetTouchedFilesOk() (*[]string, bool)`

GetTouchedFilesOk returns a tuple with the TouchedFiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTouchedFiles

`func (o *UpsertLocalMirror) SetTouchedFiles(v []string)`

SetTouchedFiles sets TouchedFiles field to given value.

### HasTouchedFiles

`func (o *UpsertLocalMirror) HasTouchedFiles() bool`

HasTouchedFiles returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *UpsertLocalMirror) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *UpsertLocalMirror) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *UpsertLocalMirror) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *UpsertLocalMirror) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetVisibilityTier

`func (o *UpsertLocalMirror) GetVisibilityTier() string`

GetVisibilityTier returns the VisibilityTier field if non-nil, zero value otherwise.

### GetVisibilityTierOk

`func (o *UpsertLocalMirror) GetVisibilityTierOk() (*string, bool)`

GetVisibilityTierOk returns a tuple with the VisibilityTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibilityTier

`func (o *UpsertLocalMirror) SetVisibilityTier(v string)`

SetVisibilityTier sets VisibilityTier field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


