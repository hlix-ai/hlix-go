# ProjectAutopilotState

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutoDeleteOnMerge** | **bool** |  |
**BaseBranch** | **string** |  |
**Branch** | **string** |  |
**Id** | **string** |  |
**MergedRepoIds** | Pointer to **[]string** |  | [optional]
**PendingBranchDeletes** | Pointer to [**[]AutopilotStartedAutopilotPendingBranchDeletesInner**](AutopilotStartedAutopilotPendingBranchDeletesInner.md) |  | [optional]
**PrUrl** | **NullableString** |  |
**RepoBranches** | Pointer to **map[string]string** |  | [optional]
**RepoPrUrls** | Pointer to **map[string]string** |  | [optional]
**RepoStates** | Pointer to [**map[string]AutopilotStartedAutopilotRepoStatesValue**](AutopilotStartedAutopilotRepoStatesValue.md) |  | [optional]
**Scope** | [**AutopilotStartedAutopilotScope**](AutopilotStartedAutopilotScope.md) |  |
**StartedAt** | **string** |  |
**StartedByUserId** | Pointer to **NullableString** |  | [optional]
**Status** | Pointer to **string** |  | [optional]

## Methods

### NewProjectAutopilotState

`func NewProjectAutopilotState(autoDeleteOnMerge bool, baseBranch string, branch string, id string, prUrl NullableString, scope AutopilotStartedAutopilotScope, startedAt string, ) *ProjectAutopilotState`

NewProjectAutopilotState instantiates a new ProjectAutopilotState object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectAutopilotStateWithDefaults

`func NewProjectAutopilotStateWithDefaults() *ProjectAutopilotState`

NewProjectAutopilotStateWithDefaults instantiates a new ProjectAutopilotState object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutoDeleteOnMerge

`func (o *ProjectAutopilotState) GetAutoDeleteOnMerge() bool`

GetAutoDeleteOnMerge returns the AutoDeleteOnMerge field if non-nil, zero value otherwise.

### GetAutoDeleteOnMergeOk

`func (o *ProjectAutopilotState) GetAutoDeleteOnMergeOk() (*bool, bool)`

GetAutoDeleteOnMergeOk returns a tuple with the AutoDeleteOnMerge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoDeleteOnMerge

`func (o *ProjectAutopilotState) SetAutoDeleteOnMerge(v bool)`

SetAutoDeleteOnMerge sets AutoDeleteOnMerge field to given value.


### GetBaseBranch

`func (o *ProjectAutopilotState) GetBaseBranch() string`

GetBaseBranch returns the BaseBranch field if non-nil, zero value otherwise.

### GetBaseBranchOk

`func (o *ProjectAutopilotState) GetBaseBranchOk() (*string, bool)`

GetBaseBranchOk returns a tuple with the BaseBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseBranch

`func (o *ProjectAutopilotState) SetBaseBranch(v string)`

SetBaseBranch sets BaseBranch field to given value.


### GetBranch

`func (o *ProjectAutopilotState) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *ProjectAutopilotState) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *ProjectAutopilotState) SetBranch(v string)`

SetBranch sets Branch field to given value.


### GetId

`func (o *ProjectAutopilotState) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectAutopilotState) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectAutopilotState) SetId(v string)`

SetId sets Id field to given value.


### GetMergedRepoIds

`func (o *ProjectAutopilotState) GetMergedRepoIds() []string`

GetMergedRepoIds returns the MergedRepoIds field if non-nil, zero value otherwise.

### GetMergedRepoIdsOk

`func (o *ProjectAutopilotState) GetMergedRepoIdsOk() (*[]string, bool)`

GetMergedRepoIdsOk returns a tuple with the MergedRepoIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMergedRepoIds

`func (o *ProjectAutopilotState) SetMergedRepoIds(v []string)`

SetMergedRepoIds sets MergedRepoIds field to given value.

### HasMergedRepoIds

`func (o *ProjectAutopilotState) HasMergedRepoIds() bool`

HasMergedRepoIds returns a boolean if a field has been set.

### GetPendingBranchDeletes

`func (o *ProjectAutopilotState) GetPendingBranchDeletes() []AutopilotStartedAutopilotPendingBranchDeletesInner`

GetPendingBranchDeletes returns the PendingBranchDeletes field if non-nil, zero value otherwise.

### GetPendingBranchDeletesOk

`func (o *ProjectAutopilotState) GetPendingBranchDeletesOk() (*[]AutopilotStartedAutopilotPendingBranchDeletesInner, bool)`

GetPendingBranchDeletesOk returns a tuple with the PendingBranchDeletes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPendingBranchDeletes

`func (o *ProjectAutopilotState) SetPendingBranchDeletes(v []AutopilotStartedAutopilotPendingBranchDeletesInner)`

SetPendingBranchDeletes sets PendingBranchDeletes field to given value.

### HasPendingBranchDeletes

`func (o *ProjectAutopilotState) HasPendingBranchDeletes() bool`

HasPendingBranchDeletes returns a boolean if a field has been set.

