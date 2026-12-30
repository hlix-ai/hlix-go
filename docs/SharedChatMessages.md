# SharedChatMessages

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Messages** | [**[]SharedChatMessagesMessagesInner**](SharedChatMessagesMessagesInner.md) |  |
**Next** | **NullableInt32** |  |
**People** | [**[]SharedChatMessagesPeopleInner**](SharedChatMessagesPeopleInner.md) |  |

## Methods

### NewSharedChatMessages

`func NewSharedChatMessages(messages []SharedChatMessagesMessagesInner, next NullableInt32, people []SharedChatMessagesPeopleInner, ) *SharedChatMessages`

NewSharedChatMessages instantiates a new SharedChatMessages object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewSharedChatMessagesWithDefaults

`func NewSharedChatMessagesWithDefaults() *SharedChatMessages`

NewSharedChatMessagesWithDefaults instantiates a new SharedChatMessages object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetMessages

`func (o *SharedChatMessages) GetMessages() []SharedChatMessagesMessagesInner`

GetMessages returns the Messages field if non-nil, zero value otherwise.

### GetMessagesOk

`func (o *SharedChatMessages) GetMessagesOk() (*[]SharedChatMessagesMessagesInner, bool)`

GetMessagesOk returns a tuple with the Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessages

`func (o *SharedChatMessages) SetMessages(v []SharedChatMessagesMessagesInner)`

SetMessages sets Messages field to given value.


### GetNext

`func (o *SharedChatMessages) GetNext() int32`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *SharedChatMessages) GetNextOk() (*int32, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *SharedChatMessages) SetNext(v int32)`

SetNext sets Next field to given value.


### SetNextNil

`func (o *SharedChatMessages) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *SharedChatMessages) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil
### GetPeople

`func (o *SharedChatMessages) GetPeople() []SharedChatMessagesPeopleInner`

GetPeople returns the People field if non-nil, zero value otherwise.

### GetPeopleOk

`func (o *SharedChatMessages) GetPeopleOk() (*[]SharedChatMessagesPeopleInner, bool)`

GetPeopleOk returns a tuple with the People field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeople

`func (o *SharedChatMessages) SetPeople(v []SharedChatMessagesPeopleInner)`

SetPeople sets People field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


