# StartTimer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActorType** | Pointer to **string** |  | [optional] [default to "human"]
**Billable** | Pointer to **bool** |  | [optional]
**CycleId** | Pointer to **NullableString** |  | [optional]
**Description** | Pointer to **string** |  | [optional] [default to ""]
**EvidenceJson** | Pointer to **NullableString** |  | [optional]
**GroupKey** | Pointer to **string** |  | [optional]
**Kind** | Pointer to **string** |  | [optional] [default to "work"]
**ProjectId** | Pointer to **string** |  | [optional]
**RunId** | Pointer to **NullableString** |  | [optional]
**StartedAtMs** | Pointer to **int32** |  | [optional]
**TagId** | Pointer to **NullableString** |  | [optional]
**TitleSource** | Pointer to **string** |  | [optional]
**UserId** | Pointer to **string** |  | [optional]
**Visibility** | Pointer to **string** |  | [optional] [default to "private"]

## Methods

### NewStartTimer

`func NewStartTimer() *StartTimer`

NewStartTimer instantiates a new StartTimer object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewStartTimerWithDefaults

`func NewStartTimerWithDefaults() *StartTimer`

NewStartTimerWithDefaults instantiates a new StartTimer object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActorType

`func (o *StartTimer) GetActorType() string`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *StartTimer) GetActorTypeOk() (*string, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *StartTimer) SetActorType(v string)`

SetActorType sets ActorType field to given value.

### HasActorType

`func (o *StartTimer) HasActorType() bool`

HasActorType returns a boolean if a field has been set.

### GetBillable

`func (o *StartTimer) GetBillable() bool`

GetBillable returns the Billable field if non-nil, zero value otherwise.

### GetBillableOk

`func (o *StartTimer) GetBillableOk() (*bool, bool)`

GetBillableOk returns a tuple with the Billable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillable

`func (o *StartTimer) SetBillable(v bool)`

SetBillable sets Billable field to given value.

### HasBillable

`func (o *StartTimer) HasBillable() bool`

HasBillable returns a boolean if a field has been set.

### GetCycleId

`func (o *StartTimer) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *StartTimer) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *StartTimer) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.

### HasCycleId

`func (o *StartTimer) HasCycleId() bool`

HasCycleId returns a boolean if a field has been set.

### SetCycleIdNil

`func (o *StartTimer) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *StartTimer) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDescription

`func (o *StartTimer) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *StartTimer) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *StartTimer) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *StartTimer) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEvidenceJson

`func (o *StartTimer) GetEvidenceJson() string`

GetEvidenceJson returns the EvidenceJson field if non-nil, zero value otherwise.

### GetEvidenceJsonOk

`func (o *StartTimer) GetEvidenceJsonOk() (*string, bool)`

GetEvidenceJsonOk returns a tuple with the EvidenceJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceJson

`func (o *StartTimer) SetEvidenceJson(v string)`

SetEvidenceJson sets EvidenceJson field to given value.

### HasEvidenceJson

`func (o *StartTimer) HasEvidenceJson() bool`

HasEvidenceJson returns a boolean if a field has been set.

### SetEvidenceJsonNil

`func (o *StartTimer) SetEvidenceJsonNil(b bool)`

 SetEvidenceJsonNil sets the value for EvidenceJson to be an explicit nil

### UnsetEvidenceJson
`func (o *StartTimer) UnsetEvidenceJson()`

UnsetEvidenceJson ensures that no value is present for EvidenceJson, not even an explicit nil
### GetGroupKey

`func (o *StartTimer) GetGroupKey() string`

GetGroupKey returns the GroupKey field if non-nil, zero value otherwise.

### GetGroupKeyOk

`func (o *StartTimer) GetGroupKeyOk() (*string, bool)`

GetGroupKeyOk returns a tuple with the GroupKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupKey

`func (o *StartTimer) SetGroupKey(v string)`

SetGroupKey sets GroupKey field to given value.

### HasGroupKey

`func (o *StartTimer) HasGroupKey() bool`

HasGroupKey returns a boolean if a field has been set.

### GetKind

`func (o *StartTimer) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *StartTimer) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *StartTimer) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *StartTimer) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetProjectId

`func (o *StartTimer) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *StartTimer) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *StartTimer) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *StartTimer) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetRunId

`func (o *StartTimer) GetRunId() string`

GetRunId returns the RunId field if non-nil, zero value otherwise.

### GetRunIdOk

`func (o *StartTimer) GetRunIdOk() (*string, bool)`

GetRunIdOk returns a tuple with the RunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunId

`func (o *StartTimer) SetRunId(v string)`

SetRunId sets RunId field to given value.

### HasRunId

`func (o *StartTimer) HasRunId() bool`

HasRunId returns a boolean if a field has been set.

### SetRunIdNil

`func (o *StartTimer) SetRunIdNil(b bool)`

 SetRunIdNil sets the value for RunId to be an explicit nil

### UnsetRunId
`func (o *StartTimer) UnsetRunId()`

UnsetRunId ensures that no value is present for RunId, not even an explicit nil
### GetStartedAtMs

`func (o *StartTimer) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *StartTimer) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *StartTimer) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.

### HasStartedAtMs

`func (o *StartTimer) HasStartedAtMs() bool`

HasStartedAtMs returns a boolean if a field has been set.

### GetTagId

`func (o *StartTimer) GetTagId() string`

GetTagId returns the TagId field if non-nil, zero value otherwise.

### GetTagIdOk

`func (o *StartTimer) GetTagIdOk() (*string, bool)`

GetTagIdOk returns a tuple with the TagId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagId

`func (o *StartTimer) SetTagId(v string)`

SetTagId sets TagId field to given value.

### HasTagId

`func (o *StartTimer) HasTagId() bool`

HasTagId returns a boolean if a field has been set.

### SetTagIdNil

`func (o *StartTimer) SetTagIdNil(b bool)`

 SetTagIdNil sets the value for TagId to be an explicit nil

### UnsetTagId
`func (o *StartTimer) UnsetTagId()`

UnsetTagId ensures that no value is present for TagId, not even an explicit nil
### GetTitleSource

`func (o *StartTimer) GetTitleSource() string`

GetTitleSource returns the TitleSource field if non-nil, zero value otherwise.

### GetTitleSourceOk

`func (o *StartTimer) GetTitleSourceOk() (*string, bool)`

GetTitleSourceOk returns a tuple with the TitleSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitleSource

`func (o *StartTimer) SetTitleSource(v string)`

SetTitleSource sets TitleSource field to given value.

### HasTitleSource

`func (o *StartTimer) HasTitleSource() bool`

HasTitleSource returns a boolean if a field has been set.

### GetUserId

`func (o *StartTimer) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *StartTimer) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *StartTimer) SetUserId(v string)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *StartTimer) HasUserId() bool`

HasUserId returns a boolean if a field has been set.

### GetVisibility

`func (o *StartTimer) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *StartTimer) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *StartTimer) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *StartTimer) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


