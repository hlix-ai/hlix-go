# ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** |  |
**DurationSec** | **int32** |  |
**EndedAtMs** | **NullableInt32** |  |
**EntryId** | **string** |  |
**OverlapSec** | **int32** |  |
**ProjectId** | **string** |  |
**StartedAtMs** | **int32** |  |
**WouldDropOnExclude** | **bool** |  |

## Methods

### NewListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner

`func NewListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner(description string, durationSec int32, endedAtMs NullableInt32, entryId string, overlapSec int32, projectId string, startedAtMs int32, wouldDropOnExclude bool, ) *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner`

NewListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner instantiates a new ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInnerWithDefaults

`func NewListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInnerWithDefaults() *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner`

NewListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInnerWithDefaults instantiates a new ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDescription

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDurationSec

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetDurationSec() int32`

GetDurationSec returns the DurationSec field if non-nil, zero value otherwise.

### GetDurationSecOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetDurationSecOk() (*int32, bool)`

GetDurationSecOk returns a tuple with the DurationSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSec

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetDurationSec(v int32)`

SetDurationSec sets DurationSec field to given value.


### GetEndedAtMs

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetEndedAtMs() int32`

GetEndedAtMs returns the EndedAtMs field if non-nil, zero value otherwise.

### GetEndedAtMsOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetEndedAtMsOk() (*int32, bool)`

GetEndedAtMsOk returns a tuple with the EndedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAtMs

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetEndedAtMs(v int32)`

SetEndedAtMs sets EndedAtMs field to given value.


### SetEndedAtMsNil

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetEndedAtMsNil(b bool)`

 SetEndedAtMsNil sets the value for EndedAtMs to be an explicit nil

### UnsetEndedAtMs
`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) UnsetEndedAtMs()`

UnsetEndedAtMs ensures that no value is present for EndedAtMs, not even an explicit nil
### GetEntryId

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetEntryId() string`

GetEntryId returns the EntryId field if non-nil, zero value otherwise.

### GetEntryIdOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetEntryIdOk() (*string, bool)`

GetEntryIdOk returns a tuple with the EntryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntryId

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetEntryId(v string)`

SetEntryId sets EntryId field to given value.


### GetOverlapSec

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetOverlapSec() int32`

GetOverlapSec returns the OverlapSec field if non-nil, zero value otherwise.

### GetOverlapSecOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetOverlapSecOk() (*int32, bool)`

GetOverlapSecOk returns a tuple with the OverlapSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverlapSec

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetOverlapSec(v int32)`

SetOverlapSec sets OverlapSec field to given value.


### GetProjectId

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetStartedAtMs

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.


### GetWouldDropOnExclude

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetWouldDropOnExclude() bool`

GetWouldDropOnExclude returns the WouldDropOnExclude field if non-nil, zero value otherwise.

### GetWouldDropOnExcludeOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) GetWouldDropOnExcludeOk() (*bool, bool)`

GetWouldDropOnExcludeOk returns a tuple with the WouldDropOnExclude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWouldDropOnExclude

`func (o *ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner) SetWouldDropOnExclude(v bool)`

SetWouldDropOnExclude sets WouldDropOnExclude field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


