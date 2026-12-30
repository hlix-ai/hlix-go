# PluginListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NextCursor** | Pointer to **string** |  | [optional]
**Plugins** | [**[]PluginListResponsePluginsInner**](PluginListResponsePluginsInner.md) |  |

## Methods

### NewPluginListResponse

`func NewPluginListResponse(plugins []PluginListResponsePluginsInner, ) *PluginListResponse`

NewPluginListResponse instantiates a new PluginListResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPluginListResponseWithDefaults

`func NewPluginListResponseWithDefaults() *PluginListResponse`

NewPluginListResponseWithDefaults instantiates a new PluginListResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetNextCursor

`func (o *PluginListResponse) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *PluginListResponse) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *PluginListResponse) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.

### HasNextCursor

`func (o *PluginListResponse) HasNextCursor() bool`

HasNextCursor returns a boolean if a field has been set.

### GetPlugins

`func (o *PluginListResponse) GetPlugins() []PluginListResponsePluginsInner`

GetPlugins returns the Plugins field if non-nil, zero value otherwise.

### GetPluginsOk

`func (o *PluginListResponse) GetPluginsOk() (*[]PluginListResponsePluginsInner, bool)`

GetPluginsOk returns a tuple with the Plugins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlugins

`func (o *PluginListResponse) SetPlugins(v []PluginListResponsePluginsInner)`

SetPlugins sets Plugins field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


