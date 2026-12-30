# ManagedMailboxDraftSave

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domains** | [**[]ManagedMailboxDraftSaveDomainsInner**](ManagedMailboxDraftSaveDomainsInner.md) |  |
**Step** | **string** |  |
**Version** | **NullableInt32** |  |
**Warmup** | **bool** |  |
**Writer** | **string** |  |

## Methods

### NewManagedMailboxDraftSave

`func NewManagedMailboxDraftSave(domains []ManagedMailboxDraftSaveDomainsInner, step string, version NullableInt32, warmup bool, writer string, ) *ManagedMailboxDraftSave`

NewManagedMailboxDraftSave instantiates a new ManagedMailboxDraftSave object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewManagedMailboxDraftSaveWithDefaults

`func NewManagedMailboxDraftSaveWithDefaults() *ManagedMailboxDraftSave`

NewManagedMailboxDraftSaveWithDefaults instantiates a new ManagedMailboxDraftSave object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDomains

`func (o *ManagedMailboxDraftSave) GetDomains() []ManagedMailboxDraftSaveDomainsInner`

GetDomains returns the Domains field if non-nil, zero value otherwise.

### GetDomainsOk

`func (o *ManagedMailboxDraftSave) GetDomainsOk() (*[]ManagedMailboxDraftSaveDomainsInner, bool)`

GetDomainsOk returns a tuple with the Domains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomains

`func (o *ManagedMailboxDraftSave) SetDomains(v []ManagedMailboxDraftSaveDomainsInner)`

SetDomains sets Domains field to given value.


### GetStep

`func (o *ManagedMailboxDraftSave) GetStep() string`

GetStep returns the Step field if non-nil, zero value otherwise.

### GetStepOk

`func (o *ManagedMailboxDraftSave) GetStepOk() (*string, bool)`

GetStepOk returns a tuple with the Step field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStep

`func (o *ManagedMailboxDraftSave) SetStep(v string)`

SetStep sets Step field to given value.


### GetVersion

`func (o *ManagedMailboxDraftSave) GetVersion() int32`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ManagedMailboxDraftSave) GetVersionOk() (*int32, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ManagedMailboxDraftSave) SetVersion(v int32)`

SetVersion sets Version field to given value.


### SetVersionNil

`func (o *ManagedMailboxDraftSave) SetVersionNil(b bool)`

 SetVersionNil sets the value for Version to be an explicit nil

### UnsetVersion
`func (o *ManagedMailboxDraftSave) UnsetVersion()`

UnsetVersion ensures that no value is present for Version, not even an explicit nil
### GetWarmup

`func (o *ManagedMailboxDraftSave) GetWarmup() bool`

GetWarmup returns the Warmup field if non-nil, zero value otherwise.

### GetWarmupOk

`func (o *ManagedMailboxDraftSave) GetWarmupOk() (*bool, bool)`

GetWarmupOk returns a tuple with the Warmup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarmup

`func (o *ManagedMailboxDraftSave) SetWarmup(v bool)`

SetWarmup sets Warmup field to given value.


### GetWriter

`func (o *ManagedMailboxDraftSave) GetWriter() string`

GetWriter returns the Writer field if non-nil, zero value otherwise.

### GetWriterOk

`func (o *ManagedMailboxDraftSave) GetWriterOk() (*string, bool)`

GetWriterOk returns a tuple with the Writer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWriter

`func (o *ManagedMailboxDraftSave) SetWriter(v string)`

SetWriter sets Writer field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


