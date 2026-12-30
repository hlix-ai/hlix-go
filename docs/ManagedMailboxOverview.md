# ManagedMailboxOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Draft** | [**NullableManagedMailboxOverviewDraft**](ManagedMailboxOverviewDraft.md) |  |
**DraftVersion** | **NullableInt32** |  |
**SenderNames** | **[]string** |  |
**Sent** | [**ManagedMailboxOverviewSent**](ManagedMailboxOverviewSent.md) |  |

## Methods

### NewManagedMailboxOverview

`func NewManagedMailboxOverview(draft NullableManagedMailboxOverviewDraft, draftVersion NullableInt32, senderNames []string, sent ManagedMailboxOverviewSent, ) *ManagedMailboxOverview`

NewManagedMailboxOverview instantiates a new ManagedMailboxOverview object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewManagedMailboxOverviewWithDefaults

`func NewManagedMailboxOverviewWithDefaults() *ManagedMailboxOverview`

NewManagedMailboxOverviewWithDefaults instantiates a new ManagedMailboxOverview object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDraft

`func (o *ManagedMailboxOverview) GetDraft() ManagedMailboxOverviewDraft`

GetDraft returns the Draft field if non-nil, zero value otherwise.

### GetDraftOk

`func (o *ManagedMailboxOverview) GetDraftOk() (*ManagedMailboxOverviewDraft, bool)`

GetDraftOk returns a tuple with the Draft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraft

`func (o *ManagedMailboxOverview) SetDraft(v ManagedMailboxOverviewDraft)`

SetDraft sets Draft field to given value.


### SetDraftNil

`func (o *ManagedMailboxOverview) SetDraftNil(b bool)`

 SetDraftNil sets the value for Draft to be an explicit nil

### UnsetDraft
`func (o *ManagedMailboxOverview) UnsetDraft()`

UnsetDraft ensures that no value is present for Draft, not even an explicit nil
### GetDraftVersion

`func (o *ManagedMailboxOverview) GetDraftVersion() int32`

GetDraftVersion returns the DraftVersion field if non-nil, zero value otherwise.

### GetDraftVersionOk

`func (o *ManagedMailboxOverview) GetDraftVersionOk() (*int32, bool)`

GetDraftVersionOk returns a tuple with the DraftVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraftVersion

`func (o *ManagedMailboxOverview) SetDraftVersion(v int32)`

SetDraftVersion sets DraftVersion field to given value.


### SetDraftVersionNil

`func (o *ManagedMailboxOverview) SetDraftVersionNil(b bool)`

 SetDraftVersionNil sets the value for DraftVersion to be an explicit nil

### UnsetDraftVersion
`func (o *ManagedMailboxOverview) UnsetDraftVersion()`

UnsetDraftVersion ensures that no value is present for DraftVersion, not even an explicit nil
### GetSenderNames

`func (o *ManagedMailboxOverview) GetSenderNames() []string`

GetSenderNames returns the SenderNames field if non-nil, zero value otherwise.

### GetSenderNamesOk

`func (o *ManagedMailboxOverview) GetSenderNamesOk() (*[]string, bool)`

GetSenderNamesOk returns a tuple with the SenderNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderNames

`func (o *ManagedMailboxOverview) SetSenderNames(v []string)`

SetSenderNames sets SenderNames field to given value.


### GetSent

`func (o *ManagedMailboxOverview) GetSent() ManagedMailboxOverviewSent`

GetSent returns the Sent field if non-nil, zero value otherwise.

### GetSentOk

`func (o *ManagedMailboxOverview) GetSentOk() (*ManagedMailboxOverviewSent, bool)`

GetSentOk returns a tuple with the Sent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSent

`func (o *ManagedMailboxOverview) SetSent(v ManagedMailboxOverviewSent)`

SetSent sets Sent field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


