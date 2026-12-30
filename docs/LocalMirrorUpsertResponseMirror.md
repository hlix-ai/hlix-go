# LocalMirrorUpsertResponseMirror

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentName** | **NullableString** |  |
**AllowTeamSteer** | **bool** |  |
**Branch** | **NullableString** |  |
**Checklist** | [**[]LocalMirrorDetailResponseMirrorChecklistInner**](LocalMirrorDetailResponseMirrorChecklistInner.md) |  |
**CreatedAt** | **string** |  |
**CycleId** | **NullableString** |  |
**DeviceId** | **NullableString** |  |
**DeviceName** | **NullableString** |  |
**ExpiresAt** | **string** |  |
**Id** | **string** |  |
**LastEntrySeq** | **int32** |  |
**OwnerImage** | **NullableString** |  |
**OwnerName** | **NullableString** |  |
**OwnerUserId** | **string** |  |
**ProjectId** | **string** |  |
**Status** | **string** |  |
**SummaryText** | **NullableString** |  |
**TouchedFiles** | **[]string** |  |
**UpdatedAt** | **string** |  |
**VisibilityTier** | **string** |  |

## Methods

### NewLocalMirrorUpsertResponseMirror

`func NewLocalMirrorUpsertResponseMirror(agentName NullableString, allowTeamSteer bool, branch NullableString, checklist []LocalMirrorDetailResponseMirrorChecklistInner, createdAt string, cycleId NullableString, deviceId NullableString, deviceName NullableString, expiresAt string, id string, lastEntrySeq int32, ownerImage NullableString, ownerName NullableString, ownerUserId string, projectId string, status string, summaryText NullableString, touchedFiles []string, updatedAt string, visibilityTier string, ) *LocalMirrorUpsertResponseMirror`

NewLocalMirrorUpsertResponseMirror instantiates a new LocalMirrorUpsertResponseMirror object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewLocalMirrorUpsertResponseMirrorWithDefaults

`func NewLocalMirrorUpsertResponseMirrorWithDefaults() *LocalMirrorUpsertResponseMirror`

NewLocalMirrorUpsertResponseMirrorWithDefaults instantiates a new LocalMirrorUpsertResponseMirror object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentName

`func (o *LocalMirrorUpsertResponseMirror) GetAgentName() string`

GetAgentName returns the AgentName field if non-nil, zero value otherwise.

### GetAgentNameOk

`func (o *LocalMirrorUpsertResponseMirror) GetAgentNameOk() (*string, bool)`

GetAgentNameOk returns a tuple with the AgentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentName

`func (o *LocalMirrorUpsertResponseMirror) SetAgentName(v string)`

SetAgentName sets AgentName field to given value.


### SetAgentNameNil

`func (o *LocalMirrorUpsertResponseMirror) SetAgentNameNil(b bool)`

 SetAgentNameNil sets the value for AgentName to be an explicit nil

### UnsetAgentName
`func (o *LocalMirrorUpsertResponseMirror) UnsetAgentName()`

UnsetAgentName ensures that no value is present for AgentName, not even an explicit nil
### GetAllowTeamSteer

`func (o *LocalMirrorUpsertResponseMirror) GetAllowTeamSteer() bool`

GetAllowTeamSteer returns the AllowTeamSteer field if non-nil, zero value otherwise.

### GetAllowTeamSteerOk

`func (o *LocalMirrorUpsertResponseMirror) GetAllowTeamSteerOk() (*bool, bool)`

GetAllowTeamSteerOk returns a tuple with the AllowTeamSteer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowTeamSteer

`func (o *LocalMirrorUpsertResponseMirror) SetAllowTeamSteer(v bool)`

SetAllowTeamSteer sets AllowTeamSteer field to given value.


### GetBranch

`func (o *LocalMirrorUpsertResponseMirror) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *LocalMirrorUpsertResponseMirror) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *LocalMirrorUpsertResponseMirror) SetBranch(v string)`

SetBranch sets Branch field to given value.


### SetBranchNil

`func (o *LocalMirrorUpsertResponseMirror) SetBranchNil(b bool)`

 SetBranchNil sets the value for Branch to be an explicit nil

### UnsetBranch
`func (o *LocalMirrorUpsertResponseMirror) UnsetBranch()`

UnsetBranch ensures that no value is present for Branch, not even an explicit nil
### GetChecklist

`func (o *LocalMirrorUpsertResponseMirror) GetChecklist() []LocalMirrorDetailResponseMirrorChecklistInner`

GetChecklist returns the Checklist field if non-nil, zero value otherwise.

