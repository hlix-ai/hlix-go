# ClientRequestListRequestsInnerLastMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**At** | **NullableString** |  |
**AuthorUserId** | **NullableString** |  |
**Role** | **string** | An assistant message comes from Hlix Autopilot. A user message names its author in authorUserId. |
**Text** | **string** | The message on one line, cut to its first 200 characters |

## Methods

### NewClientRequestListRequestsInnerLastMessage

`func NewClientRequestListRequestsInnerLastMessage(at NullableString, authorUserId NullableString, role string, text string, ) *ClientRequestListRequestsInnerLastMessage`

NewClientRequestListRequestsInnerLastMessage instantiates a new ClientRequestListRequestsInnerLastMessage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientRequestListRequestsInnerLastMessageWithDefaults

`func NewClientRequestListRequestsInnerLastMessageWithDefaults() *ClientRequestListRequestsInnerLastMessage`

NewClientRequestListRequestsInnerLastMessageWithDefaults instantiates a new ClientRequestListRequestsInnerLastMessage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAt

`func (o *ClientRequestListRequestsInnerLastMessage) GetAt() string`

GetAt returns the At field if non-nil, zero value otherwise.

### GetAtOk

`func (o *ClientRequestListRequestsInnerLastMessage) GetAtOk() (*string, bool)`

GetAtOk returns a tuple with the At field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAt

`func (o *ClientRequestListRequestsInnerLastMessage) SetAt(v string)`

SetAt sets At field to given value.


### SetAtNil

`func (o *ClientRequestListRequestsInnerLastMessage) SetAtNil(b bool)`

 SetAtNil sets the value for At to be an explicit nil

### UnsetAt
`func (o *ClientRequestListRequestsInnerLastMessage) UnsetAt()`

UnsetAt ensures that no value is present for At, not even an explicit nil
### GetAuthorUserId

`func (o *ClientRequestListRequestsInnerLastMessage) GetAuthorUserId() string`

GetAuthorUserId returns the AuthorUserId field if non-nil, zero value otherwise.

### GetAuthorUserIdOk

`func (o *ClientRequestListRequestsInnerLastMessage) GetAuthorUserIdOk() (*string, bool)`

GetAuthorUserIdOk returns a tuple with the AuthorUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorUserId

`func (o *ClientRequestListRequestsInnerLastMessage) SetAuthorUserId(v string)`

SetAuthorUserId sets AuthorUserId field to given value.


### SetAuthorUserIdNil

`func (o *ClientRequestListRequestsInnerLastMessage) SetAuthorUserIdNil(b bool)`

 SetAuthorUserIdNil sets the value for AuthorUserId to be an explicit nil

### UnsetAuthorUserId
`func (o *ClientRequestListRequestsInnerLastMessage) UnsetAuthorUserId()`

UnsetAuthorUserId ensures that no value is present for AuthorUserId, not even an explicit nil
### GetRole

`func (o *ClientRequestListRequestsInnerLastMessage) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *ClientRequestListRequestsInnerLastMessage) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *ClientRequestListRequestsInnerLastMessage) SetRole(v string)`

SetRole sets Role field to given value.


### GetText

`func (o *ClientRequestListRequestsInnerLastMessage) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *ClientRequestListRequestsInnerLastMessage) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *ClientRequestListRequestsInnerLastMessage) SetText(v string)`

SetText sets Text field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