### GetPrUrl

`func (o *ProjectAutopilotState) GetPrUrl() string`

GetPrUrl returns the PrUrl field if non-nil, zero value otherwise.

### GetPrUrlOk

`func (o *ProjectAutopilotState) GetPrUrlOk() (*string, bool)`

GetPrUrlOk returns a tuple with the PrUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrUrl

`func (o *ProjectAutopilotState) SetPrUrl(v string)`

SetPrUrl sets PrUrl field to given value.


### SetPrUrlNil

`func (o *ProjectAutopilotState) SetPrUrlNil(b bool)`

 SetPrUrlNil sets the value for PrUrl to be an explicit nil

### UnsetPrUrl
`func (o *ProjectAutopilotState) UnsetPrUrl()`

UnsetPrUrl ensures that no value is present for PrUrl, not even an explicit nil
### GetRepoBranches

`func (o *ProjectAutopilotState) GetRepoBranches() map[string]string`

GetRepoBranches returns the RepoBranches field if non-nil, zero value otherwise.

### GetRepoBranchesOk

`func (o *ProjectAutopilotState) GetRepoBranchesOk() (*map[string]string, bool)`

GetRepoBranchesOk returns a tuple with the RepoBranches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoBranches

`func (o *ProjectAutopilotState) SetRepoBranches(v map[string]string)`

SetRepoBranches sets RepoBranches field to given value.

### HasRepoBranches

`func (o *ProjectAutopilotState) HasRepoBranches() bool`

HasRepoBranches returns a boolean if a field has been set.

### GetRepoPrUrls

`func (o *ProjectAutopilotState) GetRepoPrUrls() map[string]string`

GetRepoPrUrls returns the RepoPrUrls field if non-nil, zero value otherwise.

### GetRepoPrUrlsOk

`func (o *ProjectAutopilotState) GetRepoPrUrlsOk() (*map[string]string, bool)`

GetRepoPrUrlsOk returns a tuple with the RepoPrUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoPrUrls

`func (o *ProjectAutopilotState) SetRepoPrUrls(v map[string]string)`

SetRepoPrUrls sets RepoPrUrls field to given value.

### HasRepoPrUrls

`func (o *ProjectAutopilotState) HasRepoPrUrls() bool`

HasRepoPrUrls returns a boolean if a field has been set.

### GetRepoStates

`func (o *ProjectAutopilotState) GetRepoStates() map[string]AutopilotStartedAutopilotRepoStatesValue`

GetRepoStates returns the RepoStates field if non-nil, zero value otherwise.

### GetRepoStatesOk

`func (o *ProjectAutopilotState) GetRepoStatesOk() (*map[string]AutopilotStartedAutopilotRepoStatesValue, bool)`

GetRepoStatesOk returns a tuple with the RepoStates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoStates

`func (o *ProjectAutopilotState) SetRepoStates(v map[string]AutopilotStartedAutopilotRepoStatesValue)`

SetRepoStates sets RepoStates field to given value.

### HasRepoStates

`func (o *ProjectAutopilotState) HasRepoStates() bool`

HasRepoStates returns a boolean if a field has been set.

### GetScope

`func (o *ProjectAutopilotState) GetScope() AutopilotStartedAutopilotScope`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *ProjectAutopilotState) GetScopeOk() (*AutopilotStartedAutopilotScope, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *ProjectAutopilotState) SetScope(v AutopilotStartedAutopilotScope)`

SetScope sets Scope field to given value.


### GetStartedAt

`func (o *ProjectAutopilotState) GetStartedAt() string`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *ProjectAutopilotState) GetStartedAtOk() (*string, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *ProjectAutopilotState) SetStartedAt(v string)`

SetStartedAt sets StartedAt field to given value.


### GetStartedByUserId

`func (o *ProjectAutopilotState) GetStartedByUserId() string`

GetStartedByUserId returns the StartedByUserId field if non-nil, zero value otherwise.

### GetStartedByUserIdOk

`func (o *ProjectAutopilotState) GetStartedByUserIdOk() (*string, bool)`

GetStartedByUserIdOk returns a tuple with the StartedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedByUserId

`func (o *ProjectAutopilotState) SetStartedByUserId(v string)`

SetStartedByUserId sets StartedByUserId field to given value.

### HasStartedByUserId

`func (o *ProjectAutopilotState) HasStartedByUserId() bool`

HasStartedByUserId returns a boolean if a field has been set.

### SetStartedByUserIdNil

`func (o *ProjectAutopilotState) SetStartedByUserIdNil(b bool)`

 SetStartedByUserIdNil sets the value for StartedByUserId to be an explicit nil

### UnsetStartedByUserId
`func (o *ProjectAutopilotState) UnsetStartedByUserId()`

UnsetStartedByUserId ensures that no value is present for StartedByUserId, not even an explicit nil
### GetStatus

`func (o *ProjectAutopilotState) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProjectAutopilotState) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProjectAutopilotState) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ProjectAutopilotState) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


