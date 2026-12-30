# TimeSignalsListResponseSignalsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActorType** | **string** |  |
**CycleId** | **NullableString** |  |
**DeviceId** | **string** |  |
**EndedAtMs** | **int32** |  |
**Id** | **string** |  |
**IdempotencyKey** | **string** |  |
**Kind** | **string** |  |
**MetadataJson** | Pointer to **NullableString** |  | [optional]
**Origin** | **string** |  |
**ProjectId** | **NullableString** |  |
**StartedAtMs** | **int32** |  |
**UserId** | **string** |  |

## Methods

### NewTimeSignalsListResponseSignalsInner

`func NewTimeSignalsListResponseSignalsInner(actorType string, cycleId NullableString, deviceId string, endedAtMs int32, id string, idempotencyKey string, kind string, origin string, projectId NullableString, startedAtMs int32, userId string, ) *TimeSignalsListResponseSignalsInner`

NewTimeSignalsListResponseSignalsInner instantiates a new TimeSignalsListResponseSignalsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTimeSignalsListResponseSignalsInnerWithDefaults

`func NewTimeSignalsListResponseSignalsInnerWithDefaults() *TimeSignalsListResponseSignalsInner`

NewTimeSignalsListResponseSignalsInnerWithDefaults instantiates a new TimeSignalsListResponseSignalsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActorType

`func (o *TimeSignalsListResponseSignalsInner) GetActorType() string`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *TimeSignalsListResponseSignalsInner) GetActorTypeOk() (*string, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *TimeSignalsListResponseSignalsInner) SetActorType(v string)`

SetActorType sets ActorType field to given value.


### GetCycleId

`func (o *TimeSignalsListResponseSignalsInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *TimeSignalsListResponseSignalsInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *TimeSignalsListResponseSignalsInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *TimeSignalsListResponseSignalsInner) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *TimeSignalsListResponseSignalsInner) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDeviceId

`func (o *TimeSignalsListResponseSignalsInner) GetDeviceId() string`

GetDeviceId returns the DeviceId field if non-nil, zero value otherwise.

### GetDeviceIdOk

`func (o *TimeSignalsListResponseSignalsInner) GetDeviceIdOk() (*string, bool)`

GetDeviceIdOk returns a tuple with the DeviceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceId

`func (o *TimeSignalsListResponseSignalsInner) SetDeviceId(v string)`

SetDeviceId sets DeviceId field to given value.


### GetEndedAtMs

`func (o *TimeSignalsListResponseSignalsInner) GetEndedAtMs() int32`

GetEndedAtMs returns the EndedAtMs field if non-nil, zero value otherwise.

### GetEndedAtMsOk

`func (o *TimeSignalsListResponseSignalsInner) GetEndedAtMsOk() (*int32, bool)`

GetEndedAtMsOk returns a tuple with the EndedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAtMs

`func (o *TimeSignalsListResponseSignalsInner) SetEndedAtMs(v int32)`

SetEndedAtMs sets EndedAtMs field to given value.


### GetId

`func (o *TimeSignalsListResponseSignalsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *TimeSignalsListResponseSignalsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *TimeSignalsListResponseSignalsInner) SetId(v string)`

SetId sets Id field to given value.


### GetIdempotencyKey

`func (o *TimeSignalsListResponseSignalsInner) GetIdempotencyKey() string`

GetIdempotencyKey returns the IdempotencyKey field if non-nil, zero value otherwise.

### GetIdempotencyKeyOk

`func (o *TimeSignalsListResponseSignalsInner) GetIdempotencyKeyOk() (*string, bool)`

GetIdempotencyKeyOk returns a tuple with the IdempotencyKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdempotencyKey

`func (o *TimeSignalsListResponseSignalsInner) SetIdempotencyKey(v string)`

SetIdempotencyKey sets IdempotencyKey field to given value.


### GetKind

`func (o *TimeSignalsListResponseSignalsInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *TimeSignalsListResponseSignalsInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *TimeSignalsListResponseSignalsInner) SetKind(v string)`

SetKind sets Kind field to given value.


### GetMetadataJson

`func (o *TimeSignalsListResponseSignalsInner) GetMetadataJson() string`

GetMetadataJson returns the MetadataJson field if non-nil, zero value otherwise.

### GetMetadataJsonOk

`func (o *TimeSignalsListResponseSignalsInner) GetMetadataJsonOk() (*string, bool)`

GetMetadataJsonOk returns a tuple with the MetadataJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadataJson

`func (o *TimeSignalsListResponseSignalsInner) SetMetadataJson(v string)`

SetMetadataJson sets MetadataJson field to given value.

### HasMetadataJson

`func (o *TimeSignalsListResponseSignalsInner) HasMetadataJson() bool`

HasMetadataJson returns a boolean if a field has been set.

### SetMetadataJsonNil

`func (o *TimeSignalsListResponseSignalsInner) SetMetadataJsonNil(b bool)`

 SetMetadataJsonNil sets the value for MetadataJson to be an explicit nil

### UnsetMetadataJson
`func (o *TimeSignalsListResponseSignalsInner) UnsetMetadataJson()`

UnsetMetadataJson ensures that no value is present for MetadataJson, not even an explicit nil
### GetOrigin

`func (o *TimeSignalsListResponseSignalsInner) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *TimeSignalsListResponseSignalsInner) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *TimeSignalsListResponseSignalsInner) SetOrigin(v string)`

SetOrigin sets Origin field to given value.


### GetProjectId

`func (o *TimeSignalsListResponseSignalsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *TimeSignalsListResponseSignalsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *TimeSignalsListResponseSignalsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *TimeSignalsListResponseSignalsInner) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *TimeSignalsListResponseSignalsInner) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetStartedAtMs

`func (o *TimeSignalsListResponseSignalsInner) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *TimeSignalsListResponseSignalsInner) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *TimeSignalsListResponseSignalsInner) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.


### GetUserId

`func (o *TimeSignalsListResponseSignalsInner) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *TimeSignalsListResponseSignalsInner) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *TimeSignalsListResponseSignalsInner) SetUserId(v string)`

SetUserId sets UserId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


