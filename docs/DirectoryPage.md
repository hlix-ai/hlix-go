# DirectoryPage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Next** | **NullableString** |  |
**Plugins** | [**[]DirectoryPagePluginsInner**](DirectoryPagePluginsInner.md) |  |
**PublisherTotal** | Pointer to **int32** |  | [optional]

## Methods

### NewDirectoryPage

`func NewDirectoryPage(next NullableString, plugins []DirectoryPagePluginsInner, ) *DirectoryPage`

NewDirectoryPage instantiates a new DirectoryPage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewDirectoryPageWithDefaults

`func NewDirectoryPageWithDefaults() *DirectoryPage`

NewDirectoryPageWithDefaults instantiates a new DirectoryPage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetNext

`func (o *DirectoryPage) GetNext() string`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *DirectoryPage) GetNextOk() (*string, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *DirectoryPage) SetNext(v string)`

SetNext sets Next field to given value.


### SetNextNil

`func (o *DirectoryPage) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *DirectoryPage) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil
### GetPlugins

`func (o *DirectoryPage) GetPlugins() []DirectoryPagePluginsInner`

GetPlugins returns the Plugins field if non-nil, zero value otherwise.

### GetPluginsOk

`func (o *DirectoryPage) GetPluginsOk() (*[]DirectoryPagePluginsInner, bool)`

GetPluginsOk returns a tuple with the Plugins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlugins

`func (o *DirectoryPage) SetPlugins(v []DirectoryPagePluginsInner)`

SetPlugins sets Plugins field to given value.


### GetPublisherTotal

`func (o *DirectoryPage) GetPublisherTotal() int32`

GetPublisherTotal returns the PublisherTotal field if non-nil, zero value otherwise.

### GetPublisherTotalOk

`func (o *DirectoryPage) GetPublisherTotalOk() (*int32, bool)`

GetPublisherTotalOk returns a tuple with the PublisherTotal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublisherTotal

`func (o *DirectoryPage) SetPublisherTotal(v int32)`

SetPublisherTotal sets PublisherTotal field to given value.

### HasPublisherTotal

`func (o *DirectoryPage) HasPublisherTotal() bool`

HasPublisherTotal returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


