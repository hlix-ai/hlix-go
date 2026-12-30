# RemoteConnect

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BrowsersOff** | Pointer to **bool** |  | [optional]
**Path** | **string** |  |
**Token** | **string** |  |

## Methods

### NewRemoteConnect

`func NewRemoteConnect(path string, token string, ) *RemoteConnect`

NewRemoteConnect instantiates a new RemoteConnect object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewRemoteConnectWithDefaults

`func NewRemoteConnectWithDefaults() *RemoteConnect`

NewRemoteConnectWithDefaults instantiates a new RemoteConnect object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBrowsersOff

`func (o *RemoteConnect) GetBrowsersOff() bool`

GetBrowsersOff returns the BrowsersOff field if non-nil, zero value otherwise.

### GetBrowsersOffOk

`func (o *RemoteConnect) GetBrowsersOffOk() (*bool, bool)`

GetBrowsersOffOk returns a tuple with the BrowsersOff field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrowsersOff

`func (o *RemoteConnect) SetBrowsersOff(v bool)`

SetBrowsersOff sets BrowsersOff field to given value.

### HasBrowsersOff

`func (o *RemoteConnect) HasBrowsersOff() bool`

HasBrowsersOff returns a boolean if a field has been set.

### GetPath

`func (o *RemoteConnect) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *RemoteConnect) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *RemoteConnect) SetPath(v string)`

SetPath sets Path field to given value.


### GetToken

`func (o *RemoteConnect) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *RemoteConnect) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *RemoteConnect) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


