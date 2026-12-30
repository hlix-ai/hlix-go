# ActiveTimersResponseTimersInner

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

### NewActiveTimersResponseTimersInner

`func NewActiveTimersResponseTimersInner(actorType string, billable bool, cycleId NullableString, description string, durationSec int32, endedAtMs NullableInt32, evidenceJson NullableString, externalId NullableString, externalSource NullableString, id string, lockIntentId NullableString, lockedBillableId NullableString, projectId string, startedAtMs int32, status string, tagId NullableString, userId string, version int32, visibility string, ) *ActiveTimersResponseTimersInner`

NewActiveTimersResponseTimersInner instantiates a new ActiveTimersResponseTimersInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewActiveTimersResponseTimersInnerWithDefaults

`func NewActiveTimersResponseTimersInnerWithDefaults() *ActiveTimersResponseTimersInner`

NewActiveTimersResponseTimersInnerWithDefaults instantiates a new ActiveTimersResponseTimersInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActorType

`func (o *ActiveTimersResponseTimersInner) GetActorType() string`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *ActiveTimersResponseTimersInner) GetActorTypeOk() (*string, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *ActiveTimersResponseTimersInner) SetActorType(v string)`

SetActorType sets ActorType field to given value.


### GetBillable

`func (o *ActiveTimersResponseTimersInner) GetBillable() bool`

GetBillable returns the Billable field if non-nil, zero value otherwise.

### GetBillableOk

`func (o *ActiveTimersResponseTimersInner) GetBillableOk() (*bool, bool)`

GetBillableOk returns a tuple with the Billable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillable

`func (o *ActiveTimersResponseTimersInner) SetBillable(v bool)`

SetBillable sets Billable field to given value.


### GetCycleId

`func (o *ActiveTimersResponseTimersInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *ActiveTimersResponseTimersInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *ActiveTimersResponseTimersInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *ActiveTimersResponseTimersInner) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *ActiveTimersResponseTimersInner) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDescription

`func (o *ActiveTimersResponseTimersInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ActiveTimersResponseTimersInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ActiveTimersResponseTimersInner) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDurationSec

`func (o *ActiveTimersResponseTimersInner) GetDurationSec() int32`

GetDurationSec returns the DurationSec field if non-nil, zero value otherwise.

### GetDurationSecOk

`func (o *ActiveTimersResponseTimersInner) GetDurationSecOk() (*int32, bool)`

GetDurationSecOk returns a tuple with the DurationSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSec

`func (o *ActiveTimersResponseTimersInner) SetDurationSec(v int32)`

SetDurationSec sets DurationSec field to given value.


### GetEndedAtMs

`func (o *ActiveTimersResponseTimersInner) GetEndedAtMs() int32`

GetEndedAtMs returns the EndedAtMs field if non-nil, zero value otherwise.

### GetEndedAtMsOk

`func (o *ActiveTimersResponseTimersInner) GetEndedAtMsOk() (*int32, bool)`

GetEndedAtMsOk returns a tuple with the EndedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAtMs

`func (o *ActiveTimersResponseTimersInner) SetEndedAtMs(v int32)`

SetEndedAtMs sets EndedAtMs field to given value.


### SetEndedAtMsNil

`func (o *ActiveTimersResponseTimersInner) SetEndedAtMsNil(b bool)`

 SetEndedAtMsNil sets the value for EndedAtMs to be an explicit nil

### UnsetEndedAtMs
`func (o *ActiveTimersResponseTimersInner) UnsetEndedAtMs()`

UnsetEndedAtMs ensures that no value is present for EndedAtMs, not even an explicit nil
### GetEvidenceJson

`func (o *ActiveTimersResponseTimersInner) GetEvidenceJson() string`

GetEvidenceJson returns the EvidenceJson field if non-nil, zero value otherwise.

### GetEvidenceJsonOk

`func (o *ActiveTimersResponseTimersInner) GetEvidenceJsonOk() (*string, bool)`

GetEvidenceJsonOk returns a tuple with the EvidenceJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceJson

`func (o *ActiveTimersResponseTimersInner) SetEvidenceJson(v string)`

SetEvidenceJson sets EvidenceJson field to given value.


### SetEvidenceJsonNil

`func (o *ActiveTimersResponseTimersInner) SetEvidenceJsonNil(b bool)`

 SetEvidenceJsonNil sets the value for EvidenceJson to be an explicit nil

### UnsetEvidenceJson
`func (o *ActiveTimersResponseTimersInner) UnsetEvidenceJson()`

UnsetEvidenceJson ensures that no value is present for EvidenceJson, not even an explicit nil
### GetExcludedRanges

`func (o *ActiveTimersResponseTimersInner) GetExcludedRanges() []ActiveTimersResponseTimersInnerExcludedRangesInner`

GetExcludedRanges returns the ExcludedRanges field if non-nil, zero value otherwise.

### GetExcludedRangesOk

`func (o *ActiveTimersResponseTimersInner) GetExcludedRangesOk() (*[]ActiveTimersResponseTimersInnerExcludedRangesInner, bool)`

GetExcludedRangesOk returns a tuple with the ExcludedRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedRanges

`func (o *ActiveTimersResponseTimersInner) SetExcludedRanges(v []ActiveTimersResponseTimersInnerExcludedRangesInner)`

SetExcludedRanges sets ExcludedRanges field to given value.

### HasExcludedRanges

`func (o *ActiveTimersResponseTimersInner) HasExcludedRanges() bool`

HasExcludedRanges returns a boolean if a field has been set.

### GetExternalId

`func (o *ActiveTimersResponseTimersInner) GetExternalId() string`

GetExternalId returns the ExternalId field if non-nil, zero value otherwise.

### GetExternalIdOk

`func (o *ActiveTimersResponseTimersInner) GetExternalIdOk() (*string, bool)`

GetExternalIdOk returns a tuple with the ExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalId

`func (o *ActiveTimersResponseTimersInner) SetExternalId(v string)`

SetExternalId sets ExternalId field to given value.


### SetExternalIdNil

`func (o *ActiveTimersResponseTimersInner) SetExternalIdNil(b bool)`

 SetExternalIdNil sets the value for ExternalId to be an explicit nil

### UnsetExternalId
`func (o *ActiveTimersResponseTimersInner) UnsetExternalId()`

UnsetExternalId ensures that no value is present for ExternalId, not even an explicit nil
### GetExternalSource

`func (o *ActiveTimersResponseTimersInner) GetExternalSource() string`

GetExternalSource returns the ExternalSource field if non-nil, zero value otherwise.

### GetExternalSourceOk

`func (o *ActiveTimersResponseTimersInner) GetExternalSourceOk() (*string, bool)`

GetExternalSourceOk returns a tuple with the ExternalSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalSource

`func (o *ActiveTimersResponseTimersInner) SetExternalSource(v string)`

SetExternalSource sets ExternalSource field to given value.


### SetExternalSourceNil

`func (o *ActiveTimersResponseTimersInner) SetExternalSourceNil(b bool)`

 SetExternalSourceNil sets the value for ExternalSource to be an explicit nil

### UnsetExternalSource
`func (o *ActiveTimersResponseTimersInner) UnsetExternalSource()`

UnsetExternalSource ensures that no value is present for ExternalSource, not even an explicit nil
### GetGroupKey

`func (o *ActiveTimersResponseTimersInner) GetGroupKey() string`

GetGroupKey returns the GroupKey field if non-nil, zero value otherwise.

### GetGroupKeyOk

`func (o *ActiveTimersResponseTimersInner) GetGroupKeyOk() (*string, bool)`

GetGroupKeyOk returns a tuple with the GroupKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupKey

`func (o *ActiveTimersResponseTimersInner) SetGroupKey(v string)`

SetGroupKey sets GroupKey field to given value.

### HasGroupKey

`func (o *ActiveTimersResponseTimersInner) HasGroupKey() bool`

HasGroupKey returns a boolean if a field has been set.

### GetId

`func (o *ActiveTimersResponseTimersInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ActiveTimersResponseTimersInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ActiveTimersResponseTimersInner) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *ActiveTimersResponseTimersInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ActiveTimersResponseTimersInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ActiveTimersResponseTimersInner) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *ActiveTimersResponseTimersInner) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetLockIntentId

`func (o *ActiveTimersResponseTimersInner) GetLockIntentId() string`

GetLockIntentId returns the LockIntentId field if non-nil, zero value otherwise.

### GetLockIntentIdOk

`func (o *ActiveTimersResponseTimersInner) GetLockIntentIdOk() (*string, bool)`

