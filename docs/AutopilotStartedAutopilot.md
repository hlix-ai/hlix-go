# AutopilotStartedAutopilot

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

### NewAutopilotStartedAutopilot

`func NewAutopilotStartedAutopilot(autoDeleteOnMerge bool, baseBranch string, branch string, id string, prUrl NullableString, scope AutopilotStartedAutopilotScope, startedAt string, ) *AutopilotStartedAutopilot`

NewAutopilotStartedAutopilot instantiates a new AutopilotStartedAutopilot object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutopilotStartedAutopilotWithDefaults

`func NewAutopilotStartedAutopilotWithDefaults() *AutopilotStartedAutopilot`

NewAutopilotStartedAutopilotWithDefaults instantiates a new AutopilotStartedAutopilot object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutoDeleteOnMerge

`func (o *AutopilotStartedAutopilot) GetAutoDeleteOnMerge() bool`

GetAutoDeleteOnMerge returns the AutoDeleteOnMerge field if non-nil, zero value otherwise.

### GetAutoDeleteOnMergeOk

`func (o *AutopilotStartedAutopilot) GetAutoDeleteOnMergeOk() (*bool, bool)`

GetAutoDeleteOnMergeOk returns a tuple with the AutoDeleteOnMerge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoDeleteOnMerge

`func (o *AutopilotStartedAutopilot) SetAutoDeleteOnMerge(v bool)`

SetAutoDeleteOnMerge sets AutoDeleteOnMerge field to given value.


### GetBaseBranch

`func (o *AutopilotStartedAutopilot) GetBaseBranch() string`

GetBaseBranch returns the BaseBranch field if non-nil, zero value otherwise.

### GetBaseBranchOk

`func (o *AutopilotStartedAutopilot) GetBaseBranchOk() (*string, bool)`

GetBaseBranchOk returns a tuple with the BaseBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseBranch

`func (o *AutopilotStartedAutopilot) SetBaseBranch(v string)`

SetBaseBranch sets BaseBranch field to given value.


### GetBranch

`func (o *AutopilotStartedAutopilot) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *AutopilotStartedAutopilot) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *AutopilotStartedAutopilot) SetBranch(v string)`

SetBranch sets Branch field to given value.


### GetId

`func (o *AutopilotStartedAutopilot) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutopilotStartedAutopilot) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutopilotStartedAutopilot) SetId(v string)`

SetId sets Id field to given value.


### GetMergedRepoIds

`func (o *AutopilotStartedAutopilot) GetMergedRepoIds() []string`

GetMergedRepoIds returns the MergedRepoIds field if non-nil, zero value otherwise.

### GetMergedRepoIdsOk

`func (o *AutopilotStartedAutopilot) GetMergedRepoIdsOk() (*[]string, bool)`

GetMergedRepoIdsOk returns a tuple with the MergedRepoIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMergedRepoIds

`func (o *AutopilotStartedAutopilot) SetMergedRepoIds(v []string)`

SetMergedRepoIds sets MergedRepoIds field to given value.

### HasMergedRepoIds

`func (o *AutopilotStartedAutopilot) HasMergedRepoIds() bool`

HasMergedRepoIds returns a boolean if a field has been set.

### GetPendingBranchDeletes

`func (o *AutopilotStartedAutopilot) GetPendingBranchDeletes() []AutopilotStartedAutopilotPendingBranchDeletesInner`

GetPendingBranchDeletes returns the PendingBranchDeletes field if non-nil, zero value otherwise.

### GetPendingBranchDeletesOk

`func (o *AutopilotStartedAutopilot) GetPendingBranchDeletesOk() (*[]AutopilotStartedAutopilotPendingBranchDeletesInner, bool)`

GetPendingBranchDeletesOk returns a tuple with the PendingBranchDeletes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPendingBranchDeletes

`func (o *AutopilotStartedAutopilot) SetPendingBranchDeletes(v []AutopilotStartedAutopilotPendingBranchDeletesInner)`

SetPendingBranchDeletes sets PendingBranchDeletes field to given value.

### HasPendingBranchDeletes

`func (o *AutopilotStartedAutopilot) HasPendingBranchDeletes() bool`

HasPendingBranchDeletes returns a boolean if a field has been set.

### GetPrUrl

`func (o *AutopilotStartedAutopilot) GetPrUrl() string`

GetPrUrl returns the PrUrl field if non-nil, zero value otherwise.

### GetPrUrlOk

`func (o *AutopilotStartedAutopilot) GetPrUrlOk() (*string, bool)`

GetPrUrlOk returns a tuple with the PrUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrUrl

`func (o *AutopilotStartedAutopilot) SetPrUrl(v string)`

SetPrUrl sets PrUrl field to given value.


