# UpdateTimeEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Billable** | Pointer to **bool** |  | [optional]
**CycleId** | Pointer to **NullableString** |  | [optional]
**Description** | Pointer to **string** |  | [optional]
**DurationSec** | Pointer to **int32** |  | [optional]
**EndedAtMs** | Pointer to **NullableInt32** |  | [optional]
**EvidenceJson** | Pointer to **NullableString** |  | [optional]
**ExcludedRanges** | Pointer to [**[]CreateTimeEntryExcludedRangesInner**](CreateTimeEntryExcludedRangesInner.md) |  | [optional]
**ExpectedActorType** | Pointer to **string** |  | [optional]
**ExpectedVersion** | Pointer to **int32** |  | [optional]
**GroupKey** | Pointer to **string** |  | [optional]
**Kind** | Pointer to **string** |  | [optional]
**ProjectId** | Pointer to **string** |  | [optional]
**StartedAtMs** | Pointer to **int32** |  | [optional]
**TagId** | Pointer to **NullableString** |  | [optional]
**Visibility** | Pointer to **string** |  | [optional]

## Methods

### NewUpdateTimeEntry

`func NewUpdateTimeEntry() *UpdateTimeEntry`

NewUpdateTimeEntry instantiates a new UpdateTimeEntry object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewUpdateTimeEntryWithDefaults

`func NewUpdateTimeEntryWithDefaults() *UpdateTimeEntry`

NewUpdateTimeEntryWithDefaults instantiates a new UpdateTimeEntry object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBillable

`func (o *UpdateTimeEntry) GetBillable() bool`

GetBillable returns the Billable field if non-nil, zero value otherwise.

### GetBillableOk

`func (o *UpdateTimeEntry) GetBillableOk() (*bool, bool)`

GetBillableOk returns a tuple with the Billable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillable

`func (o *UpdateTimeEntry) SetBillable(v bool)`

SetBillable sets Billable field to given value.

### HasBillable

`func (o *UpdateTimeEntry) HasBillable() bool`

HasBillable returns a boolean if a field has been set.

### GetCycleId

`func (o *UpdateTimeEntry) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *UpdateTimeEntry) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *UpdateTimeEntry) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.

### HasCycleId

`func (o *UpdateTimeEntry) HasCycleId() bool`

HasCycleId returns a boolean if a field has been set.

### SetCycleIdNil

`func (o *UpdateTimeEntry) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *UpdateTimeEntry) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDescription

