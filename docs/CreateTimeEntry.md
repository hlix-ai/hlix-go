# CreateTimeEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActorType** | Pointer to **string** |  | [optional] [default to "human"]
**Billable** | Pointer to **bool** |  | [optional]
**CycleId** | Pointer to **NullableString** |  | [optional]
**Description** | Pointer to **string** |  | [optional] [default to ""]
**DurationSec** | Pointer to **int32** |  | [optional]
**EndedAtMs** | **int32** |  |
**EvidenceJson** | Pointer to **NullableString** |  | [optional]
**ExcludedRanges** | Pointer to [**[]CreateTimeEntryExcludedRangesInner**](CreateTimeEntryExcludedRangesInner.md) |  | [optional]
**GroupKey** | Pointer to **string** |  | [optional]
**Kind** | Pointer to **string** |  | [optional] [default to "work"]
**ProjectId** | Pointer to **string** |  | [optional]
**StartedAtMs** | **int32** |  |
**Status** | Pointer to **string** |  | [optional] [default to "draft"]
**TagId** | Pointer to **NullableString** |  | [optional]
**TitleSource** | Pointer to **string** |  | [optional] [default to "person"]
**UserId** | Pointer to **string** |  | [optional]
**Visibility** | Pointer to **string** |  | [optional] [default to "private"]

## Methods

### NewCreateTimeEntry

`func NewCreateTimeEntry(endedAtMs int32, startedAtMs int32, ) *CreateTimeEntry`

NewCreateTimeEntry instantiates a new CreateTimeEntry object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCreateTimeEntryWithDefaults

`func NewCreateTimeEntryWithDefaults() *CreateTimeEntry`

NewCreateTimeEntryWithDefaults instantiates a new CreateTimeEntry object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActorType

`func (o *CreateTimeEntry) GetActorType() string`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *CreateTimeEntry) GetActorTypeOk() (*string, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *CreateTimeEntry) SetActorType(v string)`

SetActorType sets ActorType field to given value.

### HasActorType

`func (o *CreateTimeEntry) HasActorType() bool`

HasActorType returns a boolean if a field has been set.

### GetBillable

`func (o *CreateTimeEntry) GetBillable() bool`

GetBillable returns the Billable field if non-nil, zero value otherwise.

### GetBillableOk

`func (o *CreateTimeEntry) GetBillableOk() (*bool, bool)`

GetBillableOk returns a tuple with the Billable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillable

`func (o *CreateTimeEntry) SetBillable(v bool)`

SetBillable sets Billable field to given value.

### HasBillable

`func (o *CreateTimeEntry) HasBillable() bool`

HasBillable returns a boolean if a field has been set.

### GetCycleId

`func (o *CreateTimeEntry) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *CreateTimeEntry) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *CreateTimeEntry) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.

### HasCycleId

`func (o *CreateTimeEntry) HasCycleId() bool`

HasCycleId returns a boolean if a field has been set.

### SetCycleIdNil

`func (o *CreateTimeEntry) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *CreateTimeEntry) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDescription

`func (o *CreateTimeEntry) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateTimeEntry) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateTimeEntry) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateTimeEntry) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetDurationSec

`func (o *CreateTimeEntry) GetDurationSec() int32`

GetDurationSec returns the DurationSec field if non-nil, zero value otherwise.

### GetDurationSecOk

`func (o *CreateTimeEntry) GetDurationSecOk() (*int32, bool)`

GetDurationSecOk returns a tuple with the DurationSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSec

`func (o *CreateTimeEntry) SetDurationSec(v int32)`

SetDurationSec sets DurationSec field to given value.

### HasDurationSec

`func (o *CreateTimeEntry) HasDurationSec() bool`

HasDurationSec returns a boolean if a field has been set.

### GetEndedAtMs

`func (o *CreateTimeEntry) GetEndedAtMs() int32`

GetEndedAtMs returns the EndedAtMs field if non-nil, zero value otherwise.

### GetEndedAtMsOk

`func (o *CreateTimeEntry) GetEndedAtMsOk() (*int32, bool)`

GetEndedAtMsOk returns a tuple with the EndedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAtMs

`func (o *CreateTimeEntry) SetEndedAtMs(v int32)`

SetEndedAtMs sets EndedAtMs field to given value.


### GetEvidenceJson

`func (o *CreateTimeEntry) GetEvidenceJson() string`

GetEvidenceJson returns the EvidenceJson field if non-nil, zero value otherwise.

### GetEvidenceJsonOk

`func (o *CreateTimeEntry) GetEvidenceJsonOk() (*string, bool)`

