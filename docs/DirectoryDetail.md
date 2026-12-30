# DirectoryDetail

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
**Overview** | **string** |  |
**Publisher** | [**DirectoryDetailPublisher**](DirectoryDetailPublisher.md) |  |
**Releases** | [**[]DirectoryDetailReleasesInner**](DirectoryDetailReleasesInner.md) |  |
**Repository** | **NullableString** |  |
**Sha256** | **string** |  |
**Slug** | **string** |  |
**ThumbnailUrl** | Pointer to **string** |  | [optional]
**Version** | **string** |  |

## Methods

### NewDirectoryDetail

`func NewDirectoryDetail(capabilities []string, category string, description string, device bool, executionTier string, installs int32, name string, official bool, overview string, publisher DirectoryDetailPublisher, releases []DirectoryDetailReleasesInner, repository NullableString, sha256 string, slug string, version string, ) *DirectoryDetail`

NewDirectoryDetail instantiates a new DirectoryDetail object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewDirectoryDetailWithDefaults

`func NewDirectoryDetailWithDefaults() *DirectoryDetail`

NewDirectoryDetailWithDefaults instantiates a new DirectoryDetail object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCapabilities

`func (o *DirectoryDetail) GetCapabilities() []string`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *DirectoryDetail) GetCapabilitiesOk() (*[]string, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *DirectoryDetail) SetCapabilities(v []string)`

SetCapabilities sets Capabilities field to given value.


### GetCategory

`func (o *DirectoryDetail) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *DirectoryDetail) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *DirectoryDetail) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetDescription

`func (o *DirectoryDetail) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *DirectoryDetail) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *DirectoryDetail) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDevice

`func (o *DirectoryDetail) GetDevice() bool`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *DirectoryDetail) GetDeviceOk() (*bool, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *DirectoryDetail) SetDevice(v bool)`

SetDevice sets Device field to given value.


### GetExecutionTier

`func (o *DirectoryDetail) GetExecutionTier() string`

GetExecutionTier returns the ExecutionTier field if non-nil, zero value otherwise.

### GetExecutionTierOk

`func (o *DirectoryDetail) GetExecutionTierOk() (*string, bool)`

GetExecutionTierOk returns a tuple with the ExecutionTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionTier

`func (o *DirectoryDetail) SetExecutionTier(v string)`

SetExecutionTier sets ExecutionTier field to given value.


### GetInstalls

`func (o *DirectoryDetail) GetInstalls() int32`

GetInstalls returns the Installs field if non-nil, zero value otherwise.

### GetInstallsOk

`func (o *DirectoryDetail) GetInstallsOk() (*int32, bool)`

GetInstallsOk returns a tuple with the Installs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstalls

`func (o *DirectoryDetail) SetInstalls(v int32)`

SetInstalls sets Installs field to given value.


### GetName

`func (o *DirectoryDetail) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DirectoryDetail) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DirectoryDetail) SetName(v string)`

SetName sets Name field to given value.


### GetOfficial

`func (o *DirectoryDetail) GetOfficial() bool`

GetOfficial returns the Official field if non-nil, zero value otherwise.

### GetOfficialOk

`func (o *DirectoryDetail) GetOfficialOk() (*bool, bool)`

GetOfficialOk returns a tuple with the Official field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfficial

`func (o *DirectoryDetail) SetOfficial(v bool)`

SetOfficial sets Official field to given value.


### GetOverview

`func (o *DirectoryDetail) GetOverview() string`

GetOverview returns the Overview field if non-nil, zero value otherwise.

### GetOverviewOk

`func (o *DirectoryDetail) GetOverviewOk() (*string, bool)`

GetOverviewOk returns a tuple with the Overview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverview

`func (o *DirectoryDetail) SetOverview(v string)`

SetOverview sets Overview field to given value.


### GetPublisher

`func (o *DirectoryDetail) GetPublisher() DirectoryDetailPublisher`

GetPublisher returns the Publisher field if non-nil, zero value otherwise.

### GetPublisherOk

`func (o *DirectoryDetail) GetPublisherOk() (*DirectoryDetailPublisher, bool)`

GetPublisherOk returns a tuple with the Publisher field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublisher

`func (o *DirectoryDetail) SetPublisher(v DirectoryDetailPublisher)`

SetPublisher sets Publisher field to given value.


### GetReleases

`func (o *DirectoryDetail) GetReleases() []DirectoryDetailReleasesInner`

GetReleases returns the Releases field if non-nil, zero value otherwise.

### GetReleasesOk

`func (o *DirectoryDetail) GetReleasesOk() (*[]DirectoryDetailReleasesInner, bool)`

GetReleasesOk returns a tuple with the Releases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleases

`func (o *DirectoryDetail) SetReleases(v []DirectoryDetailReleasesInner)`

SetReleases sets Releases field to given value.


### GetRepository

`func (o *DirectoryDetail) GetRepository() string`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *DirectoryDetail) GetRepositoryOk() (*string, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *DirectoryDetail) SetRepository(v string)`

SetRepository sets Repository field to given value.


### SetRepositoryNil

`func (o *DirectoryDetail) SetRepositoryNil(b bool)`

 SetRepositoryNil sets the value for Repository to be an explicit nil

### UnsetRepository
`func (o *DirectoryDetail) UnsetRepository()`

UnsetRepository ensures that no value is present for Repository, not even an explicit nil
### GetSha256

`func (o *DirectoryDetail) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *DirectoryDetail) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *DirectoryDetail) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### GetSlug

`func (o *DirectoryDetail) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *DirectoryDetail) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *DirectoryDetail) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetThumbnailUrl

`func (o *DirectoryDetail) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *DirectoryDetail) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *DirectoryDetail) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *DirectoryDetail) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### GetVersion

`func (o *DirectoryDetail) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *DirectoryDetail) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *DirectoryDetail) SetVersion(v string)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