`func (o *UpdateTimeEntry) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateTimeEntry) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateTimeEntry) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateTimeEntry) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetDurationSec

`func (o *UpdateTimeEntry) GetDurationSec() int32`

GetDurationSec returns the DurationSec field if non-nil, zero value otherwise.

### GetDurationSecOk

`func (o *UpdateTimeEntry) GetDurationSecOk() (*int32, bool)`

GetDurationSecOk returns a tuple with the DurationSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSec

`func (o *UpdateTimeEntry) SetDurationSec(v int32)`

SetDurationSec sets DurationSec field to given value.

### HasDurationSec

`func (o *UpdateTimeEntry) HasDurationSec() bool`

HasDurationSec returns a boolean if a field has been set.

### GetEndedAtMs

`func (o *UpdateTimeEntry) GetEndedAtMs() int32`

GetEndedAtMs returns the EndedAtMs field if non-nil, zero value otherwise.

### GetEndedAtMsOk

`func (o *UpdateTimeEntry) GetEndedAtMsOk() (*int32, bool)`

GetEndedAtMsOk returns a tuple with the EndedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAtMs

`func (o *UpdateTimeEntry) SetEndedAtMs(v int32)`

SetEndedAtMs sets EndedAtMs field to given value.

### HasEndedAtMs

`func (o *UpdateTimeEntry) HasEndedAtMs() bool`

HasEndedAtMs returns a boolean if a field has been set.

### SetEndedAtMsNil

`func (o *UpdateTimeEntry) SetEndedAtMsNil(b bool)`

 SetEndedAtMsNil sets the value for EndedAtMs to be an explicit nil

### UnsetEndedAtMs
`func (o *UpdateTimeEntry) UnsetEndedAtMs()`

UnsetEndedAtMs ensures that no value is present for EndedAtMs, not even an explicit nil
### GetEvidenceJson

`func (o *UpdateTimeEntry) GetEvidenceJson() string`

GetEvidenceJson returns the EvidenceJson field if non-nil, zero value otherwise.

### GetEvidenceJsonOk

`func (o *UpdateTimeEntry) GetEvidenceJsonOk() (*string, bool)`

GetEvidenceJsonOk returns a tuple with the EvidenceJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceJson

`func (o *UpdateTimeEntry) SetEvidenceJson(v string)`

SetEvidenceJson sets EvidenceJson field to given value.

### HasEvidenceJson

`func (o *UpdateTimeEntry) HasEvidenceJson() bool`

HasEvidenceJson returns a boolean if a field has been set.

### SetEvidenceJsonNil

`func (o *UpdateTimeEntry) SetEvidenceJsonNil(b bool)`

 SetEvidenceJsonNil sets the value for EvidenceJson to be an explicit nil

### UnsetEvidenceJson
`func (o *UpdateTimeEntry) UnsetEvidenceJson()`

UnsetEvidenceJson ensures that no value is present for EvidenceJson, not even an explicit nil
### GetExcludedRanges

`func (o *UpdateTimeEntry) GetExcludedRanges() []CreateTimeEntryExcludedRangesInner`

GetExcludedRanges returns the ExcludedRanges field if non-nil, zero value otherwise.

### GetExcludedRangesOk

`func (o *UpdateTimeEntry) GetExcludedRangesOk() (*[]CreateTimeEntryExcludedRangesInner, bool)`

GetExcludedRangesOk returns a tuple with the ExcludedRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedRanges

`func (o *UpdateTimeEntry) SetExcludedRanges(v []CreateTimeEntryExcludedRangesInner)`

SetExcludedRanges sets ExcludedRanges field to given value.

### HasExcludedRanges

`func (o *UpdateTimeEntry) HasExcludedRanges() bool`

HasExcludedRanges returns a boolean if a field has been set.

### GetExpectedActorType

`func (o *UpdateTimeEntry) GetExpectedActorType() string`

GetExpectedActorType returns the ExpectedActorType field if non-nil, zero value otherwise.

### GetExpectedActorTypeOk

`func (o *UpdateTimeEntry) GetExpectedActorTypeOk() (*string, bool)`

GetExpectedActorTypeOk returns a tuple with the ExpectedActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpectedActorType

`func (o *UpdateTimeEntry) SetExpectedActorType(v string)`

SetExpectedActorType sets ExpectedActorType field to given value.

### HasExpectedActorType

`func (o *UpdateTimeEntry) HasExpectedActorType() bool`

HasExpectedActorType returns a boolean if a field has been set.

### GetExpectedVersion

`func (o *UpdateTimeEntry) GetExpectedVersion() int32`

GetExpectedVersion returns the ExpectedVersion field if non-nil, zero value otherwise.

### GetExpectedVersionOk

`func (o *UpdateTimeEntry) GetExpectedVersionOk() (*int32, bool)`

GetExpectedVersionOk returns a tuple with the ExpectedVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpectedVersion

`func (o *UpdateTimeEntry) SetExpectedVersion(v int32)`

SetExpectedVersion sets ExpectedVersion field to given value.

### HasExpectedVersion

`func (o *UpdateTimeEntry) HasExpectedVersion() bool`

HasExpectedVersion returns a boolean if a field has been set.

### GetGroupKey

`func (o *UpdateTimeEntry) GetGroupKey() string`

GetGroupKey returns the GroupKey field if non-nil, zero value otherwise.

### GetGroupKeyOk

`func (o *UpdateTimeEntry) GetGroupKeyOk() (*string, bool)`

GetGroupKeyOk returns a tuple with the GroupKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupKey

`func (o *UpdateTimeEntry) SetGroupKey(v string)`

SetGroupKey sets GroupKey field to given value.

### HasGroupKey

`func (o *UpdateTimeEntry) HasGroupKey() bool`

HasGroupKey returns a boolean if a field has been set.

### GetKind

`func (o *UpdateTimeEntry) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *UpdateTimeEntry) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *UpdateTimeEntry) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *UpdateTimeEntry) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetProjectId

`func (o *UpdateTimeEntry) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *UpdateTimeEntry) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *UpdateTimeEntry) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *UpdateTimeEntry) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetStartedAtMs

`func (o *UpdateTimeEntry) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *UpdateTimeEntry) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *UpdateTimeEntry) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.

### HasStartedAtMs

`func (o *UpdateTimeEntry) HasStartedAtMs() bool`

HasStartedAtMs returns a boolean if a field has been set.

### GetTagId

`func (o *UpdateTimeEntry) GetTagId() string`

GetTagId returns the TagId field if non-nil, zero value otherwise.

### GetTagIdOk

`func (o *UpdateTimeEntry) GetTagIdOk() (*string, bool)`

GetTagIdOk returns a tuple with the TagId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagId

`func (o *UpdateTimeEntry) SetTagId(v string)`

SetTagId sets TagId field to given value.

### HasTagId

`func (o *UpdateTimeEntry) HasTagId() bool`

HasTagId returns a boolean if a field has been set.

### SetTagIdNil

`func (o *UpdateTimeEntry) SetTagIdNil(b bool)`

 SetTagIdNil sets the value for TagId to be an explicit nil

### UnsetTagId
`func (o *UpdateTimeEntry) UnsetTagId()`

UnsetTagId ensures that no value is present for TagId, not even an explicit nil
### GetVisibility

`func (o *UpdateTimeEntry) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *UpdateTimeEntry) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *UpdateTimeEntry) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *UpdateTimeEntry) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