GetEvidenceJsonOk returns a tuple with the EvidenceJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceJson

`func (o *CreateTimeEntry) SetEvidenceJson(v string)`

SetEvidenceJson sets EvidenceJson field to given value.

### HasEvidenceJson

`func (o *CreateTimeEntry) HasEvidenceJson() bool`

HasEvidenceJson returns a boolean if a field has been set.

### SetEvidenceJsonNil

`func (o *CreateTimeEntry) SetEvidenceJsonNil(b bool)`

 SetEvidenceJsonNil sets the value for EvidenceJson to be an explicit nil

### UnsetEvidenceJson
`func (o *CreateTimeEntry) UnsetEvidenceJson()`

UnsetEvidenceJson ensures that no value is present for EvidenceJson, not even an explicit nil
### GetExcludedRanges

`func (o *CreateTimeEntry) GetExcludedRanges() []CreateTimeEntryExcludedRangesInner`

GetExcludedRanges returns the ExcludedRanges field if non-nil, zero value otherwise.

### GetExcludedRangesOk

`func (o *CreateTimeEntry) GetExcludedRangesOk() (*[]CreateTimeEntryExcludedRangesInner, bool)`

GetExcludedRangesOk returns a tuple with the ExcludedRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedRanges

`func (o *CreateTimeEntry) SetExcludedRanges(v []CreateTimeEntryExcludedRangesInner)`

SetExcludedRanges sets ExcludedRanges field to given value.

### HasExcludedRanges

`func (o *CreateTimeEntry) HasExcludedRanges() bool`

HasExcludedRanges returns a boolean if a field has been set.

### GetGroupKey

`func (o *CreateTimeEntry) GetGroupKey() string`

GetGroupKey returns the GroupKey field if non-nil, zero value otherwise.

### GetGroupKeyOk

`func (o *CreateTimeEntry) GetGroupKeyOk() (*string, bool)`

GetGroupKeyOk returns a tuple with the GroupKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupKey

`func (o *CreateTimeEntry) SetGroupKey(v string)`

SetGroupKey sets GroupKey field to given value.

### HasGroupKey

`func (o *CreateTimeEntry) HasGroupKey() bool`

HasGroupKey returns a boolean if a field has been set.

### GetKind

`func (o *CreateTimeEntry) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *CreateTimeEntry) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *CreateTimeEntry) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *CreateTimeEntry) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetProjectId

`func (o *CreateTimeEntry) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *CreateTimeEntry) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *CreateTimeEntry) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *CreateTimeEntry) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetStartedAtMs

`func (o *CreateTimeEntry) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *CreateTimeEntry) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *CreateTimeEntry) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.


### GetStatus

`func (o *CreateTimeEntry) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CreateTimeEntry) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CreateTimeEntry) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *CreateTimeEntry) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetTagId

`func (o *CreateTimeEntry) GetTagId() string`

GetTagId returns the TagId field if non-nil, zero value otherwise.

### GetTagIdOk

`func (o *CreateTimeEntry) GetTagIdOk() (*string, bool)`

GetTagIdOk returns a tuple with the TagId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagId

`func (o *CreateTimeEntry) SetTagId(v string)`

SetTagId sets TagId field to given value.

### HasTagId

`func (o *CreateTimeEntry) HasTagId() bool`

HasTagId returns a boolean if a field has been set.

### SetTagIdNil

`func (o *CreateTimeEntry) SetTagIdNil(b bool)`

 SetTagIdNil sets the value for TagId to be an explicit nil

### UnsetTagId
`func (o *CreateTimeEntry) UnsetTagId()`

UnsetTagId ensures that no value is present for TagId, not even an explicit nil
### GetTitleSource

`func (o *CreateTimeEntry) GetTitleSource() string`

GetTitleSource returns the TitleSource field if non-nil, zero value otherwise.

### GetTitleSourceOk

`func (o *CreateTimeEntry) GetTitleSourceOk() (*string, bool)`

GetTitleSourceOk returns a tuple with the TitleSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitleSource

`func (o *CreateTimeEntry) SetTitleSource(v string)`

SetTitleSource sets TitleSource field to given value.

### HasTitleSource

`func (o *CreateTimeEntry) HasTitleSource() bool`

HasTitleSource returns a boolean if a field has been set.

### GetUserId

`func (o *CreateTimeEntry) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *CreateTimeEntry) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *CreateTimeEntry) SetUserId(v string)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *CreateTimeEntry) HasUserId() bool`

HasUserId returns a boolean if a field has been set.

### GetVisibility

`func (o *CreateTimeEntry) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *CreateTimeEntry) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *CreateTimeEntry) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *CreateTimeEntry) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