GetLockIntentIdOk returns a tuple with the LockIntentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockIntentId

`func (o *ActiveTimersResponseTimersInner) SetLockIntentId(v string)`

SetLockIntentId sets LockIntentId field to given value.


### SetLockIntentIdNil

`func (o *ActiveTimersResponseTimersInner) SetLockIntentIdNil(b bool)`

 SetLockIntentIdNil sets the value for LockIntentId to be an explicit nil

### UnsetLockIntentId
`func (o *ActiveTimersResponseTimersInner) UnsetLockIntentId()`

UnsetLockIntentId ensures that no value is present for LockIntentId, not even an explicit nil
### GetLockedBillableId

`func (o *ActiveTimersResponseTimersInner) GetLockedBillableId() string`

GetLockedBillableId returns the LockedBillableId field if non-nil, zero value otherwise.

### GetLockedBillableIdOk

`func (o *ActiveTimersResponseTimersInner) GetLockedBillableIdOk() (*string, bool)`

GetLockedBillableIdOk returns a tuple with the LockedBillableId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockedBillableId

`func (o *ActiveTimersResponseTimersInner) SetLockedBillableId(v string)`

SetLockedBillableId sets LockedBillableId field to given value.


### SetLockedBillableIdNil

`func (o *ActiveTimersResponseTimersInner) SetLockedBillableIdNil(b bool)`

 SetLockedBillableIdNil sets the value for LockedBillableId to be an explicit nil

### UnsetLockedBillableId
`func (o *ActiveTimersResponseTimersInner) UnsetLockedBillableId()`

UnsetLockedBillableId ensures that no value is present for LockedBillableId, not even an explicit nil
### GetProjectId

`func (o *ActiveTimersResponseTimersInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ActiveTimersResponseTimersInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ActiveTimersResponseTimersInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetStartedAtMs

`func (o *ActiveTimersResponseTimersInner) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *ActiveTimersResponseTimersInner) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *ActiveTimersResponseTimersInner) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.


### GetStatus

`func (o *ActiveTimersResponseTimersInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ActiveTimersResponseTimersInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ActiveTimersResponseTimersInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTagId

`func (o *ActiveTimersResponseTimersInner) GetTagId() string`

GetTagId returns the TagId field if non-nil, zero value otherwise.

### GetTagIdOk

`func (o *ActiveTimersResponseTimersInner) GetTagIdOk() (*string, bool)`

GetTagIdOk returns a tuple with the TagId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagId

`func (o *ActiveTimersResponseTimersInner) SetTagId(v string)`

SetTagId sets TagId field to given value.


### SetTagIdNil

`func (o *ActiveTimersResponseTimersInner) SetTagIdNil(b bool)`

 SetTagIdNil sets the value for TagId to be an explicit nil

### UnsetTagId
`func (o *ActiveTimersResponseTimersInner) UnsetTagId()`

UnsetTagId ensures that no value is present for TagId, not even an explicit nil
### GetTitleSource

`func (o *ActiveTimersResponseTimersInner) GetTitleSource() string`

GetTitleSource returns the TitleSource field if non-nil, zero value otherwise.

### GetTitleSourceOk

`func (o *ActiveTimersResponseTimersInner) GetTitleSourceOk() (*string, bool)`

GetTitleSourceOk returns a tuple with the TitleSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitleSource

`func (o *ActiveTimersResponseTimersInner) SetTitleSource(v string)`

SetTitleSource sets TitleSource field to given value.

### HasTitleSource

`func (o *ActiveTimersResponseTimersInner) HasTitleSource() bool`

HasTitleSource returns a boolean if a field has been set.

### GetUserId

`func (o *ActiveTimersResponseTimersInner) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *ActiveTimersResponseTimersInner) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *ActiveTimersResponseTimersInner) SetUserId(v string)`

SetUserId sets UserId field to given value.


### GetVersion

`func (o *ActiveTimersResponseTimersInner) GetVersion() int32`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ActiveTimersResponseTimersInner) GetVersionOk() (*int32, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ActiveTimersResponseTimersInner) SetVersion(v int32)`

SetVersion sets Version field to given value.


### GetVisibility

`func (o *ActiveTimersResponseTimersInner) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *ActiveTimersResponseTimersInner) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *ActiveTimersResponseTimersInner) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


