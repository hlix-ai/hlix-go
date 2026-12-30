# ConnectCardState

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mine** | **bool** |  |
**ServerId** | Pointer to **string** |  | [optional]
**State** | **NullableString** |  |

## Methods

### NewConnectCardState

`func NewConnectCardState(mine bool, state NullableString, ) *ConnectCardState`

NewConnectCardState instantiates a new ConnectCardState object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewConnectCardStateWithDefaults

`func NewConnectCardStateWithDefaults() *ConnectCardState`

NewConnectCardStateWithDefaults instantiates a new ConnectCardState object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetMine

`func (o *ConnectCardState) GetMine() bool`

GetMine returns the Mine field if non-nil, zero value otherwise.

### GetMineOk

`func (o *ConnectCardState) GetMineOk() (*bool, bool)`

GetMineOk returns a tuple with the Mine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMine

`func (o *ConnectCardState) SetMine(v bool)`

SetMine sets Mine field to given value.


### GetServerId

`func (o *ConnectCardState) GetServerId() string`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *ConnectCardState) GetServerIdOk() (*string, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *ConnectCardState) SetServerId(v string)`

SetServerId sets ServerId field to given value.

### HasServerId

`func (o *ConnectCardState) HasServerId() bool`

HasServerId returns a boolean if a field has been set.

### GetState

`func (o *ConnectCardState) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ConnectCardState) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ConnectCardState) SetState(v string)`

SetState sets State field to given value.


### SetStateNil

`func (o *ConnectCardState) SetStateNil(b bool)`

 SetStateNil sets the value for State to be an explicit nil

### UnsetState
`func (o *ConnectCardState) UnsetState()`

UnsetState ensures that no value is present for State, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


