# AdhocPreviewAccepted

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Accepted** | **bool** |  | [default to true]
**CycleId** | **NullableString** |  |
**GitBranch** | **string** |  |
**GitSha** | **string** |  |
**Kind** | **string** |  |
**Repo** | [**AdhocPreviewAcceptedRepo**](AdhocPreviewAcceptedRepo.md) |  |
**SelectedBy** | **string** |  |

## Methods

### NewAdhocPreviewAccepted

`func NewAdhocPreviewAccepted(accepted bool, cycleId NullableString, gitBranch string, gitSha string, kind string, repo AdhocPreviewAcceptedRepo, selectedBy string, ) *AdhocPreviewAccepted`

NewAdhocPreviewAccepted instantiates a new AdhocPreviewAccepted object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAdhocPreviewAcceptedWithDefaults

`func NewAdhocPreviewAcceptedWithDefaults() *AdhocPreviewAccepted`

NewAdhocPreviewAcceptedWithDefaults instantiates a new AdhocPreviewAccepted object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAccepted

`func (o *AdhocPreviewAccepted) GetAccepted() bool`

GetAccepted returns the Accepted field if non-nil, zero value otherwise.

### GetAcceptedOk

`func (o *AdhocPreviewAccepted) GetAcceptedOk() (*bool, bool)`

GetAcceptedOk returns a tuple with the Accepted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccepted

`func (o *AdhocPreviewAccepted) SetAccepted(v bool)`

SetAccepted sets Accepted field to given value.


### GetCycleId

`func (o *AdhocPreviewAccepted) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *AdhocPreviewAccepted) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *AdhocPreviewAccepted) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *AdhocPreviewAccepted) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *AdhocPreviewAccepted) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetGitBranch

`func (o *AdhocPreviewAccepted) GetGitBranch() string`

GetGitBranch returns the GitBranch field if non-nil, zero value otherwise.

### GetGitBranchOk

`func (o *AdhocPreviewAccepted) GetGitBranchOk() (*string, bool)`

GetGitBranchOk returns a tuple with the GitBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitBranch

`func (o *AdhocPreviewAccepted) SetGitBranch(v string)`

SetGitBranch sets GitBranch field to given value.


### GetGitSha

`func (o *AdhocPreviewAccepted) GetGitSha() string`

GetGitSha returns the GitSha field if non-nil, zero value otherwise.

### GetGitShaOk

`func (o *AdhocPreviewAccepted) GetGitShaOk() (*string, bool)`

GetGitShaOk returns a tuple with the GitSha field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitSha

`func (o *AdhocPreviewAccepted) SetGitSha(v string)`

SetGitSha sets GitSha field to given value.


### GetKind

`func (o *AdhocPreviewAccepted) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AdhocPreviewAccepted) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AdhocPreviewAccepted) SetKind(v string)`

SetKind sets Kind field to given value.


### GetRepo

`func (o *AdhocPreviewAccepted) GetRepo() AdhocPreviewAcceptedRepo`

GetRepo returns the Repo field if non-nil, zero value otherwise.

### GetRepoOk

`func (o *AdhocPreviewAccepted) GetRepoOk() (*AdhocPreviewAcceptedRepo, bool)`

GetRepoOk returns a tuple with the Repo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepo

`func (o *AdhocPreviewAccepted) SetRepo(v AdhocPreviewAcceptedRepo)`

SetRepo sets Repo field to given value.


### GetSelectedBy

`func (o *AdhocPreviewAccepted) GetSelectedBy() string`

GetSelectedBy returns the SelectedBy field if non-nil, zero value otherwise.

### GetSelectedByOk

`func (o *AdhocPreviewAccepted) GetSelectedByOk() (*string, bool)`

GetSelectedByOk returns a tuple with the SelectedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedBy

`func (o *AdhocPreviewAccepted) SetSelectedBy(v string)`

SetSelectedBy sets SelectedBy field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


