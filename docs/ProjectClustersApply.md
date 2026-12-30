# ProjectClustersApply

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Attachments** | [**[]ProjectClustersApplyAttachmentsInner**](ProjectClustersApplyAttachmentsInner.md) |  |
**Clusters** | [**[]ProjectClustersApplyClustersInner**](ProjectClustersApplyClustersInner.md) |  |
**Detached** | [**[]ProjectClustersApplyDetachedInner**](ProjectClustersApplyDetachedInner.md) |  |
**DryRun** | **bool** |  |
**Lock** | [**ProjectClustersApplyLock**](ProjectClustersApplyLock.md) |  |
**Notices** | Pointer to [**[]ClusterCheckNoticesInner**](ClusterCheckNoticesInner.md) |  | [optional]
**Owned** | **bool** |  |
**PausedCampaigns** | Pointer to **int32** |  | [optional]
**RebuildsEnvironment** | Pointer to **bool** |  | [optional] [default to true]
**References** | [**[]ProjectClustersApplyReferencesInner**](ProjectClustersApplyReferencesInner.md) |  |
**Triggers** | Pointer to [**ProjectClustersApplyTriggers**](ProjectClustersApplyTriggers.md) |  | [optional]

## Methods

### NewProjectClustersApply

`func NewProjectClustersApply(attachments []ProjectClustersApplyAttachmentsInner, clusters []ProjectClustersApplyClustersInner, detached []ProjectClustersApplyDetachedInner, dryRun bool, lock ProjectClustersApplyLock, owned bool, references []ProjectClustersApplyReferencesInner, ) *ProjectClustersApply`

NewProjectClustersApply instantiates a new ProjectClustersApply object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectClustersApplyWithDefaults

`func NewProjectClustersApplyWithDefaults() *ProjectClustersApply`

NewProjectClustersApplyWithDefaults instantiates a new ProjectClustersApply object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAttachments

`func (o *ProjectClustersApply) GetAttachments() []ProjectClustersApplyAttachmentsInner`

GetAttachments returns the Attachments field if non-nil, zero value otherwise.

### GetAttachmentsOk

`func (o *ProjectClustersApply) GetAttachmentsOk() (*[]ProjectClustersApplyAttachmentsInner, bool)`

GetAttachmentsOk returns a tuple with the Attachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachments

`func (o *ProjectClustersApply) SetAttachments(v []ProjectClustersApplyAttachmentsInner)`

SetAttachments sets Attachments field to given value.


### GetClusters

`func (o *ProjectClustersApply) GetClusters() []ProjectClustersApplyClustersInner`

GetClusters returns the Clusters field if non-nil, zero value otherwise.

### GetClustersOk

`func (o *ProjectClustersApply) GetClustersOk() (*[]ProjectClustersApplyClustersInner, bool)`

GetClustersOk returns a tuple with the Clusters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusters

`func (o *ProjectClustersApply) SetClusters(v []ProjectClustersApplyClustersInner)`

SetClusters sets Clusters field to given value.


### GetDetached

`func (o *ProjectClustersApply) GetDetached() []ProjectClustersApplyDetachedInner`

GetDetached returns the Detached field if non-nil, zero value otherwise.

### GetDetachedOk

`func (o *ProjectClustersApply) GetDetachedOk() (*[]ProjectClustersApplyDetachedInner, bool)`

GetDetachedOk returns a tuple with the Detached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetached

`func (o *ProjectClustersApply) SetDetached(v []ProjectClustersApplyDetachedInner)`

SetDetached sets Detached field to given value.


### GetDryRun

`func (o *ProjectClustersApply) GetDryRun() bool`

GetDryRun returns the DryRun field if non-nil, zero value otherwise.

### GetDryRunOk

`func (o *ProjectClustersApply) GetDryRunOk() (*bool, bool)`

GetDryRunOk returns a tuple with the DryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDryRun

`func (o *ProjectClustersApply) SetDryRun(v bool)`

SetDryRun sets DryRun field to given value.


### GetLock

`func (o *ProjectClustersApply) GetLock() ProjectClustersApplyLock`

GetLock returns the Lock field if non-nil, zero value otherwise.

