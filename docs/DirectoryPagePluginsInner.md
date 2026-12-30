# DirectoryPagePluginsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Capabilities** | **[]string** |  |
**Category** | **string** |  |
**Description** | **string** |  |
**Device** | **bool** |  |
**ExecutionTier** | **string** |  |
**Installs** | **int32** |  |
**Name** | **string** |  |
**Official** | **bool** |  |
**Publisher** | [**DirectoryDetailPublisher**](DirectoryDetailPublisher.md) |  |
**Sha256** | **string** |  |
**Slug** | **string** |  |
**ThumbnailUrl** | Pointer to **string** |  | [optional]
**Version** | **string** |  |

## Methods

### NewDirectoryPagePluginsInner

`func NewDirectoryPagePluginsInner(capabilities []string, category string, description string, device bool, executionTier string, installs int32, name string, official bool, publisher DirectoryDetailPublisher, sha256 string, slug string, version string, ) *DirectoryPagePluginsInner`

NewDirectoryPagePluginsInner instantiates a new DirectoryPagePluginsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewDirectoryPagePluginsInnerWithDefaults

`func NewDirectoryPagePluginsInnerWithDefaults() *DirectoryPagePluginsInner`

NewDirectoryPagePluginsInnerWithDefaults instantiates a new DirectoryPagePluginsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCapabilities

`func (o *DirectoryPagePluginsInner) GetCapabilities() []string`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *DirectoryPagePluginsInner) GetCapabilitiesOk() (*[]string, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *DirectoryPagePluginsInner) SetCapabilities(v []string)`

SetCapabilities sets Capabilities field to given value.


### GetCategory

`func (o *DirectoryPagePluginsInner) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *DirectoryPagePluginsInner) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *DirectoryPagePluginsInner) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetDescription

`func (o *DirectoryPagePluginsInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *DirectoryPagePluginsInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *DirectoryPagePluginsInner) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDevice

`func (o *DirectoryPagePluginsInner) GetDevice() bool`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *DirectoryPagePluginsInner) GetDeviceOk() (*bool, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *DirectoryPagePluginsInner) SetDevice(v bool)`

SetDevice sets Device field to given value.


### GetExecutionTier

`func (o *DirectoryPagePluginsInner) GetExecutionTier() string`

GetExecutionTier returns the ExecutionTier field if non-nil, zero value otherwise.

### GetExecutionTierOk

`func (o *DirectoryPagePluginsInner) GetExecutionTierOk() (*string, bool)`

GetExecutionTierOk returns a tuple with the ExecutionTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionTier

`func (o *DirectoryPagePluginsInner) SetExecutionTier(v string)`

SetExecutionTier sets ExecutionTier field to given value.


### GetInstalls

`func (o *DirectoryPagePluginsInner) GetInstalls() int32`

GetInstalls returns the Installs field if non-nil, zero value otherwise.

### GetInstallsOk

`func (o *DirectoryPagePluginsInner) GetInstallsOk() (*int32, bool)`

GetInstallsOk returns a tuple with the Installs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstalls

`func (o *DirectoryPagePluginsInner) SetInstalls(v int32)`

SetInstalls sets Installs field to given value.


### GetName

`func (o *DirectoryPagePluginsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DirectoryPagePluginsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DirectoryPagePluginsInner) SetName(v string)`

SetName sets Name field to given value.


### GetOfficial

`func (o *DirectoryPagePluginsInner) GetOfficial() bool`

GetOfficial returns the Official field if non-nil, zero value otherwise.

### GetOfficialOk

`func (o *DirectoryPagePluginsInner) GetOfficialOk() (*bool, bool)`

GetOfficialOk returns a tuple with the Official field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfficial

`func (o *DirectoryPagePluginsInner) SetOfficial(v bool)`

SetOfficial sets Official field to given value.


### GetPublisher

`func (o *DirectoryPagePluginsInner) GetPublisher() DirectoryDetailPublisher`

GetPublisher returns the Publisher field if non-nil, zero value otherwise.

### GetPublisherOk

`func (o *DirectoryPagePluginsInner) GetPublisherOk() (*DirectoryDetailPublisher, bool)`

GetPublisherOk returns a tuple with the Publisher field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublisher

`func (o *DirectoryPagePluginsInner) SetPublisher(v DirectoryDetailPublisher)`

SetPublisher sets Publisher field to given value.


### GetSha256

`func (o *DirectoryPagePluginsInner) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *DirectoryPagePluginsInner) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *DirectoryPagePluginsInner) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### GetSlug

`func (o *DirectoryPagePluginsInner) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *DirectoryPagePluginsInner) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *DirectoryPagePluginsInner) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetThumbnailUrl

`func (o *DirectoryPagePluginsInner) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *DirectoryPagePluginsInner) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *DirectoryPagePluginsInner) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *DirectoryPagePluginsInner) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### GetVersion

`func (o *DirectoryPagePluginsInner) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *DirectoryPagePluginsInner) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *DirectoryPagePluginsInner) SetVersion(v string)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


