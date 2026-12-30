# UpsertClockifyConnection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlwaysTag** | Pointer to **NullableString** |  | [optional]
**AlwaysTagId** | Pointer to **NullableString** |  | [optional]
**ApiKey** | Pointer to **string** |  | [optional]
**CatalogRefreshHours** | Pointer to **int32** |  | [optional]
**ClockifyUserId** | Pointer to **string** |  | [optional]
**ClockifyWorkspaceId** | **string** |  |
**ProjectMap** | [**map[string]UpsertClockifyConnectionProjectMapValue**](UpsertClockifyConnectionProjectMapValue.md) |  |
**Region** | Pointer to **string** |  | [optional]
**SendTiming** | Pointer to [**ClockifyConnectionResponseSettingsSendTiming**](ClockifyConnectionResponseSettingsSendTiming.md) |  | [optional]

## Methods

### NewUpsertClockifyConnection

`func NewUpsertClockifyConnection(clockifyWorkspaceId string, projectMap map[string]UpsertClockifyConnectionProjectMapValue, ) *UpsertClockifyConnection`

NewUpsertClockifyConnection instantiates a new UpsertClockifyConnection object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewUpsertClockifyConnectionWithDefaults

`func NewUpsertClockifyConnectionWithDefaults() *UpsertClockifyConnection`

NewUpsertClockifyConnectionWithDefaults instantiates a new UpsertClockifyConnection object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAlwaysTag

`func (o *UpsertClockifyConnection) GetAlwaysTag() string`

GetAlwaysTag returns the AlwaysTag field if non-nil, zero value otherwise.

### GetAlwaysTagOk

`func (o *UpsertClockifyConnection) GetAlwaysTagOk() (*string, bool)`

GetAlwaysTagOk returns a tuple with the AlwaysTag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlwaysTag

`func (o *UpsertClockifyConnection) SetAlwaysTag(v string)`

SetAlwaysTag sets AlwaysTag field to given value.

### HasAlwaysTag

`func (o *UpsertClockifyConnection) HasAlwaysTag() bool`

HasAlwaysTag returns a boolean if a field has been set.

### SetAlwaysTagNil

`func (o *UpsertClockifyConnection) SetAlwaysTagNil(b bool)`

 SetAlwaysTagNil sets the value for AlwaysTag to be an explicit nil

### UnsetAlwaysTag
`func (o *UpsertClockifyConnection) UnsetAlwaysTag()`

UnsetAlwaysTag ensures that no value is present for AlwaysTag, not even an explicit nil
### GetAlwaysTagId

`func (o *UpsertClockifyConnection) GetAlwaysTagId() string`

GetAlwaysTagId returns the AlwaysTagId field if non-nil, zero value otherwise.

### GetAlwaysTagIdOk

`func (o *UpsertClockifyConnection) GetAlwaysTagIdOk() (*string, bool)`

GetAlwaysTagIdOk returns a tuple with the AlwaysTagId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlwaysTagId

`func (o *UpsertClockifyConnection) SetAlwaysTagId(v string)`

SetAlwaysTagId sets AlwaysTagId field to given value.

### HasAlwaysTagId

`func (o *UpsertClockifyConnection) HasAlwaysTagId() bool`

HasAlwaysTagId returns a boolean if a field has been set.

### SetAlwaysTagIdNil

`func (o *UpsertClockifyConnection) SetAlwaysTagIdNil(b bool)`

 SetAlwaysTagIdNil sets the value for AlwaysTagId to be an explicit nil

### UnsetAlwaysTagId
`func (o *UpsertClockifyConnection) UnsetAlwaysTagId()`

UnsetAlwaysTagId ensures that no value is present for AlwaysTagId, not even an explicit nil
### GetApiKey

