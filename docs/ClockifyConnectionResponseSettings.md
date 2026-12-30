# ClockifyConnectionResponseSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlwaysTag** | Pointer to **NullableString** |  | [optional]
**AlwaysTagId** | Pointer to **NullableString** |  | [optional]
**CatalogRefreshHours** | Pointer to **int32** |  | [optional]
**ClockifyUserId** | Pointer to **string** |  | [optional]
**ClockifyWorkspaceId** | **string** |  |
**ProjectMap** | [**map[string]ClockifyConnectionResponseSettingsProjectMapValue**](ClockifyConnectionResponseSettingsProjectMapValue.md) |  |
**Region** | Pointer to **string** |  | [optional]
**SendTiming** | Pointer to [**ClockifyConnectionResponseSettingsSendTiming**](ClockifyConnectionResponseSettingsSendTiming.md) |  | [optional]

## Methods

### NewClockifyConnectionResponseSettings

`func NewClockifyConnectionResponseSettings(clockifyWorkspaceId string, projectMap map[string]ClockifyConnectionResponseSettingsProjectMapValue, ) *ClockifyConnectionResponseSettings`

NewClockifyConnectionResponseSettings instantiates a new ClockifyConnectionResponseSettings object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClockifyConnectionResponseSettingsWithDefaults

`func NewClockifyConnectionResponseSettingsWithDefaults() *ClockifyConnectionResponseSettings`

NewClockifyConnectionResponseSettingsWithDefaults instantiates a new ClockifyConnectionResponseSettings object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAlwaysTag

`func (o *ClockifyConnectionResponseSettings) GetAlwaysTag() string`

GetAlwaysTag returns the AlwaysTag field if non-nil, zero value otherwise.

### GetAlwaysTagOk

`func (o *ClockifyConnectionResponseSettings) GetAlwaysTagOk() (*string, bool)`

GetAlwaysTagOk returns a tuple with the AlwaysTag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlwaysTag

`func (o *ClockifyConnectionResponseSettings) SetAlwaysTag(v string)`

SetAlwaysTag sets AlwaysTag field to given value.

### HasAlwaysTag

`func (o *ClockifyConnectionResponseSettings) HasAlwaysTag() bool`

HasAlwaysTag returns a boolean if a field has been set.

### SetAlwaysTagNil

`func (o *ClockifyConnectionResponseSettings) SetAlwaysTagNil(b bool)`

 SetAlwaysTagNil sets the value for AlwaysTag to be an explicit nil

### UnsetAlwaysTag
`func (o *ClockifyConnectionResponseSettings) UnsetAlwaysTag()`

UnsetAlwaysTag ensures that no value is present for AlwaysTag, not even an explicit nil
### GetAlwaysTagId

`func (o *ClockifyConnectionResponseSettings) GetAlwaysTagId() string`

GetAlwaysTagId returns the AlwaysTagId field if non-nil, zero value otherwise.

### GetAlwaysTagIdOk

`func (o *ClockifyConnectionResponseSettings) GetAlwaysTagIdOk() (*string, bool)`

GetAlwaysTagIdOk returns a tuple with the AlwaysTagId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlwaysTagId

`func (o *ClockifyConnectionResponseSettings) SetAlwaysTagId(v string)`

SetAlwaysTagId sets AlwaysTagId field to given value.

### HasAlwaysTagId

`func (o *ClockifyConnectionResponseSettings) HasAlwaysTagId() bool`

HasAlwaysTagId returns a boolean if a field has been set.

### SetAlwaysTagIdNil

`func (o *ClockifyConnectionResponseSettings) SetAlwaysTagIdNil(b bool)`

 SetAlwaysTagIdNil sets the value for AlwaysTagId to be an explicit nil

### UnsetAlwaysTagId
`func (o *ClockifyConnectionResponseSettings) UnsetAlwaysTagId()`

UnsetAlwaysTagId ensures that no value is present for AlwaysTagId, not even an explicit nil
### GetCatalogRefreshHours