### GetChecklistOk

`func (o *LocalMirrorUpsertResponseMirror) GetChecklistOk() (*[]LocalMirrorDetailResponseMirrorChecklistInner, bool)`

GetChecklistOk returns a tuple with the Checklist field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecklist

`func (o *LocalMirrorUpsertResponseMirror) SetChecklist(v []LocalMirrorDetailResponseMirrorChecklistInner)`

SetChecklist sets Checklist field to given value.


### GetCreatedAt

`func (o *LocalMirrorUpsertResponseMirror) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *LocalMirrorUpsertResponseMirror) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *LocalMirrorUpsertResponseMirror) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCycleId

`func (o *LocalMirrorUpsertResponseMirror) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *LocalMirrorUpsertResponseMirror) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *LocalMirrorUpsertResponseMirror) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *LocalMirrorUpsertResponseMirror) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *LocalMirrorUpsertResponseMirror) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDeviceId

`func (o *LocalMirrorUpsertResponseMirror) GetDeviceId() string`

GetDeviceId returns the DeviceId field if non-nil, zero value otherwise.

### GetDeviceIdOk

`func (o *LocalMirrorUpsertResponseMirror) GetDeviceIdOk() (*string, bool)`

GetDeviceIdOk returns a tuple with the DeviceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceId

`func (o *LocalMirrorUpsertResponseMirror) SetDeviceId(v string)`

SetDeviceId sets DeviceId field to given value.


### SetDeviceIdNil

`func (o *LocalMirrorUpsertResponseMirror) SetDeviceIdNil(b bool)`

 SetDeviceIdNil sets the value for DeviceId to be an explicit nil

### UnsetDeviceId
`func (o *LocalMirrorUpsertResponseMirror) UnsetDeviceId()`

UnsetDeviceId ensures that no value is present for DeviceId, not even an explicit nil
### GetDeviceName

`func (o *LocalMirrorUpsertResponseMirror) GetDeviceName() string`

GetDeviceName returns the DeviceName field if non-nil, zero value otherwise.

### GetDeviceNameOk

`func (o *LocalMirrorUpsertResponseMirror) GetDeviceNameOk() (*string, bool)`

GetDeviceNameOk returns a tuple with the DeviceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceName

`func (o *LocalMirrorUpsertResponseMirror) SetDeviceName(v string)`

SetDeviceName sets DeviceName field to given value.


### SetDeviceNameNil

`func (o *LocalMirrorUpsertResponseMirror) SetDeviceNameNil(b bool)`

 SetDeviceNameNil sets the value for DeviceName to be an explicit nil

### UnsetDeviceName
`func (o *LocalMirrorUpsertResponseMirror) UnsetDeviceName()`

UnsetDeviceName ensures that no value is present for DeviceName, not even an explicit nil
### GetExpiresAt

