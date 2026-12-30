# ProjectMembersList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Members** | [**[]ProjectMembersListMembersInner**](ProjectMembersListMembersInner.md) |  |
**Visibility** | **string** |  |

## Methods

### NewProjectMembersList

`func NewProjectMembersList(members []ProjectMembersListMembersInner, visibility string, ) *ProjectMembersList`

NewProjectMembersList instantiates a new ProjectMembersList object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectMembersListWithDefaults

`func NewProjectMembersListWithDefaults() *ProjectMembersList`

NewProjectMembersListWithDefaults instantiates a new ProjectMembersList object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetMembers

`func (o *ProjectMembersList) GetMembers() []ProjectMembersListMembersInner`

GetMembers returns the Members field if non-nil, zero value otherwise.

### GetMembersOk

`func (o *ProjectMembersList) GetMembersOk() (*[]ProjectMembersListMembersInner, bool)`

GetMembersOk returns a tuple with the Members field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMembers

`func (o *ProjectMembersList) SetMembers(v []ProjectMembersListMembersInner)`

SetMembers sets Members field to given value.


### GetVisibility

`func (o *ProjectMembersList) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *ProjectMembersList) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *ProjectMembersList) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


