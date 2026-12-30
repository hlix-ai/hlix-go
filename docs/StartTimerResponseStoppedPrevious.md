# StartTimerResponseStoppedPrevious

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActorType** | **string** |  |
**Billable** | **bool** |  |
**CycleId** | **NullableString** |  |
**Description** | **string** |  |
**DurationSec** | **int32** |  |
**EndedAtMs** | **NullableInt32** |  |
**EvidenceJson** | **NullableString** |  |
**ExcludedRanges** | Pointer to [**[]ActiveTimersResponseTimersInnerExcludedRangesInner**](ActiveTimersResponseTimersInnerExcludedRangesInner.md) |  | [optional]
**ExternalId** | **NullableString** |  |
**ExternalSource** | **NullableString** |  |
**GroupKey** | Pointer to **string** |  | [optional]
**Id** | **string** |  |
**Kind** | Pointer to **string** |  | [optional]
**LockIntentId** | **NullableString** |  |
**LockedBillableId** | **NullableString** |  |
**ProjectId** | **string** |  |
**StartedAtMs** | **int32** |  |
**Status** | **string** |  |
**TagId** | **NullableString** |  |
**TitleSource** | Pointer to **string** |  | [optional]
**UserId** | **string** |  |
**Version** | **int32** |  |
**Visibility** | **string** |  |

## Methods

### NewStartTimerResponseStoppedPrevious

`func NewStartTimerResponseStoppedPrevious(actorType string, billable bool, cycleId NullableString, description string, durationSec int32, endedAtMs NullableInt32, evidenceJson NullableString, externalId NullableString, externalSource NullableString, id string, lockIntentId NullableString, lockedBillableId NullableString, projectId string, startedAtMs int32, status string, tagId NullableString, userId string, version int32, visibility string, ) *StartTimerResponseStoppedPrevious`

NewStartTimerResponseStoppedPrevious instantiates a new StartTimerResponseStoppedPrevious object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewStartTimerResponseStoppedPreviousWithDefaults

`func NewStartTimerResponseStoppedPreviousWithDefaults() *StartTimerResponseStoppedPrevious`

NewStartTimerResponseStoppedPreviousWithDefaults instantiates a new StartTimerResponseStoppedPrevious object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActorType

`func (o *StartTimerResponseStoppedPrevious) GetActorType() string`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *StartTimerResponseStoppedPrevious) GetActorTypeOk() (*string, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *StartTimerResponseStoppedPrevious) SetActorType(v string)`

SetActorType sets ActorType field to given value.


### GetBillable

`func (o *StartTimerResponseStoppedPrevious) GetBillable() bool`

GetBillable returns the Billable field if non-nil, zero value otherwise.

### GetBillableOk

`func (o *StartTimerResponseStoppedPrevious) GetBillableOk() (*bool, bool)`

GetBillableOk returns a tuple with the Billable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillable

`func (o *StartTimerResponseStoppedPrevious) SetBillable(v bool)`

SetBillable sets Billable field to given value.


### GetCycleId

`func (o *StartTimerResponseStoppedPrevious) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *StartTimerResponseStoppedPrevious) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *StartTimerResponseStoppedPrevious) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *StartTimerResponseStoppedPrevious) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *StartTimerResponseStoppedPrevious) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDescription

