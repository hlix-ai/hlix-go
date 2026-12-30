# ProjectDetectedStack

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DetectedAt** | **string** |  |
**EnvKeys** | **[]string** |  |
**EnvUnset** | Pointer to **[]string** |  | [optional]
**Frameworks** | **[]string** |  |
**Language** | **string** |  |
**MachineSize** | **string** |  |
**NativeToolchains** | **[]string** |  |
**Services** | **[]string** |  |
**Unserved** | Pointer to **[]string** |  | [optional]

## Methods

### NewProjectDetectedStack

`func NewProjectDetectedStack(detectedAt string, envKeys []string, frameworks []string, language string, machineSize string, nativeToolchains []string, services []string, ) *ProjectDetectedStack`

NewProjectDetectedStack instantiates a new ProjectDetectedStack object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectDetectedStackWithDefaults

`func NewProjectDetectedStackWithDefaults() *ProjectDetectedStack`

NewProjectDetectedStackWithDefaults instantiates a new ProjectDetectedStack object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDetectedAt

`func (o *ProjectDetectedStack) GetDetectedAt() string`

GetDetectedAt returns the DetectedAt field if non-nil, zero value otherwise.

### GetDetectedAtOk

`func (o *ProjectDetectedStack) GetDetectedAtOk() (*string, bool)`

GetDetectedAtOk returns a tuple with the DetectedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectedAt

`func (o *ProjectDetectedStack) SetDetectedAt(v string)`

SetDetectedAt sets DetectedAt field to given value.


### GetEnvKeys

`func (o *ProjectDetectedStack) GetEnvKeys() []string`

GetEnvKeys returns the EnvKeys field if non-nil, zero value otherwise.

### GetEnvKeysOk

`func (o *ProjectDetectedStack) GetEnvKeysOk() (*[]string, bool)`

GetEnvKeysOk returns a tuple with the EnvKeys field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvKeys

`func (o *ProjectDetectedStack) SetEnvKeys(v []string)`

SetEnvKeys sets EnvKeys field to given value.


### GetEnvUnset

`func (o *ProjectDetectedStack) GetEnvUnset() []string`

GetEnvUnset returns the EnvUnset field if non-nil, zero value otherwise.

### GetEnvUnsetOk

`func (o *ProjectDetectedStack) GetEnvUnsetOk() (*[]string, bool)`

GetEnvUnsetOk returns a tuple with the EnvUnset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvUnset

`func (o *ProjectDetectedStack) SetEnvUnset(v []string)`

SetEnvUnset sets EnvUnset field to given value.

### HasEnvUnset

`func (o *ProjectDetectedStack) HasEnvUnset() bool`

HasEnvUnset returns a boolean if a field has been set.

### GetFrameworks

`func (o *ProjectDetectedStack) GetFrameworks() []string`

GetFrameworks returns the Frameworks field if non-nil, zero value otherwise.

### GetFrameworksOk

`func (o *ProjectDetectedStack) GetFrameworksOk() (*[]string, bool)`

GetFrameworksOk returns a tuple with the Frameworks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrameworks

`func (o *ProjectDetectedStack) SetFrameworks(v []string)`

SetFrameworks sets Frameworks field to given value.


### GetLanguage

`func (o *ProjectDetectedStack) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *ProjectDetectedStack) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *ProjectDetectedStack) SetLanguage(v string)`

SetLanguage sets Language field to given value.


### GetMachineSize

`func (o *ProjectDetectedStack) GetMachineSize() string`

GetMachineSize returns the MachineSize field if non-nil, zero value otherwise.

### GetMachineSizeOk

`func (o *ProjectDetectedStack) GetMachineSizeOk() (*string, bool)`

GetMachineSizeOk returns a tuple with the MachineSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMachineSize

`func (o *ProjectDetectedStack) SetMachineSize(v string)`

SetMachineSize sets MachineSize field to given value.


### GetNativeToolchains

`func (o *ProjectDetectedStack) GetNativeToolchains() []string`

GetNativeToolchains returns the NativeToolchains field if non-nil, zero value otherwise.

### GetNativeToolchainsOk

`func (o *ProjectDetectedStack) GetNativeToolchainsOk() (*[]string, bool)`

GetNativeToolchainsOk returns a tuple with the NativeToolchains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNativeToolchains

`func (o *ProjectDetectedStack) SetNativeToolchains(v []string)`

SetNativeToolchains sets NativeToolchains field to given value.


### GetServices

`func (o *ProjectDetectedStack) GetServices() []string`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *ProjectDetectedStack) GetServicesOk() (*[]string, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *ProjectDetectedStack) SetServices(v []string)`

SetServices sets Services field to given value.


### GetUnserved

`func (o *ProjectDetectedStack) GetUnserved() []string`

GetUnserved returns the Unserved field if non-nil, zero value otherwise.

### GetUnservedOk

`func (o *ProjectDetectedStack) GetUnservedOk() (*[]string, bool)`

GetUnservedOk returns a tuple with the Unserved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnserved

`func (o *ProjectDetectedStack) SetUnserved(v []string)`

SetUnserved sets Unserved field to given value.

### HasUnserved

`func (o *ProjectDetectedStack) HasUnserved() bool`

HasUnserved returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