`func (o *LocalMirrorUpsertResponseMirror) GetExpiresAt() string`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *LocalMirrorUpsertResponseMirror) GetExpiresAtOk() (*string, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *LocalMirrorUpsertResponseMirror) SetExpiresAt(v string)`

SetExpiresAt sets ExpiresAt field to given value.


### GetId

`func (o *LocalMirrorUpsertResponseMirror) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *LocalMirrorUpsertResponseMirror) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *LocalMirrorUpsertResponseMirror) SetId(v string)`

SetId sets Id field to given value.


### GetLastEntrySeq

`func (o *LocalMirrorUpsertResponseMirror) GetLastEntrySeq() int32`

GetLastEntrySeq returns the LastEntrySeq field if non-nil, zero value otherwise.

### GetLastEntrySeqOk

`func (o *LocalMirrorUpsertResponseMirror) GetLastEntrySeqOk() (*int32, bool)`

GetLastEntrySeqOk returns a tuple with the LastEntrySeq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastEntrySeq

`func (o *LocalMirrorUpsertResponseMirror) SetLastEntrySeq(v int32)`

SetLastEntrySeq sets LastEntrySeq field to given value.


### GetOwnerImage

`func (o *LocalMirrorUpsertResponseMirror) GetOwnerImage() string`

GetOwnerImage returns the OwnerImage field if non-nil, zero value otherwise.

### GetOwnerImageOk

`func (o *LocalMirrorUpsertResponseMirror) GetOwnerImageOk() (*string, bool)`

GetOwnerImageOk returns a tuple with the OwnerImage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnerImage

`func (o *LocalMirrorUpsertResponseMirror) SetOwnerImage(v string)`

SetOwnerImage sets OwnerImage field to given value.


### SetOwnerImageNil

`func (o *LocalMirrorUpsertResponseMirror) SetOwnerImageNil(b bool)`

 SetOwnerImageNil sets the value for OwnerImage to be an explicit nil

### UnsetOwnerImage
`func (o *LocalMirrorUpsertResponseMirror) UnsetOwnerImage()`

UnsetOwnerImage ensures that no value is present for OwnerImage, not even an explicit nil
### GetOwnerName

`func (o *LocalMirrorUpsertResponseMirror) GetOwnerName() string`

GetOwnerName returns the OwnerName field if non-nil, zero value otherwise.

### GetOwnerNameOk

`func (o *LocalMirrorUpsertResponseMirror) GetOwnerNameOk() (*string, bool)`

GetOwnerNameOk returns a tuple with the OwnerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnerName

`func (o *LocalMirrorUpsertResponseMirror) SetOwnerName(v string)`

SetOwnerName sets OwnerName field to given value.


### SetOwnerNameNil

`func (o *LocalMirrorUpsertResponseMirror) SetOwnerNameNil(b bool)`

 SetOwnerNameNil sets the value for OwnerName to be an explicit nil

### UnsetOwnerName
`func (o *LocalMirrorUpsertResponseMirror) UnsetOwnerName()`

UnsetOwnerName ensures that no value is present for OwnerName, not even an explicit nil
### GetOwnerUserId

`func (o *LocalMirrorUpsertResponseMirror) GetOwnerUserId() string`

GetOwnerUserId returns the OwnerUserId field if non-nil, zero value otherwise.

### GetOwnerUserIdOk

`func (o *LocalMirrorUpsertResponseMirror) GetOwnerUserIdOk() (*string, bool)`

GetOwnerUserIdOk returns a tuple with the OwnerUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnerUserId

`func (o *LocalMirrorUpsertResponseMirror) SetOwnerUserId(v string)`

SetOwnerUserId sets OwnerUserId field to given value.


### GetProjectId

`func (o *LocalMirrorUpsertResponseMirror) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *LocalMirrorUpsertResponseMirror) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *LocalMirrorUpsertResponseMirror) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetStatus

`func (o *LocalMirrorUpsertResponseMirror) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *LocalMirrorUpsertResponseMirror) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *LocalMirrorUpsertResponseMirror) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetSummaryText

`func (o *LocalMirrorUpsertResponseMirror) GetSummaryText() string`

GetSummaryText returns the SummaryText field if non-nil, zero value otherwise.

### GetSummaryTextOk

`func (o *LocalMirrorUpsertResponseMirror) GetSummaryTextOk() (*string, bool)`

GetSummaryTextOk returns a tuple with the SummaryText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummaryText

`func (o *LocalMirrorUpsertResponseMirror) SetSummaryText(v string)`

SetSummaryText sets SummaryText field to given value.


### SetSummaryTextNil

`func (o *LocalMirrorUpsertResponseMirror) SetSummaryTextNil(b bool)`

 SetSummaryTextNil sets the value for SummaryText to be an explicit nil

### UnsetSummaryText
`func (o *LocalMirrorUpsertResponseMirror) UnsetSummaryText()`

UnsetSummaryText ensures that no value is present for SummaryText, not even an explicit nil
### GetTouchedFiles

`func (o *LocalMirrorUpsertResponseMirror) GetTouchedFiles() []string`

GetTouchedFiles returns the TouchedFiles field if non-nil, zero value otherwise.

### GetTouchedFilesOk

`func (o *LocalMirrorUpsertResponseMirror) GetTouchedFilesOk() (*[]string, bool)`

GetTouchedFilesOk returns a tuple with the TouchedFiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTouchedFiles

`func (o *LocalMirrorUpsertResponseMirror) SetTouchedFiles(v []string)`

SetTouchedFiles sets TouchedFiles field to given value.


### GetUpdatedAt

`func (o *LocalMirrorUpsertResponseMirror) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *LocalMirrorUpsertResponseMirror) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *LocalMirrorUpsertResponseMirror) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetVisibilityTier

`func (o *LocalMirrorUpsertResponseMirror) GetVisibilityTier() string`

GetVisibilityTier returns the VisibilityTier field if non-nil, zero value otherwise.

### GetVisibilityTierOk

`func (o *LocalMirrorUpsertResponseMirror) GetVisibilityTierOk() (*string, bool)`

GetVisibilityTierOk returns a tuple with the VisibilityTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibilityTier

`func (o *LocalMirrorUpsertResponseMirror) SetVisibilityTier(v string)`

SetVisibilityTier sets VisibilityTier field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


