# PosthogConnected

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Connection** | [**PosthogConnectedConnection**](PosthogConnectedConnection.md) |  |
**Secret** | **string** |  |

## Methods

### NewPosthogConnected

`func NewPosthogConnected(connection PosthogConnectedConnection, secret string, ) *PosthogConnected`

NewPosthogConnected instantiates a new PosthogConnected object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPosthogConnectedWithDefaults

`func NewPosthogConnectedWithDefaults() *PosthogConnected`

NewPosthogConnectedWithDefaults instantiates a new PosthogConnected object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetConnection

`func (o *PosthogConnected) GetConnection() PosthogConnectedConnection`

GetConnection returns the Connection field if non-nil, zero value otherwise.

### GetConnectionOk

`func (o *PosthogConnected) GetConnectionOk() (*PosthogConnectedConnection, bool)`

GetConnectionOk returns a tuple with the Connection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnection

`func (o *PosthogConnected) SetConnection(v PosthogConnectedConnection)`

SetConnection sets Connection field to given value.


### GetSecret

`func (o *PosthogConnected) GetSecret() string`

GetSecret returns the Secret field if non-nil, zero value otherwise.

### GetSecretOk

`func (o *PosthogConnected) GetSecretOk() (*string, bool)`

GetSecretOk returns a tuple with the Secret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecret

`func (o *PosthogConnected) SetSecret(v string)`

SetSecret sets Secret field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