`func (o *ClockifyConnectionResponseSettings) GetCatalogRefreshHours() int32`

GetCatalogRefreshHours returns the CatalogRefreshHours field if non-nil, zero value otherwise.

### GetCatalogRefreshHoursOk

`func (o *ClockifyConnectionResponseSettings) GetCatalogRefreshHoursOk() (*int32, bool)`

GetCatalogRefreshHoursOk returns a tuple with the CatalogRefreshHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalogRefreshHours

`func (o *ClockifyConnectionResponseSettings) SetCatalogRefreshHours(v int32)`

SetCatalogRefreshHours sets CatalogRefreshHours field to given value.

### HasCatalogRefreshHours

`func (o *ClockifyConnectionResponseSettings) HasCatalogRefreshHours() bool`

HasCatalogRefreshHours returns a boolean if a field has been set.

### GetClockifyUserId

`func (o *ClockifyConnectionResponseSettings) GetClockifyUserId() string`

GetClockifyUserId returns the ClockifyUserId field if non-nil, zero value otherwise.

### GetClockifyUserIdOk

`func (o *ClockifyConnectionResponseSettings) GetClockifyUserIdOk() (*string, bool)`

GetClockifyUserIdOk returns a tuple with the ClockifyUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClockifyUserId

`func (o *ClockifyConnectionResponseSettings) SetClockifyUserId(v string)`

SetClockifyUserId sets ClockifyUserId field to given value.

### HasClockifyUserId

`func (o *ClockifyConnectionResponseSettings) HasClockifyUserId() bool`

HasClockifyUserId returns a boolean if a field has been set.

### GetClockifyWorkspaceId

`func (o *ClockifyConnectionResponseSettings) GetClockifyWorkspaceId() string`

GetClockifyWorkspaceId returns the ClockifyWorkspaceId field if non-nil, zero value otherwise.

### GetClockifyWorkspaceIdOk

`func (o *ClockifyConnectionResponseSettings) GetClockifyWorkspaceIdOk() (*string, bool)`

GetClockifyWorkspaceIdOk returns a tuple with the ClockifyWorkspaceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClockifyWorkspaceId

`func (o *ClockifyConnectionResponseSettings) SetClockifyWorkspaceId(v string)`

SetClockifyWorkspaceId sets ClockifyWorkspaceId field to given value.


### GetProjectMap

`func (o *ClockifyConnectionResponseSettings) GetProjectMap() map[string]ClockifyConnectionResponseSettingsProjectMapValue`

GetProjectMap returns the ProjectMap field if non-nil, zero value otherwise.

### GetProjectMapOk

`func (o *ClockifyConnectionResponseSettings) GetProjectMapOk() (*map[string]ClockifyConnectionResponseSettingsProjectMapValue, bool)`

GetProjectMapOk returns a tuple with the ProjectMap field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectMap

`func (o *ClockifyConnectionResponseSettings) SetProjectMap(v map[string]ClockifyConnectionResponseSettingsProjectMapValue)`

SetProjectMap sets ProjectMap field to given value.


### GetRegion

`func (o *ClockifyConnectionResponseSettings) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *ClockifyConnectionResponseSettings) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *ClockifyConnectionResponseSettings) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *ClockifyConnectionResponseSettings) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetSendTiming

`func (o *ClockifyConnectionResponseSettings) GetSendTiming() ClockifyConnectionResponseSettingsSendTiming`

GetSendTiming returns the SendTiming field if non-nil, zero value otherwise.

### GetSendTimingOk

`func (o *ClockifyConnectionResponseSettings) GetSendTimingOk() (*ClockifyConnectionResponseSettingsSendTiming, bool)`

GetSendTimingOk returns a tuple with the SendTiming field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSendTiming

`func (o *ClockifyConnectionResponseSettings) SetSendTiming(v ClockifyConnectionResponseSettingsSendTiming)`

SetSendTiming sets SendTiming field to given value.

### HasSendTiming

`func (o *ClockifyConnectionResponseSettings) HasSendTiming() bool`

HasSendTiming returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


