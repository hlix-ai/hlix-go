# WorkspacePortalInvitationResent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CanCreateProjects** | **NullableBool** |  |
**ClientAccountId** | **NullableString** |  |
**Email** | **string** |  |
**EmailSent** | **bool** |  |
**ExpiresAt** | **string** |  |
**Href** | **string** |  |
**Id** | **string** |  |
**InvitedAt** | **string** |  |
**InvitedByName** | **NullableString** |  |
**ProjectGrants** | [**[]CustomerAccessRemovedGrantsInner**](CustomerAccessRemovedGrantsInner.md) |  |
**Status** | **string** |  |

## Methods

### NewWorkspacePortalInvitationResent

`func NewWorkspacePortalInvitationResent(canCreateProjects NullableBool, clientAccountId NullableString, email string, emailSent bool, expiresAt string, href string, id string, invitedAt string, invitedByName NullableString, projectGrants []CustomerAccessRemovedGrantsInner, status string, ) *WorkspacePortalInvitationResent`

NewWorkspacePortalInvitationResent instantiates a new WorkspacePortalInvitationResent object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWorkspacePortalInvitationResentWithDefaults

`func NewWorkspacePortalInvitationResentWithDefaults() *WorkspacePortalInvitationResent`

NewWorkspacePortalInvitationResentWithDefaults instantiates a new WorkspacePortalInvitationResent object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCanCreateProjects

`func (o *WorkspacePortalInvitationResent) GetCanCreateProjects() bool`

GetCanCreateProjects returns the CanCreateProjects field if non-nil, zero value otherwise.

### GetCanCreateProjectsOk

`func (o *WorkspacePortalInvitationResent) GetCanCreateProjectsOk() (*bool, bool)`

GetCanCreateProjectsOk returns a tuple with the CanCreateProjects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanCreateProjects

`func (o *WorkspacePortalInvitationResent) SetCanCreateProjects(v bool)`

SetCanCreateProjects sets CanCreateProjects field to given value.


### SetCanCreateProjectsNil

`func (o *WorkspacePortalInvitationResent) SetCanCreateProjectsNil(b bool)`

 SetCanCreateProjectsNil sets the value for CanCreateProjects to be an explicit nil

### UnsetCanCreateProjects
`func (o *WorkspacePortalInvitationResent) UnsetCanCreateProjects()`

UnsetCanCreateProjects ensures that no value is present for CanCreateProjects, not even an explicit nil
### GetClientAccountId

`func (o *WorkspacePortalInvitationResent) GetClientAccountId() string`

GetClientAccountId returns the ClientAccountId field if non-nil, zero value otherwise.

### GetClientAccountIdOk

`func (o *WorkspacePortalInvitationResent) GetClientAccountIdOk() (*string, bool)`

GetClientAccountIdOk returns a tuple with the ClientAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientAccountId

`func (o *WorkspacePortalInvitationResent) SetClientAccountId(v string)`

SetClientAccountId sets ClientAccountId field to given value.


### SetClientAccountIdNil

`func (o *WorkspacePortalInvitationResent) SetClientAccountIdNil(b bool)`

 SetClientAccountIdNil sets the value for ClientAccountId to be an explicit nil

### UnsetClientAccountId
`func (o *WorkspacePortalInvitationResent) UnsetClientAccountId()`

UnsetClientAccountId ensures that no value is present for ClientAccountId, not even an explicit nil
### GetEmail

`func (o *WorkspacePortalInvitationResent) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *WorkspacePortalInvitationResent) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *WorkspacePortalInvitationResent) SetEmail(v string)`

SetEmail sets Email field to given value.


### GetEmailSent

`func (o *WorkspacePortalInvitationResent) GetEmailSent() bool`

GetEmailSent returns the EmailSent field if non-nil, zero value otherwise.

### GetEmailSentOk

`func (o *WorkspacePortalInvitationResent) GetEmailSentOk() (*bool, bool)`

GetEmailSentOk returns a tuple with the EmailSent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailSent

`func (o *WorkspacePortalInvitationResent) SetEmailSent(v bool)`

SetEmailSent sets EmailSent field to given value.


### GetExpiresAt

`func (o *WorkspacePortalInvitationResent) GetExpiresAt() string`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *WorkspacePortalInvitationResent) GetExpiresAtOk() (*string, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *WorkspacePortalInvitationResent) SetExpiresAt(v string)`

SetExpiresAt sets ExpiresAt field to given value.


### GetHref

`func (o *WorkspacePortalInvitationResent) GetHref() string`

GetHref returns the Href field if non-nil, zero value otherwise.

### GetHrefOk

`func (o *WorkspacePortalInvitationResent) GetHrefOk() (*string, bool)`

GetHrefOk returns a tuple with the Href field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHref

`func (o *WorkspacePortalInvitationResent) SetHref(v string)`

SetHref sets Href field to given value.


### GetId

`func (o *WorkspacePortalInvitationResent) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WorkspacePortalInvitationResent) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WorkspacePortalInvitationResent) SetId(v string)`

SetId sets Id field to given value.


### GetInvitedAt

`func (o *WorkspacePortalInvitationResent) GetInvitedAt() string`

GetInvitedAt returns the InvitedAt field if non-nil, zero value otherwise.

### GetInvitedAtOk

`func (o *WorkspacePortalInvitationResent) GetInvitedAtOk() (*string, bool)`

GetInvitedAtOk returns a tuple with the InvitedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvitedAt

`func (o *WorkspacePortalInvitationResent) SetInvitedAt(v string)`

SetInvitedAt sets InvitedAt field to given value.


### GetInvitedByName

`func (o *WorkspacePortalInvitationResent) GetInvitedByName() string`

GetInvitedByName returns the InvitedByName field if non-nil, zero value otherwise.

### GetInvitedByNameOk

`func (o *WorkspacePortalInvitationResent) GetInvitedByNameOk() (*string, bool)`

GetInvitedByNameOk returns a tuple with the InvitedByName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvitedByName

`func (o *WorkspacePortalInvitationResent) SetInvitedByName(v string)`

SetInvitedByName sets InvitedByName field to given value.


### SetInvitedByNameNil

`func (o *WorkspacePortalInvitationResent) SetInvitedByNameNil(b bool)`

 SetInvitedByNameNil sets the value for InvitedByName to be an explicit nil

### UnsetInvitedByName
`func (o *WorkspacePortalInvitationResent) UnsetInvitedByName()`

UnsetInvitedByName ensures that no value is present for InvitedByName, not even an explicit nil
### GetProjectGrants

`func (o *WorkspacePortalInvitationResent) GetProjectGrants() []CustomerAccessRemovedGrantsInner`

GetProjectGrants returns the ProjectGrants field if non-nil, zero value otherwise.

### GetProjectGrantsOk

`func (o *WorkspacePortalInvitationResent) GetProjectGrantsOk() (*[]CustomerAccessRemovedGrantsInner, bool)`

GetProjectGrantsOk returns a tuple with the ProjectGrants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectGrants

`func (o *WorkspacePortalInvitationResent) SetProjectGrants(v []CustomerAccessRemovedGrantsInner)`

SetProjectGrants sets ProjectGrants field to given value.


### GetStatus

`func (o *WorkspacePortalInvitationResent) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *WorkspacePortalInvitationResent) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *WorkspacePortalInvitationResent) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