`func (o *UpsertClockifyConnection) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *UpsertClockifyConnection) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *UpsertClockifyConnection) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.

### HasApiKey

`func (o *UpsertClockifyConnection) HasApiKey() bool`

HasApiKey returns a boolean if a field has been set.

### GetCatalogRefreshHours

`func (o *UpsertClockifyConnection) GetCatalogRefreshHours() int32`

GetCatalogRefreshHours returns the CatalogRefreshHours field if non-nil, zero value otherwise.

### GetCatalogRefreshHoursOk

`func (o *UpsertClockifyConnection) GetCatalogRefreshHoursOk() (*int32, bool)`

GetCatalogRefreshHoursOk returns a tuple with the CatalogRefreshHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalogRefreshHours

`func (o *UpsertClockifyConnection) SetCatalogRefreshHours(v int32)`

SetCatalogRefreshHours sets CatalogRefreshHours field to given value.

### HasCatalogRefreshHours

`func (o *UpsertClockifyConnection) HasCatalogRefreshHours() bool`

HasCatalogRefreshHours returns a boolean if a field has been set.

### GetClockifyUserId

`func (o *UpsertClockifyConnection) GetClockifyUserId() string`

GetClockifyUserId returns the ClockifyUserId field if non-nil, zero value otherwise.

### GetClockifyUserIdOk

`func (o *UpsertClockifyConnection) GetClockifyUserIdOk() (*string, bool)`

GetClockifyUserIdOk returns a tuple with the ClockifyUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClockifyUserId

`func (o *UpsertClockifyConnection) SetClockifyUserId(v string)`

SetClockifyUserId sets ClockifyUserId field to given value.

### HasClockifyUserId

`func (o *UpsertClockifyConnection) HasClockifyUserId() bool`

HasClockifyUserId returns a boolean if a field has been set.

### GetClockifyWorkspaceId

`func (o *UpsertClockifyConnection) GetClockifyWorkspaceId() string`

GetClockifyWorkspaceId returns the ClockifyWorkspaceId field if non-nil, zero value otherwise.

### GetClockifyWorkspaceIdOk

`func (o *UpsertClockifyConnection) GetClockifyWorkspaceIdOk() (*string, bool)`

GetClockifyWorkspaceIdOk returns a tuple with the ClockifyWorkspaceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClockifyWorkspaceId

`func (o *UpsertClockifyConnection) SetClockifyWorkspaceId(v string)`

SetClockifyWorkspaceId sets ClockifyWorkspaceId field to given value.


### GetProjectMap

`func (o *UpsertClockifyConnection) GetProjectMap() map[string]UpsertClockifyConnectionProjectMapValue`

GetProjectMap returns the ProjectMap field if non-nil, zero value otherwise.

### GetProjectMapOk

`func (o *UpsertClockifyConnection) GetProjectMapOk() (*map[string]UpsertClockifyConnectionProjectMapValue, bool)`

GetProjectMapOk returns a tuple with the ProjectMap field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectMap

`func (o *UpsertClockifyConnection) SetProjectMap(v map[string]UpsertClockifyConnectionProjectMapValue)`

SetProjectMap sets ProjectMap field to given value.


### GetRegion

`func (o *UpsertClockifyConnection) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *UpsertClockifyConnection) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *UpsertClockifyConnection) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *UpsertClockifyConnection) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetSendTiming

`func (o *UpsertClockifyConnection) GetSendTiming() ClockifyConnectionResponseSettingsSendTiming`

GetSendTiming returns the SendTiming field if non-nil, zero value otherwise.

### GetSendTimingOk

`func (o *UpsertClockifyConnection) GetSendTimingOk() (*ClockifyConnectionResponseSettingsSendTiming, bool)`

GetSendTimingOk returns a tuple with the SendTiming field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSendTiming

`func (o *UpsertClockifyConnection) SetSendTiming(v ClockifyConnectionResponseSettingsSendTiming)`

SetSendTiming sets SendTiming field to given value.

### HasSendTiming

`func (o *UpsertClockifyConnection) HasSendTiming() bool`

HasSendTiming returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


