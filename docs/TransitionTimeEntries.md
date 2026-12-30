# TransitionTimeEntries

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActorType** | Pointer to **string** |  | [optional]
**EntryIds** | **[]string** |  |
**TargetStatus** | **string** |  |
**Visibility** | Pointer to **string** |  | [optional]

## Methods

### NewTransitionTimeEntries

`func NewTransitionTimeEntries(entryIds []string, targetStatus string, ) *TransitionTimeEntries`

NewTransitionTimeEntries instantiates a new TransitionTimeEntries object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTransitionTimeEntriesWithDefaults

`func NewTransitionTimeEntriesWithDefaults() *TransitionTimeEntries`

NewTransitionTimeEntriesWithDefaults instantiates a new TransitionTimeEntries object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActorType

`func (o *TransitionTimeEntries) GetActorType() string`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *TransitionTimeEntries) GetActorTypeOk() (*string, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *TransitionTimeEntries) SetActorType(v string)`

SetActorType sets ActorType field to given value.

### HasActorType

`func (o *TransitionTimeEntries) HasActorType() bool`

HasActorType returns a boolean if a field has been set.

### GetEntryIds

`func (o *TransitionTimeEntries) GetEntryIds() []string`

GetEntryIds returns the EntryIds field if non-nil, zero value otherwise.

### GetEntryIdsOk

`func (o *TransitionTimeEntries) GetEntryIdsOk() (*[]string, bool)`

GetEntryIdsOk returns a tuple with the EntryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntryIds

`func (o *TransitionTimeEntries) SetEntryIds(v []string)`

SetEntryIds sets EntryIds field to given value.


### GetTargetStatus

`func (o *TransitionTimeEntries) GetTargetStatus() string`

GetTargetStatus returns the TargetStatus field if non-nil, zero value otherwise.

### GetTargetStatusOk

`func (o *TransitionTimeEntries) GetTargetStatusOk() (*string, bool)`

GetTargetStatusOk returns a tuple with the TargetStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetStatus

`func (o *TransitionTimeEntries) SetTargetStatus(v string)`

SetTargetStatus sets TargetStatus field to given value.


### GetVisibility

`func (o *TransitionTimeEntries) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *TransitionTimeEntries) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *TransitionTimeEntries) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *TransitionTimeEntries) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


