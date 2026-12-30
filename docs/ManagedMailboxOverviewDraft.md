# ManagedMailboxOverviewDraft

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domains** | [**[]ManagedMailboxDraftSaveDomainsInner**](ManagedMailboxDraftSaveDomainsInner.md) |  |
**Step** | **string** |  |
**Warmup** | **bool** |  |

## Methods

### NewManagedMailboxOverviewDraft

`func NewManagedMailboxOverviewDraft(domains []ManagedMailboxDraftSaveDomainsInner, step string, warmup bool, ) *ManagedMailboxOverviewDraft`

NewManagedMailboxOverviewDraft instantiates a new ManagedMailboxOverviewDraft object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewManagedMailboxOverviewDraftWithDefaults

`func NewManagedMailboxOverviewDraftWithDefaults() *ManagedMailboxOverviewDraft`

NewManagedMailboxOverviewDraftWithDefaults instantiates a new ManagedMailboxOverviewDraft object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDomains

`func (o *ManagedMailboxOverviewDraft) GetDomains() []ManagedMailboxDraftSaveDomainsInner`

GetDomains returns the Domains field if non-nil, zero value otherwise.

### GetDomainsOk

`func (o *ManagedMailboxOverviewDraft) GetDomainsOk() (*[]ManagedMailboxDraftSaveDomainsInner, bool)`

GetDomainsOk returns a tuple with the Domains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomains

`func (o *ManagedMailboxOverviewDraft) SetDomains(v []ManagedMailboxDraftSaveDomainsInner)`

SetDomains sets Domains field to given value.


### GetStep

`func (o *ManagedMailboxOverviewDraft) GetStep() string`

GetStep returns the Step field if non-nil, zero value otherwise.

### GetStepOk

`func (o *ManagedMailboxOverviewDraft) GetStepOk() (*string, bool)`

GetStepOk returns a tuple with the Step field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStep

`func (o *ManagedMailboxOverviewDraft) SetStep(v string)`

SetStep sets Step field to given value.


### GetWarmup

`func (o *ManagedMailboxOverviewDraft) GetWarmup() bool`

GetWarmup returns the Warmup field if non-nil, zero value otherwise.

### GetWarmupOk

`func (o *ManagedMailboxOverviewDraft) GetWarmupOk() (*bool, bool)`

GetWarmupOk returns a tuple with the Warmup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarmup

`func (o *ManagedMailboxOverviewDraft) SetWarmup(v bool)`

SetWarmup sets Warmup field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


