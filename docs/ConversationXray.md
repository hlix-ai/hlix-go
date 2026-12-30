# ConversationXray

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Blocks** | [**[]ConversationXrayBlocksInner**](ConversationXrayBlocksInner.md) |  |
**Next** | **NullableInt32** |  |

## Methods

### NewConversationXray

`func NewConversationXray(blocks []ConversationXrayBlocksInner, next NullableInt32, ) *ConversationXray`

NewConversationXray instantiates a new ConversationXray object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConversationXrayWithDefaults

`func NewConversationXrayWithDefaults() *ConversationXray`

NewConversationXrayWithDefaults instantiates a new ConversationXray object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBlocks

`func (o *ConversationXray) GetBlocks() []ConversationXrayBlocksInner`

GetBlocks returns the Blocks field if non-nil, zero value otherwise.

### GetBlocksOk

`func (o *ConversationXray) GetBlocksOk() (*[]ConversationXrayBlocksInner, bool)`

GetBlocksOk returns a tuple with the Blocks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlocks

`func (o *ConversationXray) SetBlocks(v []ConversationXrayBlocksInner)`

SetBlocks sets Blocks field to given value.


### GetNext

`func (o *ConversationXray) GetNext() int32`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *ConversationXray) GetNextOk() (*int32, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *ConversationXray) SetNext(v int32)`

SetNext sets Next field to given value.


### SetNextNil

`func (o *ConversationXray) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *ConversationXray) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


