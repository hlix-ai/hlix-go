# WorkspacePortal

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgencyName** | **string** |  |
**AgencySlug** | **string** |  |
**CanCreateProjects** | **bool** |  |
**ClientReports** | [**WorkspacePortalClientReports**](WorkspacePortalClientReports.md) |  |
**Href** | **string** |  |
**InvitedAt** | **NullableString** | When the agency invited this person, for an invitation not opened yet (entering the portal accepts it); null once they are in |
**Logo** | **NullableString** |  |
**OrganizationId** | **string** |  |
**Role** | **string** |  |

## Methods

### NewWorkspacePortal

`func NewWorkspacePortal(agencyName string, agencySlug string, canCreateProjects bool, clientReports WorkspacePortalClientReports, href string, invitedAt NullableString, logo NullableString, organizationId string, role string, ) *WorkspacePortal`

NewWorkspacePortal instantiates a new WorkspacePortal object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWorkspacePortalWithDefaults

`func NewWorkspacePortalWithDefaults() *WorkspacePortal`

NewWorkspacePortalWithDefaults instantiates a new WorkspacePortal object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgencyName

`func (o *WorkspacePortal) GetAgencyName() string`

GetAgencyName returns the AgencyName field if non-nil, zero value otherwise.

### GetAgencyNameOk

`func (o *WorkspacePortal) GetAgencyNameOk() (*string, bool)`

GetAgencyNameOk returns a tuple with the AgencyName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgencyName

`func (o *WorkspacePortal) SetAgencyName(v string)`

SetAgencyName sets AgencyName field to given value.


### GetAgencySlug

`func (o *WorkspacePortal) GetAgencySlug() string`

GetAgencySlug returns the AgencySlug field if non-nil, zero value otherwise.

### GetAgencySlugOk

`func (o *WorkspacePortal) GetAgencySlugOk() (*string, bool)`

GetAgencySlugOk returns a tuple with the AgencySlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgencySlug

`func (o *WorkspacePortal) SetAgencySlug(v string)`

SetAgencySlug sets AgencySlug field to given value.


### GetCanCreateProjects

`func (o *WorkspacePortal) GetCanCreateProjects() bool`

GetCanCreateProjects returns the CanCreateProjects field if non-nil, zero value otherwise.

### GetCanCreateProjectsOk

`func (o *WorkspacePortal) GetCanCreateProjectsOk() (*bool, bool)`

GetCanCreateProjectsOk returns a tuple with the CanCreateProjects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanCreateProjects

`func (o *WorkspacePortal) SetCanCreateProjects(v bool)`

SetCanCreateProjects sets CanCreateProjects field to given value.


### GetClientReports

`func (o *WorkspacePortal) GetClientReports() WorkspacePortalClientReports`

GetClientReports returns the ClientReports field if non-nil, zero value otherwise.

### GetClientReportsOk

`func (o *WorkspacePortal) GetClientReportsOk() (*WorkspacePortalClientReports, bool)`

GetClientReportsOk returns a tuple with the ClientReports field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientReports

`func (o *WorkspacePortal) SetClientReports(v WorkspacePortalClientReports)`

SetClientReports sets ClientReports field to given value.


### GetHref

`func (o *WorkspacePortal) GetHref() string`

GetHref returns the Href field if non-nil, zero value otherwise.

### GetHrefOk

`func (o *WorkspacePortal) GetHrefOk() (*string, bool)`

GetHrefOk returns a tuple with the Href field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHref

`func (o *WorkspacePortal) SetHref(v string)`

SetHref sets Href field to given value.


### GetInvitedAt

`func (o *WorkspacePortal) GetInvitedAt() string`

GetInvitedAt returns the InvitedAt field if non-nil, zero value otherwise.

### GetInvitedAtOk

`func (o *WorkspacePortal) GetInvitedAtOk() (*string, bool)`

GetInvitedAtOk returns a tuple with the InvitedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvitedAt

`func (o *WorkspacePortal) SetInvitedAt(v string)`

SetInvitedAt sets InvitedAt field to given value.


### SetInvitedAtNil

`func (o *WorkspacePortal) SetInvitedAtNil(b bool)`

 SetInvitedAtNil sets the value for InvitedAt to be an explicit nil

### UnsetInvitedAt
`func (o *WorkspacePortal) UnsetInvitedAt()`

UnsetInvitedAt ensures that no value is present for InvitedAt, not even an explicit nil
### GetLogo

`func (o *WorkspacePortal) GetLogo() string`

GetLogo returns the Logo field if non-nil, zero value otherwise.

### GetLogoOk

`func (o *WorkspacePortal) GetLogoOk() (*string, bool)`

GetLogoOk returns a tuple with the Logo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogo

`func (o *WorkspacePortal) SetLogo(v string)`

SetLogo sets Logo field to given value.


### SetLogoNil

`func (o *WorkspacePortal) SetLogoNil(b bool)`

 SetLogoNil sets the value for Logo to be an explicit nil

### UnsetLogo
`func (o *WorkspacePortal) UnsetLogo()`

UnsetLogo ensures that no value is present for Logo, not even an explicit nil
### GetOrganizationId

`func (o *WorkspacePortal) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *WorkspacePortal) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *WorkspacePortal) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetRole

`func (o *WorkspacePortal) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *WorkspacePortal) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *WorkspacePortal) SetRole(v string)`

SetRole sets Role field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