`func (o *StartTimerResponseStoppedPrevious) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *StartTimerResponseStoppedPrevious) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *StartTimerResponseStoppedPrevious) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDurationSec

`func (o *StartTimerResponseStoppedPrevious) GetDurationSec() int32`

GetDurationSec returns the DurationSec field if non-nil, zero value otherwise.

### GetDurationSecOk

`func (o *StartTimerResponseStoppedPrevious) GetDurationSecOk() (*int32, bool)`

GetDurationSecOk returns a tuple with the DurationSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSec

`func (o *StartTimerResponseStoppedPrevious) SetDurationSec(v int32)`

SetDurationSec sets DurationSec field to given value.


### GetEndedAtMs

`func (o *StartTimerResponseStoppedPrevious) GetEndedAtMs() int32`

GetEndedAtMs returns the EndedAtMs field if non-nil, zero value otherwise.

### GetEndedAtMsOk

`func (o *StartTimerResponseStoppedPrevious) GetEndedAtMsOk() (*int32, bool)`

GetEndedAtMsOk returns a tuple with the EndedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAtMs

`func (o *StartTimerResponseStoppedPrevious) SetEndedAtMs(v int32)`

SetEndedAtMs sets EndedAtMs field to given value.


### SetEndedAtMsNil

`func (o *StartTimerResponseStoppedPrevious) SetEndedAtMsNil(b bool)`

 SetEndedAtMsNil sets the value for EndedAtMs to be an explicit nil

### UnsetEndedAtMs
`func (o *StartTimerResponseStoppedPrevious) UnsetEndedAtMs()`

UnsetEndedAtMs ensures that no value is present for EndedAtMs, not even an explicit nil
### GetEvidenceJson

`func (o *StartTimerResponseStoppedPrevious) GetEvidenceJson() string`

GetEvidenceJson returns the EvidenceJson field if non-nil, zero value otherwise.

### GetEvidenceJsonOk

`func (o *StartTimerResponseStoppedPrevious) GetEvidenceJsonOk() (*string, bool)`

GetEvidenceJsonOk returns a tuple with the EvidenceJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceJson

`func (o *StartTimerResponseStoppedPrevious) SetEvidenceJson(v string)`

SetEvidenceJson sets EvidenceJson field to given value.


### SetEvidenceJsonNil

`func (o *StartTimerResponseStoppedPrevious) SetEvidenceJsonNil(b bool)`

 SetEvidenceJsonNil sets the value for EvidenceJson to be an explicit nil

### UnsetEvidenceJson
`func (o *StartTimerResponseStoppedPrevious) UnsetEvidenceJson()`

UnsetEvidenceJson ensures that no value is present for EvidenceJson, not even an explicit nil
### GetExcludedRanges

`func (o *StartTimerResponseStoppedPrevious) GetExcludedRanges() []ActiveTimersResponseTimersInnerExcludedRangesInner`

GetExcludedRanges returns the ExcludedRanges field if non-nil, zero value otherwise.

### GetExcludedRangesOk

`func (o *StartTimerResponseStoppedPrevious) GetExcludedRangesOk() (*[]ActiveTimersResponseTimersInnerExcludedRangesInner, bool)`

GetExcludedRangesOk returns a tuple with the ExcludedRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedRanges

`func (o *StartTimerResponseStoppedPrevious) SetExcludedRanges(v []ActiveTimersResponseTimersInnerExcludedRangesInner)`

SetExcludedRanges sets ExcludedRanges field to given value.

### HasExcludedRanges

`func (o *StartTimerResponseStoppedPrevious) HasExcludedRanges() bool`

HasExcludedRanges returns a boolean if a field has been set.

### GetExternalId

`func (o *StartTimerResponseStoppedPrevious) GetExternalId() string`

GetExternalId returns the ExternalId field if non-nil, zero value otherwise.

### GetExternalIdOk

`func (o *StartTimerResponseStoppedPrevious) GetExternalIdOk() (*string, bool)`

GetExternalIdOk returns a tuple with the ExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalId

`func (o *StartTimerResponseStoppedPrevious) SetExternalId(v string)`

SetExternalId sets ExternalId field to given value.


### SetExternalIdNil

`func (o *StartTimerResponseStoppedPrevious) SetExternalIdNil(b bool)`

 SetExternalIdNil sets the value for ExternalId to be an explicit nil

### UnsetExternalId
`func (o *StartTimerResponseStoppedPrevious) UnsetExternalId()`

UnsetExternalId ensures that no value is present for ExternalId, not even an explicit nil
### GetExternalSource

`func (o *StartTimerResponseStoppedPrevious) GetExternalSource() string`

GetExternalSource returns the ExternalSource field if non-nil, zero value otherwise.

### GetExternalSourceOk

`func (o *StartTimerResponseStoppedPrevious) GetExternalSourceOk() (*string, bool)`

GetExternalSourceOk returns a tuple with the ExternalSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalSource

`func (o *StartTimerResponseStoppedPrevious) SetExternalSource(v string)`

SetExternalSource sets ExternalSource field to given value.


### SetExternalSourceNil

`func (o *StartTimerResponseStoppedPrevious) SetExternalSourceNil(b bool)`

 SetExternalSourceNil sets the value for ExternalSource to be an explicit nil

### UnsetExternalSource
`func (o *StartTimerResponseStoppedPrevious) UnsetExternalSource()`

UnsetExternalSource ensures that no value is present for ExternalSource, not even an explicit nil
### GetGroupKey

`func (o *StartTimerResponseStoppedPrevious) GetGroupKey() string`

GetGroupKey returns the GroupKey field if non-nil, zero value otherwise.

### GetGroupKeyOk

`func (o *StartTimerResponseStoppedPrevious) GetGroupKeyOk() (*string, bool)`

GetGroupKeyOk returns a tuple with the GroupKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupKey

`func (o *StartTimerResponseStoppedPrevious) SetGroupKey(v string)`

SetGroupKey sets GroupKey field to given value.

### HasGroupKey

`func (o *StartTimerResponseStoppedPrevious) HasGroupKey() bool`

HasGroupKey returns a boolean if a field has been set.

### GetId

`func (o *StartTimerResponseStoppedPrevious) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *StartTimerResponseStoppedPrevious) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *StartTimerResponseStoppedPrevious) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *StartTimerResponseStoppedPrevious) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *StartTimerResponseStoppedPrevious) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *StartTimerResponseStoppedPrevious) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *StartTimerResponseStoppedPrevious) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetLockIntentId

`func (o *StartTimerResponseStoppedPrevious) GetLockIntentId() string`

GetLockIntentId returns the LockIntentId field if non-nil, zero value otherwise.

### GetLockIntentIdOk

`func (o *StartTimerResponseStoppedPrevious) GetLockIntentIdOk() (*string, bool)`

GetLockIntentIdOk returns a tuple with the LockIntentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockIntentId

`func (o *StartTimerResponseStoppedPrevious) SetLockIntentId(v string)`

SetLockIntentId sets LockIntentId field to given value.


### SetLockIntentIdNil

`func (o *StartTimerResponseStoppedPrevious) SetLockIntentIdNil(b bool)`

 SetLockIntentIdNil sets the value for LockIntentId to be an explicit nil

### UnsetLockIntentId
`func (o *StartTimerResponseStoppedPrevious) UnsetLockIntentId()`

UnsetLockIntentId ensures that no value is present for LockIntentId, not even an explicit nil
### GetLockedBillableId

`func (o *StartTimerResponseStoppedPrevious) GetLockedBillableId() string`

GetLockedBillableId returns the LockedBillableId field if non-nil, zero value otherwise.

### GetLockedBillableIdOk

`func (o *StartTimerResponseStoppedPrevious) GetLockedBillableIdOk() (*string, bool)`

GetLockedBillableIdOk returns a tuple with the LockedBillableId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockedBillableId

`func (o *StartTimerResponseStoppedPrevious) SetLockedBillableId(v string)`

SetLockedBillableId sets LockedBillableId field to given value.


### SetLockedBillableIdNil

`func (o *StartTimerResponseStoppedPrevious) SetLockedBillableIdNil(b bool)`

 SetLockedBillableIdNil sets the value for LockedBillableId to be an explicit nil

### UnsetLockedBillableId
`func (o *StartTimerResponseStoppedPrevious) UnsetLockedBillableId()`

UnsetLockedBillableId ensures that no value is present for LockedBillableId, not even an explicit nil
### GetProjectId

`func (o *StartTimerResponseStoppedPrevious) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *StartTimerResponseStoppedPrevious) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *StartTimerResponseStoppedPrevious) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetStartedAtMs

`func (o *StartTimerResponseStoppedPrevious) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *StartTimerResponseStoppedPrevious) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *StartTimerResponseStoppedPrevious) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.


### GetStatus

`func (o *StartTimerResponseStoppedPrevious) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *StartTimerResponseStoppedPrevious) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *StartTimerResponseStoppedPrevious) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTagId

`func (o *StartTimerResponseStoppedPrevious) GetTagId() string`

GetTagId returns the TagId field if non-nil, zero value otherwise.

### GetTagIdOk

`func (o *StartTimerResponseStoppedPrevious) GetTagIdOk() (*string, bool)`

GetTagIdOk returns a tuple with the TagId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagId

`func (o *StartTimerResponseStoppedPrevious) SetTagId(v string)`

SetTagId sets TagId field to given value.


### SetTagIdNil

`func (o *StartTimerResponseStoppedPrevious) SetTagIdNil(b bool)`

 SetTagIdNil sets the value for TagId to be an explicit nil

### UnsetTagId
`func (o *StartTimerResponseStoppedPrevious) UnsetTagId()`

UnsetTagId ensures that no value is present for TagId, not even an explicit nil
### GetTitleSource

`func (o *StartTimerResponseStoppedPrevious) GetTitleSource() string`

GetTitleSource returns the TitleSource field if non-nil, zero value otherwise.

### GetTitleSourceOk

`func (o *StartTimerResponseStoppedPrevious) GetTitleSourceOk() (*string, bool)`

GetTitleSourceOk returns a tuple with the TitleSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitleSource

`func (o *StartTimerResponseStoppedPrevious) SetTitleSource(v string)`

SetTitleSource sets TitleSource field to given value.

### HasTitleSource

`func (o *StartTimerResponseStoppedPrevious) HasTitleSource() bool`

HasTitleSource returns a boolean if a field has been set.

### GetUserId

`func (o *StartTimerResponseStoppedPrevious) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *StartTimerResponseStoppedPrevious) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *StartTimerResponseStoppedPrevious) SetUserId(v string)`

SetUserId sets UserId field to given value.


### GetVersion

`func (o *StartTimerResponseStoppedPrevious) GetVersion() int32`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *StartTimerResponseStoppedPrevious) GetVersionOk() (*int32, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *StartTimerResponseStoppedPrevious) SetVersion(v int32)`

SetVersion sets Version field to given value.


### GetVisibility

`func (o *StartTimerResponseStoppedPrevious) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *StartTimerResponseStoppedPrevious) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *StartTimerResponseStoppedPrevious) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


