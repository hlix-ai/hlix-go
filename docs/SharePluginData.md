# SharePluginData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Changes** | [**map[string]SharePluginDataChangesValue**](SharePluginDataChangesValue.md) |  |
**ProjectId** | **string** |  |

## Methods

### NewSharePluginData

`func NewSharePluginData(changes map[string]SharePluginDataChangesValue, projectId string, ) *SharePluginData`

NewSharePluginData instantiates a new SharePluginData object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewSharePluginDataWithDefaults

`func NewSharePluginDataWithDefaults() *SharePluginData`

NewSharePluginDataWithDefaults instantiates a new SharePluginData object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChanges

`func (o *SharePluginData) GetChanges() map[string]SharePluginDataChangesValue`

GetChanges returns the Changes field if non-nil, zero value otherwise.

### GetChangesOk

`func (o *SharePluginData) GetChangesOk() (*map[string]SharePluginDataChangesValue, bool)`

GetChangesOk returns a tuple with the Changes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChanges

`func (o *SharePluginData) SetChanges(v map[string]SharePluginDataChangesValue)`

SetChanges sets Changes field to given value.


### GetProjectId

`func (o *SharePluginData) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *SharePluginData) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *SharePluginData) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


