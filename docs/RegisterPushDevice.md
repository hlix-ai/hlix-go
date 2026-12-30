# RegisterPushDevice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PairedTopics** | Pointer to **[]string** |  | [optional]
**Platform** | **string** |  |
**Token** | **string** |  |

## Methods

### NewRegisterPushDevice

`func NewRegisterPushDevice(platform string, token string, ) *RegisterPushDevice`

NewRegisterPushDevice instantiates a new RegisterPushDevice object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewRegisterPushDeviceWithDefaults

`func NewRegisterPushDeviceWithDefaults() *RegisterPushDevice`

NewRegisterPushDeviceWithDefaults instantiates a new RegisterPushDevice object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetPairedTopics

`func (o *RegisterPushDevice) GetPairedTopics() []string`

GetPairedTopics returns the PairedTopics field if non-nil, zero value otherwise.

### GetPairedTopicsOk

`func (o *RegisterPushDevice) GetPairedTopicsOk() (*[]string, bool)`

GetPairedTopicsOk returns a tuple with the PairedTopics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPairedTopics

`func (o *RegisterPushDevice) SetPairedTopics(v []string)`

SetPairedTopics sets PairedTopics field to given value.

### HasPairedTopics

`func (o *RegisterPushDevice) HasPairedTopics() bool`

HasPairedTopics returns a boolean if a field has been set.

### GetPlatform

`func (o *RegisterPushDevice) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *RegisterPushDevice) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *RegisterPushDevice) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetToken

`func (o *RegisterPushDevice) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *RegisterPushDevice) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *RegisterPushDevice) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


