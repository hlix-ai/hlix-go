# ResolvedSettingsProjectManager

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Effort** | **NullableString** |  |
**Model** | **NullableString** |  |
**ModelUnavailable** | **bool** |  |
**Source** | [**ResolvedSettingsProjectManagerSource**](ResolvedSettingsProjectManagerSource.md) |  |

## Methods

### NewResolvedSettingsProjectManager

`func NewResolvedSettingsProjectManager(effort NullableString, model NullableString, modelUnavailable bool, source ResolvedSettingsProjectManagerSource, ) *ResolvedSettingsProjectManager`

NewResolvedSettingsProjectManager instantiates a new ResolvedSettingsProjectManager object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewResolvedSettingsProjectManagerWithDefaults

`func NewResolvedSettingsProjectManagerWithDefaults() *ResolvedSettingsProjectManager`

NewResolvedSettingsProjectManagerWithDefaults instantiates a new ResolvedSettingsProjectManager object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEffort

`func (o *ResolvedSettingsProjectManager) GetEffort() string`

GetEffort returns the Effort field if non-nil, zero value otherwise.

### GetEffortOk

`func (o *ResolvedSettingsProjectManager) GetEffortOk() (*string, bool)`

GetEffortOk returns a tuple with the Effort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffort

`func (o *ResolvedSettingsProjectManager) SetEffort(v string)`

SetEffort sets Effort field to given value.


### SetEffortNil

`func (o *ResolvedSettingsProjectManager) SetEffortNil(b bool)`

 SetEffortNil sets the value for Effort to be an explicit nil

### UnsetEffort
`func (o *ResolvedSettingsProjectManager) UnsetEffort()`

UnsetEffort ensures that no value is present for Effort, not even an explicit nil
### GetModel

`func (o *ResolvedSettingsProjectManager) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *ResolvedSettingsProjectManager) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *ResolvedSettingsProjectManager) SetModel(v string)`

SetModel sets Model field to given value.


### SetModelNil

`func (o *ResolvedSettingsProjectManager) SetModelNil(b bool)`

 SetModelNil sets the value for Model to be an explicit nil

### UnsetModel
`func (o *ResolvedSettingsProjectManager) UnsetModel()`

UnsetModel ensures that no value is present for Model, not even an explicit nil
### GetModelUnavailable

`func (o *ResolvedSettingsProjectManager) GetModelUnavailable() bool`

GetModelUnavailable returns the ModelUnavailable field if non-nil, zero value otherwise.

### GetModelUnavailableOk

`func (o *ResolvedSettingsProjectManager) GetModelUnavailableOk() (*bool, bool)`

GetModelUnavailableOk returns a tuple with the ModelUnavailable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelUnavailable

`func (o *ResolvedSettingsProjectManager) SetModelUnavailable(v bool)`

SetModelUnavailable sets ModelUnavailable field to given value.


### GetSource

`func (o *ResolvedSettingsProjectManager) GetSource() ResolvedSettingsProjectManagerSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ResolvedSettingsProjectManager) GetSourceOk() (*ResolvedSettingsProjectManagerSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ResolvedSettingsProjectManager) SetSource(v ResolvedSettingsProjectManagerSource)`

SetSource sets Source field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