### SetPrUrlNil

`func (o *AutopilotStartedAutopilot) SetPrUrlNil(b bool)`

 SetPrUrlNil sets the value for PrUrl to be an explicit nil

### UnsetPrUrl
`func (o *AutopilotStartedAutopilot) UnsetPrUrl()`

UnsetPrUrl ensures that no value is present for PrUrl, not even an explicit nil
### GetRepoBranches

`func (o *AutopilotStartedAutopilot) GetRepoBranches() map[string]string`

GetRepoBranches returns the RepoBranches field if non-nil, zero value otherwise.

### GetRepoBranchesOk

`func (o *AutopilotStartedAutopilot) GetRepoBranchesOk() (*map[string]string, bool)`

GetRepoBranchesOk returns a tuple with the RepoBranches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoBranches

`func (o *AutopilotStartedAutopilot) SetRepoBranches(v map[string]string)`

SetRepoBranches sets RepoBranches field to given value.

### HasRepoBranches

`func (o *AutopilotStartedAutopilot) HasRepoBranches() bool`

HasRepoBranches returns a boolean if a field has been set.

### GetRepoPrUrls

`func (o *AutopilotStartedAutopilot) GetRepoPrUrls() map[string]string`

GetRepoPrUrls returns the RepoPrUrls field if non-nil, zero value otherwise.

### GetRepoPrUrlsOk

`func (o *AutopilotStartedAutopilot) GetRepoPrUrlsOk() (*map[string]string, bool)`

GetRepoPrUrlsOk returns a tuple with the RepoPrUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoPrUrls

`func (o *AutopilotStartedAutopilot) SetRepoPrUrls(v map[string]string)`

SetRepoPrUrls sets RepoPrUrls field to given value.

### HasRepoPrUrls

`func (o *AutopilotStartedAutopilot) HasRepoPrUrls() bool`

HasRepoPrUrls returns a boolean if a field has been set.

### GetRepoStates

`func (o *AutopilotStartedAutopilot) GetRepoStates() map[string]AutopilotStartedAutopilotRepoStatesValue`

GetRepoStates returns the RepoStates field if non-nil, zero value otherwise.

### GetRepoStatesOk

`func (o *AutopilotStartedAutopilot) GetRepoStatesOk() (*map[string]AutopilotStartedAutopilotRepoStatesValue, bool)`

GetRepoStatesOk returns a tuple with the RepoStates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoStates

`func (o *AutopilotStartedAutopilot) SetRepoStates(v map[string]AutopilotStartedAutopilotRepoStatesValue)`

SetRepoStates sets RepoStates field to given value.

### HasRepoStates

`func (o *AutopilotStartedAutopilot) HasRepoStates() bool`

HasRepoStates returns a boolean if a field has been set.

### GetScope

`func (o *AutopilotStartedAutopilot) GetScope() AutopilotStartedAutopilotScope`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *AutopilotStartedAutopilot) GetScopeOk() (*AutopilotStartedAutopilotScope, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *AutopilotStartedAutopilot) SetScope(v AutopilotStartedAutopilotScope)`

SetScope sets Scope field to given value.


### GetStartedAt

`func (o *AutopilotStartedAutopilot) GetStartedAt() string`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *AutopilotStartedAutopilot) GetStartedAtOk() (*string, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *AutopilotStartedAutopilot) SetStartedAt(v string)`

SetStartedAt sets StartedAt field to given value.


### GetStartedByUserId

`func (o *AutopilotStartedAutopilot) GetStartedByUserId() string`

GetStartedByUserId returns the StartedByUserId field if non-nil, zero value otherwise.

### GetStartedByUserIdOk

`func (o *AutopilotStartedAutopilot) GetStartedByUserIdOk() (*string, bool)`

GetStartedByUserIdOk returns a tuple with the StartedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedByUserId

`func (o *AutopilotStartedAutopilot) SetStartedByUserId(v string)`

SetStartedByUserId sets StartedByUserId field to given value.

### HasStartedByUserId

`func (o *AutopilotStartedAutopilot) HasStartedByUserId() bool`

HasStartedByUserId returns a boolean if a field has been set.

### SetStartedByUserIdNil

`func (o *AutopilotStartedAutopilot) SetStartedByUserIdNil(b bool)`

 SetStartedByUserIdNil sets the value for StartedByUserId to be an explicit nil

### UnsetStartedByUserId
`func (o *AutopilotStartedAutopilot) UnsetStartedByUserId()`

UnsetStartedByUserId ensures that no value is present for StartedByUserId, not even an explicit nil
### GetStatus

`func (o *AutopilotStartedAutopilot) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AutopilotStartedAutopilot) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AutopilotStartedAutopilot) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *AutopilotStartedAutopilot) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


