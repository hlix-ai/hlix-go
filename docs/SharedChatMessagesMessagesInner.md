# SharedChatMessagesMessagesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthorUserId** | Pointer to **string** |  | [optional]
**CreatedAt** | Pointer to **float32** |  | [optional]
**Guest** | Pointer to [**ConversationMessagesMessagesInnerGuest**](ConversationMessagesMessagesInnerGuest.md) |  | [optional]
**Id** | **string** |  |
**Role** | **string** |  |
**Text** | **string** |  |

## Methods

### NewSharedChatMessagesMessagesInner

`func NewSharedChatMessagesMessagesInner(id string, role string, text string, ) *SharedChatMessagesMessagesInner`

NewSharedChatMessagesMessagesInner instantiates a new SharedChatMessagesMessagesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewSharedChatMessagesMessagesInnerWithDefaults

`func NewSharedChatMessagesMessagesInnerWithDefaults() *SharedChatMessagesMessagesInner`

NewSharedChatMessagesMessagesInnerWithDefaults instantiates a new SharedChatMessagesMessagesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAuthorUserId

`func (o *SharedChatMessagesMessagesInner) GetAuthorUserId() string`

GetAuthorUserId returns the AuthorUserId field if non-nil, zero value otherwise.

### GetAuthorUserIdOk

`func (o *SharedChatMessagesMessagesInner) GetAuthorUserIdOk() (*string, bool)`

GetAuthorUserIdOk returns a tuple with the AuthorUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorUserId

`func (o *SharedChatMessagesMessagesInner) SetAuthorUserId(v string)`

SetAuthorUserId sets AuthorUserId field to given value.

### HasAuthorUserId

`func (o *SharedChatMessagesMessagesInner) HasAuthorUserId() bool`

HasAuthorUserId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *SharedChatMessagesMessagesInner) GetCreatedAt() float32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *SharedChatMessagesMessagesInner) GetCreatedAtOk() (*float32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *SharedChatMessagesMessagesInner) SetCreatedAt(v float32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *SharedChatMessagesMessagesInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetGuest

`func (o *SharedChatMessagesMessagesInner) GetGuest() ConversationMessagesMessagesInnerGuest`

GetGuest returns the Guest field if non-nil, zero value otherwise.

### GetGuestOk

`func (o *SharedChatMessagesMessagesInner) GetGuestOk() (*ConversationMessagesMessagesInnerGuest, bool)`

GetGuestOk returns a tuple with the Guest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGuest

`func (o *SharedChatMessagesMessagesInner) SetGuest(v ConversationMessagesMessagesInnerGuest)`

SetGuest sets Guest field to given value.

### HasGuest

`func (o *SharedChatMessagesMessagesInner) HasGuest() bool`

HasGuest returns a boolean if a field has been set.

### GetId

`func (o *SharedChatMessagesMessagesInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SharedChatMessagesMessagesInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SharedChatMessagesMessagesInner) SetId(v string)`

SetId sets Id field to given value.


### GetRole

`func (o *SharedChatMessagesMessagesInner) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *SharedChatMessagesMessagesInner) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *SharedChatMessagesMessagesInner) SetRole(v string)`

SetRole sets Role field to given value.


### GetText

`func (o *SharedChatMessagesMessagesInner) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *SharedChatMessagesMessagesInner) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *SharedChatMessagesMessagesInner) SetText(v string)`

SetText sets Text field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


