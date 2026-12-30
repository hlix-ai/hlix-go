# LocalActivity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Activity** | Pointer to **string** |  | [optional]
**At** | **int32** |  |
**Event** | Pointer to **string** |  | [optional]
**Switch** | Pointer to [**LocalActivitySwitch**](LocalActivitySwitch.md) |  | [optional]
**Tool** | Pointer to **string** |  | [optional]

## Methods

### NewLocalActivity

`func NewLocalActivity(at int32, ) *LocalActivity`

NewLocalActivity instantiates a new LocalActivity object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewLocalActivityWithDefaults

`func NewLocalActivityWithDefaults() *LocalActivity`

NewLocalActivityWithDefaults instantiates a new LocalActivity object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActivity

`func (o *LocalActivity) GetActivity() string`

GetActivity returns the Activity field if non-nil, zero value otherwise.

### GetActivityOk

`func (o *LocalActivity) GetActivityOk() (*string, bool)`

GetActivityOk returns a tuple with the Activity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActivity

`func (o *LocalActivity) SetActivity(v string)`

SetActivity sets Activity field to given value.

### HasActivity

`func (o *LocalActivity) HasActivity() bool`

HasActivity returns a boolean if a field has been set.

### GetAt

`func (o *LocalActivity) GetAt() int32`

GetAt returns the At field if non-nil, zero value otherwise.

### GetAtOk

`func (o *LocalActivity) GetAtOk() (*int32, bool)`

GetAtOk returns a tuple with the At field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAt

`func (o *LocalActivity) SetAt(v int32)`

SetAt sets At field to given value.


### GetEvent

`func (o *LocalActivity) GetEvent() string`

GetEvent returns the Event field if non-nil, zero value otherwise.

### GetEventOk

`func (o *LocalActivity) GetEventOk() (*string, bool)`

GetEventOk returns a tuple with the Event field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvent

`func (o *LocalActivity) SetEvent(v string)`

SetEvent sets Event field to given value.

### HasEvent

`func (o *LocalActivity) HasEvent() bool`

HasEvent returns a boolean if a field has been set.

### GetSwitch

`func (o *LocalActivity) GetSwitch() LocalActivitySwitch`

GetSwitch returns the Switch field if non-nil, zero value otherwise.

### GetSwitchOk

`func (o *LocalActivity) GetSwitchOk() (*LocalActivitySwitch, bool)`

GetSwitchOk returns a tuple with the Switch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSwitch

`func (o *LocalActivity) SetSwitch(v LocalActivitySwitch)`

SetSwitch sets Switch field to given value.

### HasSwitch

`func (o *LocalActivity) HasSwitch() bool`

HasSwitch returns a boolean if a field has been set.

### GetTool

`func (o *LocalActivity) GetTool() string`

GetTool returns the Tool field if non-nil, zero value otherwise.

### GetToolOk

`func (o *LocalActivity) GetToolOk() (*string, bool)`

GetToolOk returns a tuple with the Tool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTool

`func (o *LocalActivity) SetTool(v string)`

SetTool sets Tool field to given value.

### HasTool

`func (o *LocalActivity) HasTool() bool`

HasTool returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


