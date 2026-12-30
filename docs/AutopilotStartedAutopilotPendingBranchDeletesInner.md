# AutopilotStartedAutopilotPendingBranchDeletesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Attempts** | **int32** |  |
**Branch** | **string** |  |
**CloneUrl** | Pointer to **NullableString** |  | [optional]
**FailedAt** | **string** |  |
**LastError** | **string** |  |
**Name** | Pointer to **string** |  | [optional]
**Owner** | Pointer to **string** |  | [optional]
**RepoId** | **string** |  |

## Methods

### NewAutopilotStartedAutopilotPendingBranchDeletesInner

`func NewAutopilotStartedAutopilotPendingBranchDeletesInner(attempts int32, branch string, failedAt string, lastError string, repoId string, ) *AutopilotStartedAutopilotPendingBranchDeletesInner`

NewAutopilotStartedAutopilotPendingBranchDeletesInner instantiates a new AutopilotStartedAutopilotPendingBranchDeletesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutopilotStartedAutopilotPendingBranchDeletesInnerWithDefaults

`func NewAutopilotStartedAutopilotPendingBranchDeletesInnerWithDefaults() *AutopilotStartedAutopilotPendingBranchDeletesInner`

NewAutopilotStartedAutopilotPendingBranchDeletesInnerWithDefaults instantiates a new AutopilotStartedAutopilotPendingBranchDeletesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAttempts

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetAttempts() int32`

GetAttempts returns the Attempts field if non-nil, zero value otherwise.

### GetAttemptsOk

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetAttemptsOk() (*int32, bool)`

GetAttemptsOk returns a tuple with the Attempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttempts

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetAttempts(v int32)`

SetAttempts sets Attempts field to given value.


### GetBranch

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetBranch(v string)`

SetBranch sets Branch field to given value.


### GetCloneUrl

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetCloneUrl() string`

GetCloneUrl returns the CloneUrl field if non-nil, zero value otherwise.

### GetCloneUrlOk

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetCloneUrlOk() (*string, bool)`

GetCloneUrlOk returns a tuple with the CloneUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloneUrl

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetCloneUrl(v string)`

SetCloneUrl sets CloneUrl field to given value.

### HasCloneUrl

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) HasCloneUrl() bool`

HasCloneUrl returns a boolean if a field has been set.

### SetCloneUrlNil

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetCloneUrlNil(b bool)`

 SetCloneUrlNil sets the value for CloneUrl to be an explicit nil

### UnsetCloneUrl
`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) UnsetCloneUrl()`

UnsetCloneUrl ensures that no value is present for CloneUrl, not even an explicit nil
### GetFailedAt

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetFailedAt() string`

GetFailedAt returns the FailedAt field if non-nil, zero value otherwise.

### GetFailedAtOk

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetFailedAtOk() (*string, bool)`

GetFailedAtOk returns a tuple with the FailedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedAt

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetFailedAt(v string)`

SetFailedAt sets FailedAt field to given value.


### GetLastError

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetLastError() string`

GetLastError returns the LastError field if non-nil, zero value otherwise.

### GetLastErrorOk

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetLastErrorOk() (*string, bool)`

GetLastErrorOk returns a tuple with the LastError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastError

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetLastError(v string)`

SetLastError sets LastError field to given value.


### GetName

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetOwner

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetOwner(v string)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### GetRepoId

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *AutopilotStartedAutopilotPendingBranchDeletesInner) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


