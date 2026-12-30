# CreateInviteLink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Expiry** | Pointer to **string** |  | [optional] [default to "7d"]
**Role** | **string** |  |

## Methods

### NewCreateInviteLink

`func NewCreateInviteLink(role string, ) *CreateInviteLink`

NewCreateInviteLink instantiates a new CreateInviteLink object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCreateInviteLinkWithDefaults

`func NewCreateInviteLinkWithDefaults() *CreateInviteLink`

NewCreateInviteLinkWithDefaults instantiates a new CreateInviteLink object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetExpiry

`func (o *CreateInviteLink) GetExpiry() string`

GetExpiry returns the Expiry field if non-nil, zero value otherwise.

### GetExpiryOk

`func (o *CreateInviteLink) GetExpiryOk() (*string, bool)`

GetExpiryOk returns a tuple with the Expiry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiry

`func (o *CreateInviteLink) SetExpiry(v string)`

SetExpiry sets Expiry field to given value.

### HasExpiry

`func (o *CreateInviteLink) HasExpiry() bool`

HasExpiry returns a boolean if a field has been set.

### GetRole

`func (o *CreateInviteLink) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *CreateInviteLink) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *CreateInviteLink) SetRole(v string)`

SetRole sets Role field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


