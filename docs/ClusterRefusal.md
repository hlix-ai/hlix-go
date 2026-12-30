# ClusterRefusal

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** |  |
**CurrentRevisionId** | Pointer to **NullableString** |  | [optional]
**Error** | **string** |  |
**Issues** | Pointer to [**[]ClusterCheckIssuesInner**](ClusterCheckIssuesInner.md) |  | [optional]
**ProjectIds** | Pointer to **[]string** |  | [optional]
**Projects** | Pointer to [**[]ClockifyWorkspacesResponseWorkspacesInner**](ClockifyWorkspacesResponseWorkspacesInner.md) |  | [optional]

## Methods

### NewClusterRefusal

`func NewClusterRefusal(code string, error_ string, ) *ClusterRefusal`

NewClusterRefusal instantiates a new ClusterRefusal object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterRefusalWithDefaults

`func NewClusterRefusalWithDefaults() *ClusterRefusal`

NewClusterRefusalWithDefaults instantiates a new ClusterRefusal object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCode

`func (o *ClusterRefusal) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ClusterRefusal) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ClusterRefusal) SetCode(v string)`

SetCode sets Code field to given value.


### GetCurrentRevisionId

`func (o *ClusterRefusal) GetCurrentRevisionId() string`

GetCurrentRevisionId returns the CurrentRevisionId field if non-nil, zero value otherwise.

### GetCurrentRevisionIdOk

`func (o *ClusterRefusal) GetCurrentRevisionIdOk() (*string, bool)`

GetCurrentRevisionIdOk returns a tuple with the CurrentRevisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentRevisionId

`func (o *ClusterRefusal) SetCurrentRevisionId(v string)`

SetCurrentRevisionId sets CurrentRevisionId field to given value.

### HasCurrentRevisionId

`func (o *ClusterRefusal) HasCurrentRevisionId() bool`

HasCurrentRevisionId returns a boolean if a field has been set.

### SetCurrentRevisionIdNil

`func (o *ClusterRefusal) SetCurrentRevisionIdNil(b bool)`

 SetCurrentRevisionIdNil sets the value for CurrentRevisionId to be an explicit nil

### UnsetCurrentRevisionId
`func (o *ClusterRefusal) UnsetCurrentRevisionId()`

UnsetCurrentRevisionId ensures that no value is present for CurrentRevisionId, not even an explicit nil
### GetError

`func (o *ClusterRefusal) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ClusterRefusal) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ClusterRefusal) SetError(v string)`

SetError sets Error field to given value.


### GetIssues

`func (o *ClusterRefusal) GetIssues() []ClusterCheckIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *ClusterRefusal) GetIssuesOk() (*[]ClusterCheckIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *ClusterRefusal) SetIssues(v []ClusterCheckIssuesInner)`

SetIssues sets Issues field to given value.

### HasIssues

`func (o *ClusterRefusal) HasIssues() bool`

HasIssues returns a boolean if a field has been set.

### GetProjectIds

`func (o *ClusterRefusal) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *ClusterRefusal) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *ClusterRefusal) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.

### HasProjectIds

`func (o *ClusterRefusal) HasProjectIds() bool`

HasProjectIds returns a boolean if a field has been set.

### GetProjects

`func (o *ClusterRefusal) GetProjects() []ClockifyWorkspacesResponseWorkspacesInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ClusterRefusal) GetProjectsOk() (*[]ClockifyWorkspacesResponseWorkspacesInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ClusterRefusal) SetProjects(v []ClockifyWorkspacesResponseWorkspacesInner)`

SetProjects sets Projects field to given value.

### HasProjects

`func (o *ClusterRefusal) HasProjects() bool`

HasProjects returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


