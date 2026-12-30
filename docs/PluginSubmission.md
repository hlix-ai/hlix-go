# PluginSubmission

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Category** | **string** |  |
**Manifest** | [**CreatePluginManifestOneOf1**](CreatePluginManifestOneOf1.md) |  |
**Notes** | **string** |  |
**Overview** | **string** |  |
**Repository** | **string** |  |

## Methods

### NewPluginSubmission

`func NewPluginSubmission(category string, manifest CreatePluginManifestOneOf1, notes string, overview string, repository string, ) *PluginSubmission`

NewPluginSubmission instantiates a new PluginSubmission object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPluginSubmissionWithDefaults

`func NewPluginSubmissionWithDefaults() *PluginSubmission`

NewPluginSubmissionWithDefaults instantiates a new PluginSubmission object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCategory

`func (o *PluginSubmission) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *PluginSubmission) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *PluginSubmission) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetManifest

`func (o *PluginSubmission) GetManifest() CreatePluginManifestOneOf1`

GetManifest returns the Manifest field if non-nil, zero value otherwise.

### GetManifestOk

`func (o *PluginSubmission) GetManifestOk() (*CreatePluginManifestOneOf1, bool)`

GetManifestOk returns a tuple with the Manifest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManifest

`func (o *PluginSubmission) SetManifest(v CreatePluginManifestOneOf1)`

SetManifest sets Manifest field to given value.


### GetNotes

`func (o *PluginSubmission) GetNotes() string`

GetNotes returns the Notes field if non-nil, zero value otherwise.

### GetNotesOk

`func (o *PluginSubmission) GetNotesOk() (*string, bool)`

GetNotesOk returns a tuple with the Notes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotes

`func (o *PluginSubmission) SetNotes(v string)`

SetNotes sets Notes field to given value.


### GetOverview

`func (o *PluginSubmission) GetOverview() string`

GetOverview returns the Overview field if non-nil, zero value otherwise.

### GetOverviewOk

`func (o *PluginSubmission) GetOverviewOk() (*string, bool)`

GetOverviewOk returns a tuple with the Overview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverview

`func (o *PluginSubmission) SetOverview(v string)`

SetOverview sets Overview field to given value.


### GetRepository

`func (o *PluginSubmission) GetRepository() string`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *PluginSubmission) GetRepositoryOk() (*string, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *PluginSubmission) SetRepository(v string)`

SetRepository sets Repository field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


