# ChatRefusal

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | The stable reason: one of &#x60;view_only&#x60;, &#x60;not_allowed&#x60;, &#x60;not_found&#x60;, &#x60;request_closed&#x60;, &#x60;approval_void&#x60;, &#x60;plan_changed&#x60;, &#x60;crossed&#x60;, &#x60;attachment&#x60;, &#x60;empty&#x60;, &#x60;sample&#x60;, &#x60;local_cycle&#x60;, &#x60;try_again&#x60;, &#x60;running&#x60;, &#x60;already_answered&#x60;, else the code of the HTTP status (see &#x60;ApiError.code&#x60;). |
**Error** | **string** |  |

## Methods

### NewChatRefusal

`func NewChatRefusal(code string, error_ string, ) *ChatRefusal`

NewChatRefusal instantiates a new ChatRefusal object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewChatRefusalWithDefaults

`func NewChatRefusalWithDefaults() *ChatRefusal`

NewChatRefusalWithDefaults instantiates a new ChatRefusal object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCode

`func (o *ChatRefusal) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ChatRefusal) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ChatRefusal) SetCode(v string)`

SetCode sets Code field to given value.


### GetError

`func (o *ChatRefusal) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ChatRefusal) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ChatRefusal) SetError(v string)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


