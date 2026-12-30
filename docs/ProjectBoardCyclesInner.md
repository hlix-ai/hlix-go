# ProjectBoardCyclesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActiveRun** | [**NullableProjectBoardCyclesInnerActiveRun**](ProjectBoardCyclesInnerActiveRun.md) |  |
**Coder** | Pointer to **NullableString** |  | [optional]
**DependsOn** | **[]string** |  |
**DeviceId** | Pointer to **NullableString** |  | [optional]
**DeviceName** | Pointer to **NullableString** |  | [optional]
**Id** | **string** |  |
**Kind** | Pointer to **string** |  | [optional]
**LiveRun** | Pointer to [**NullableProjectBoardCyclesInnerLiveRun**](ProjectBoardCyclesInnerLiveRun.md) |  | [optional]
**LocalActivity** | Pointer to **NullableString** |  | [optional]
**LocalActivityAt** | Pointer to **NullableString** |  | [optional]
**Role** | **NullableString** |  |
**Stage** | **string** |  |
**Status** | **string** |  |
**Title** | **string** |  |

## Methods

### NewProjectBoardCyclesInner

`func NewProjectBoardCyclesInner(activeRun NullableProjectBoardCyclesInnerActiveRun, dependsOn []string, id string, role NullableString, stage string, status string, title string, ) *ProjectBoardCyclesInner`

NewProjectBoardCyclesInner instantiates a new ProjectBoardCyclesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectBoardCyclesInnerWithDefaults

`func NewProjectBoardCyclesInnerWithDefaults() *ProjectBoardCyclesInner`

NewProjectBoardCyclesInnerWithDefaults instantiates a new ProjectBoardCyclesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActiveRun

`func (o *ProjectBoardCyclesInner) GetActiveRun() ProjectBoardCyclesInnerActiveRun`

GetActiveRun returns the ActiveRun field if non-nil, zero value otherwise.

### GetActiveRunOk

`func (o *ProjectBoardCyclesInner) GetActiveRunOk() (*ProjectBoardCyclesInnerActiveRun, bool)`

GetActiveRunOk returns a tuple with the ActiveRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActiveRun

`func (o *ProjectBoardCyclesInner) SetActiveRun(v ProjectBoardCyclesInnerActiveRun)`

SetActiveRun sets ActiveRun field to given value.


### SetActiveRunNil

`func (o *ProjectBoardCyclesInner) SetActiveRunNil(b bool)`

 SetActiveRunNil sets the value for ActiveRun to be an explicit nil

### UnsetActiveRun
`func (o *ProjectBoardCyclesInner) UnsetActiveRun()`

UnsetActiveRun ensures that no value is present for ActiveRun, not even an explicit nil
### GetCoder

`func (o *ProjectBoardCyclesInner) GetCoder() string`

GetCoder returns the Coder field if non-nil, zero value otherwise.

### GetCoderOk

`func (o *ProjectBoardCyclesInner) GetCoderOk() (*string, bool)`

GetCoderOk returns a tuple with the Coder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoder

`func (o *ProjectBoardCyclesInner) SetCoder(v string)`

SetCoder sets Coder field to given value.

### HasCoder

`func (o *ProjectBoardCyclesInner) HasCoder() bool`

HasCoder returns a boolean if a field has been set.

### SetCoderNil

`func (o *ProjectBoardCyclesInner) SetCoderNil(b bool)`

 SetCoderNil sets the value for Coder to be an explicit nil

### UnsetCoder
`func (o *ProjectBoardCyclesInner) UnsetCoder()`

UnsetCoder ensures that no value is present for Coder, not even an explicit nil
### GetDependsOn

`func (o *ProjectBoardCyclesInner) GetDependsOn() []string`

GetDependsOn returns the DependsOn field if non-nil, zero value otherwise.

### GetDependsOnOk

`func (o *ProjectBoardCyclesInner) GetDependsOnOk() (*[]string, bool)`

GetDependsOnOk returns a tuple with the DependsOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependsOn

`func (o *ProjectBoardCyclesInner) SetDependsOn(v []string)`

SetDependsOn sets DependsOn field to given value.


### GetDeviceId

`func (o *ProjectBoardCyclesInner) GetDeviceId() string`

GetDeviceId returns the DeviceId field if non-nil, zero value otherwise.

### GetDeviceIdOk

`func (o *ProjectBoardCyclesInner) GetDeviceIdOk() (*string, bool)`

GetDeviceIdOk returns a tuple with the DeviceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceId

`func (o *ProjectBoardCyclesInner) SetDeviceId(v string)`

SetDeviceId sets DeviceId field to given value.

### HasDeviceId

`func (o *ProjectBoardCyclesInner) HasDeviceId() bool`

HasDeviceId returns a boolean if a field has been set.

### SetDeviceIdNil

`func (o *ProjectBoardCyclesInner) SetDeviceIdNil(b bool)`

 SetDeviceIdNil sets the value for DeviceId to be an explicit nil

### UnsetDeviceId
`func (o *ProjectBoardCyclesInner) UnsetDeviceId()`

UnsetDeviceId ensures that no value is present for DeviceId, not even an explicit nil
### GetDeviceName

`func (o *ProjectBoardCyclesInner) GetDeviceName() string`

GetDeviceName returns the DeviceName field if non-nil, zero value otherwise.

### GetDeviceNameOk

`func (o *ProjectBoardCyclesInner) GetDeviceNameOk() (*string, bool)`

