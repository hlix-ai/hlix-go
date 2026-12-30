# RegisterRemoteDevice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  |
**PublicKey** | **string** |  |
**Relink** | Pointer to [**RegisterRemoteDeviceRelink**](RegisterRemoteDeviceRelink.md) |  | [optional]
**System** | Pointer to **string** |  | [optional]

## Methods

### NewRegisterRemoteDevice

`func NewRegisterRemoteDevice(name string, publicKey string, ) *RegisterRemoteDevice`

NewRegisterRemoteDevice instantiates a new RegisterRemoteDevice object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewRegisterRemoteDeviceWithDefaults

`func NewRegisterRemoteDeviceWithDefaults() *RegisterRemoteDevice`

NewRegisterRemoteDeviceWithDefaults instantiates a new RegisterRemoteDevice object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetName

`func (o *RegisterRemoteDevice) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *RegisterRemoteDevice) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *RegisterRemoteDevice) SetName(v string)`

SetName sets Name field to given value.


### GetPublicKey

`func (o *RegisterRemoteDevice) GetPublicKey() string`

GetPublicKey returns the PublicKey field if non-nil, zero value otherwise.

### GetPublicKeyOk

`func (o *RegisterRemoteDevice) GetPublicKeyOk() (*string, bool)`

GetPublicKeyOk returns a tuple with the PublicKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublicKey

`func (o *RegisterRemoteDevice) SetPublicKey(v string)`

SetPublicKey sets PublicKey field to given value.


### GetRelink

`func (o *RegisterRemoteDevice) GetRelink() RegisterRemoteDeviceRelink`

GetRelink returns the Relink field if non-nil, zero value otherwise.

### GetRelinkOk

`func (o *RegisterRemoteDevice) GetRelinkOk() (*RegisterRemoteDeviceRelink, bool)`

GetRelinkOk returns a tuple with the Relink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelink

`func (o *RegisterRemoteDevice) SetRelink(v RegisterRemoteDeviceRelink)`

SetRelink sets Relink field to given value.

### HasRelink

`func (o *RegisterRemoteDevice) HasRelink() bool`

HasRelink returns a boolean if a field has been set.

### GetSystem

`func (o *RegisterRemoteDevice) GetSystem() string`

GetSystem returns the System field if non-nil, zero value otherwise.

### GetSystemOk

`func (o *RegisterRemoteDevice) GetSystemOk() (*string, bool)`

GetSystemOk returns a tuple with the System field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSystem

`func (o *RegisterRemoteDevice) SetSystem(v string)`

SetSystem sets System field to given value.

### HasSystem

`func (o *RegisterRemoteDevice) HasSystem() bool`

HasSystem returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


