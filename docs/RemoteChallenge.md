# RemoteChallenge

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Challenge** | **string** |  |
**Nonce** | **string** |  |
**ServerKey** | **string** |  |

## Methods

### NewRemoteChallenge

`func NewRemoteChallenge(challenge string, nonce string, serverKey string, ) *RemoteChallenge`

NewRemoteChallenge instantiates a new RemoteChallenge object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewRemoteChallengeWithDefaults

`func NewRemoteChallengeWithDefaults() *RemoteChallenge`

NewRemoteChallengeWithDefaults instantiates a new RemoteChallenge object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChallenge

`func (o *RemoteChallenge) GetChallenge() string`

GetChallenge returns the Challenge field if non-nil, zero value otherwise.

### GetChallengeOk

`func (o *RemoteChallenge) GetChallengeOk() (*string, bool)`

GetChallengeOk returns a tuple with the Challenge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChallenge

`func (o *RemoteChallenge) SetChallenge(v string)`

SetChallenge sets Challenge field to given value.


### GetNonce

`func (o *RemoteChallenge) GetNonce() string`

GetNonce returns the Nonce field if non-nil, zero value otherwise.

### GetNonceOk

`func (o *RemoteChallenge) GetNonceOk() (*string, bool)`

GetNonceOk returns a tuple with the Nonce field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNonce

`func (o *RemoteChallenge) SetNonce(v string)`

SetNonce sets Nonce field to given value.


### GetServerKey

`func (o *RemoteChallenge) GetServerKey() string`

GetServerKey returns the ServerKey field if non-nil, zero value otherwise.

### GetServerKeyOk

`func (o *RemoteChallenge) GetServerKeyOk() (*string, bool)`

GetServerKeyOk returns a tuple with the ServerKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerKey

`func (o *RemoteChallenge) SetServerKey(v string)`

SetServerKey sets ServerKey field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