### GetLockOk

`func (o *ProjectClustersApply) GetLockOk() (*ProjectClustersApplyLock, bool)`

GetLockOk returns a tuple with the Lock field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLock

`func (o *ProjectClustersApply) SetLock(v ProjectClustersApplyLock)`

SetLock sets Lock field to given value.


### GetNotices

`func (o *ProjectClustersApply) GetNotices() []ClusterCheckNoticesInner`

GetNotices returns the Notices field if non-nil, zero value otherwise.

### GetNoticesOk

`func (o *ProjectClustersApply) GetNoticesOk() (*[]ClusterCheckNoticesInner, bool)`

GetNoticesOk returns a tuple with the Notices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotices

`func (o *ProjectClustersApply) SetNotices(v []ClusterCheckNoticesInner)`

SetNotices sets Notices field to given value.

### HasNotices

`func (o *ProjectClustersApply) HasNotices() bool`

HasNotices returns a boolean if a field has been set.

### GetOwned

`func (o *ProjectClustersApply) GetOwned() bool`

GetOwned returns the Owned field if non-nil, zero value otherwise.

### GetOwnedOk

`func (o *ProjectClustersApply) GetOwnedOk() (*bool, bool)`

GetOwnedOk returns a tuple with the Owned field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwned

`func (o *ProjectClustersApply) SetOwned(v bool)`

SetOwned sets Owned field to given value.


### GetPausedCampaigns

`func (o *ProjectClustersApply) GetPausedCampaigns() int32`

GetPausedCampaigns returns the PausedCampaigns field if non-nil, zero value otherwise.

### GetPausedCampaignsOk

`func (o *ProjectClustersApply) GetPausedCampaignsOk() (*int32, bool)`

GetPausedCampaignsOk returns a tuple with the PausedCampaigns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedCampaigns

`func (o *ProjectClustersApply) SetPausedCampaigns(v int32)`

SetPausedCampaigns sets PausedCampaigns field to given value.

### HasPausedCampaigns

`func (o *ProjectClustersApply) HasPausedCampaigns() bool`

HasPausedCampaigns returns a boolean if a field has been set.

### GetRebuildsEnvironment

`func (o *ProjectClustersApply) GetRebuildsEnvironment() bool`

GetRebuildsEnvironment returns the RebuildsEnvironment field if non-nil, zero value otherwise.

### GetRebuildsEnvironmentOk

`func (o *ProjectClustersApply) GetRebuildsEnvironmentOk() (*bool, bool)`

GetRebuildsEnvironmentOk returns a tuple with the RebuildsEnvironment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRebuildsEnvironment

`func (o *ProjectClustersApply) SetRebuildsEnvironment(v bool)`

SetRebuildsEnvironment sets RebuildsEnvironment field to given value.

### HasRebuildsEnvironment

`func (o *ProjectClustersApply) HasRebuildsEnvironment() bool`

HasRebuildsEnvironment returns a boolean if a field has been set.

### GetReferences

`func (o *ProjectClustersApply) GetReferences() []ProjectClustersApplyReferencesInner`

GetReferences returns the References field if non-nil, zero value otherwise.

### GetReferencesOk

`func (o *ProjectClustersApply) GetReferencesOk() (*[]ProjectClustersApplyReferencesInner, bool)`

GetReferencesOk returns a tuple with the References field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReferences

`func (o *ProjectClustersApply) SetReferences(v []ProjectClustersApplyReferencesInner)`

SetReferences sets References field to given value.


### GetTriggers

`func (o *ProjectClustersApply) GetTriggers() ProjectClustersApplyTriggers`

GetTriggers returns the Triggers field if non-nil, zero value otherwise.

### GetTriggersOk

`func (o *ProjectClustersApply) GetTriggersOk() (*ProjectClustersApplyTriggers, bool)`

GetTriggersOk returns a tuple with the Triggers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggers

`func (o *ProjectClustersApply) SetTriggers(v ProjectClustersApplyTriggers)`

SetTriggers sets Triggers field to given value.

### HasTriggers

`func (o *ProjectClustersApply) HasTriggers() bool`

HasTriggers returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