GetDeviceNameOk returns a tuple with the DeviceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceName

`func (o *ProjectBoardCyclesInner) SetDeviceName(v string)`

SetDeviceName sets DeviceName field to given value.

### HasDeviceName

`func (o *ProjectBoardCyclesInner) HasDeviceName() bool`

HasDeviceName returns a boolean if a field has been set.

### SetDeviceNameNil

`func (o *ProjectBoardCyclesInner) SetDeviceNameNil(b bool)`

 SetDeviceNameNil sets the value for DeviceName to be an explicit nil

### UnsetDeviceName
`func (o *ProjectBoardCyclesInner) UnsetDeviceName()`

UnsetDeviceName ensures that no value is present for DeviceName, not even an explicit nil
### GetId

`func (o *ProjectBoardCyclesInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectBoardCyclesInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectBoardCyclesInner) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *ProjectBoardCyclesInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ProjectBoardCyclesInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ProjectBoardCyclesInner) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *ProjectBoardCyclesInner) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetLiveRun

`func (o *ProjectBoardCyclesInner) GetLiveRun() ProjectBoardCyclesInnerLiveRun`

GetLiveRun returns the LiveRun field if non-nil, zero value otherwise.

### GetLiveRunOk

`func (o *ProjectBoardCyclesInner) GetLiveRunOk() (*ProjectBoardCyclesInnerLiveRun, bool)`

GetLiveRunOk returns a tuple with the LiveRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiveRun

`func (o *ProjectBoardCyclesInner) SetLiveRun(v ProjectBoardCyclesInnerLiveRun)`

SetLiveRun sets LiveRun field to given value.

### HasLiveRun

`func (o *ProjectBoardCyclesInner) HasLiveRun() bool`

HasLiveRun returns a boolean if a field has been set.

### SetLiveRunNil

`func (o *ProjectBoardCyclesInner) SetLiveRunNil(b bool)`

 SetLiveRunNil sets the value for LiveRun to be an explicit nil

### UnsetLiveRun
`func (o *ProjectBoardCyclesInner) UnsetLiveRun()`

UnsetLiveRun ensures that no value is present for LiveRun, not even an explicit nil
### GetLocalActivity

`func (o *ProjectBoardCyclesInner) GetLocalActivity() string`

GetLocalActivity returns the LocalActivity field if non-nil, zero value otherwise.

### GetLocalActivityOk

`func (o *ProjectBoardCyclesInner) GetLocalActivityOk() (*string, bool)`

GetLocalActivityOk returns a tuple with the LocalActivity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalActivity

`func (o *ProjectBoardCyclesInner) SetLocalActivity(v string)`

SetLocalActivity sets LocalActivity field to given value.

### HasLocalActivity

`func (o *ProjectBoardCyclesInner) HasLocalActivity() bool`

HasLocalActivity returns a boolean if a field has been set.

### SetLocalActivityNil

`func (o *ProjectBoardCyclesInner) SetLocalActivityNil(b bool)`

 SetLocalActivityNil sets the value for LocalActivity to be an explicit nil

### UnsetLocalActivity
`func (o *ProjectBoardCyclesInner) UnsetLocalActivity()`

UnsetLocalActivity ensures that no value is present for LocalActivity, not even an explicit nil
### GetLocalActivityAt

`func (o *ProjectBoardCyclesInner) GetLocalActivityAt() string`

GetLocalActivityAt returns the LocalActivityAt field if non-nil, zero value otherwise.

### GetLocalActivityAtOk

`func (o *ProjectBoardCyclesInner) GetLocalActivityAtOk() (*string, bool)`

GetLocalActivityAtOk returns a tuple with the LocalActivityAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalActivityAt

`func (o *ProjectBoardCyclesInner) SetLocalActivityAt(v string)`

SetLocalActivityAt sets LocalActivityAt field to given value.

### HasLocalActivityAt

`func (o *ProjectBoardCyclesInner) HasLocalActivityAt() bool`

HasLocalActivityAt returns a boolean if a field has been set.

### SetLocalActivityAtNil

`func (o *ProjectBoardCyclesInner) SetLocalActivityAtNil(b bool)`

 SetLocalActivityAtNil sets the value for LocalActivityAt to be an explicit nil

### UnsetLocalActivityAt
`func (o *ProjectBoardCyclesInner) UnsetLocalActivityAt()`

UnsetLocalActivityAt ensures that no value is present for LocalActivityAt, not even an explicit nil
### GetRole

`func (o *ProjectBoardCyclesInner) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *ProjectBoardCyclesInner) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *ProjectBoardCyclesInner) SetRole(v string)`

SetRole sets Role field to given value.


### SetRoleNil

`func (o *ProjectBoardCyclesInner) SetRoleNil(b bool)`

 SetRoleNil sets the value for Role to be an explicit nil

### UnsetRole
`func (o *ProjectBoardCyclesInner) UnsetRole()`

UnsetRole ensures that no value is present for Role, not even an explicit nil
### GetStage

`func (o *ProjectBoardCyclesInner) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *ProjectBoardCyclesInner) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *ProjectBoardCyclesInner) SetStage(v string)`

SetStage sets Stage field to given value.


### GetStatus

`func (o *ProjectBoardCyclesInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProjectBoardCyclesInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProjectBoardCyclesInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTitle

`func (o *ProjectBoardCyclesInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ProjectBoardCyclesInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ProjectBoardCyclesInner) SetTitle(v string)`

SetTitle sets Title field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


