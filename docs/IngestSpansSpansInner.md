# IngestSpansSpansInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActorType** | Pointer to **string** |  | [optional] [default to "human"]
**CycleId** | Pointer to **NullableString** |  | [optional]
**DeviceId** | **string** |  |
**EndedAtMs** | **int32** |  |
**Id** | Pointer to **string** |  | [optional]
**IdempotencyKey** | **string** |  |
**Kind** | **string** |  |
**MetadataJson** | Pointer to **NullableString** |  | [optional]
**Origin** | **string** |  |
**ProjectId** | Pointer to **NullableString** |  | [optional]
**StartedAtMs** | **int32** |  |
**UserId** | Pointer to **string** |  | [optional]

## Methods

### NewIngestSpansSpansInner

`func NewIngestSpansSpansInner(deviceId string, endedAtMs int32, idempotencyKey string, kind string, origin string, startedAtMs int32, ) *IngestSpansSpansInner`

NewIngestSpansSpansInner instantiates a new IngestSpansSpansInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewIngestSpansSpansInnerWithDefaults

`func NewIngestSpansSpansInnerWithDefaults() *IngestSpansSpansInner`

NewIngestSpansSpansInnerWithDefaults instantiates a new IngestSpansSpansInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActorType

`func (o *IngestSpansSpansInner) GetActorType() string`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *IngestSpansSpansInner) GetActorTypeOk() (*string, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *IngestSpansSpansInner) SetActorType(v string)`

SetActorType sets ActorType field to given value.

### HasActorType

`func (o *IngestSpansSpansInner) HasActorType() bool`

HasActorType returns a boolean if a field has been set.

### GetCycleId

`func (o *IngestSpansSpansInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *IngestSpansSpansInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *IngestSpansSpansInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.

### HasCycleId

`func (o *IngestSpansSpansInner) HasCycleId() bool`

HasCycleId returns a boolean if a field has been set.

### SetCycleIdNil

`func (o *IngestSpansSpansInner) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *IngestSpansSpansInner) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDeviceId

`func (o *IngestSpansSpansInner) GetDeviceId() string`

GetDeviceId returns the DeviceId field if non-nil, zero value otherwise.

### GetDeviceIdOk

`func (o *IngestSpansSpansInner) GetDeviceIdOk() (*string, bool)`

GetDeviceIdOk returns a tuple with the DeviceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceId

`func (o *IngestSpansSpansInner) SetDeviceId(v string)`

SetDeviceId sets DeviceId field to given value.


### GetEndedAtMs

`func (o *IngestSpansSpansInner) GetEndedAtMs() int32`

GetEndedAtMs returns the EndedAtMs field if non-nil, zero value otherwise.

### GetEndedAtMsOk

`func (o *IngestSpansSpansInner) GetEndedAtMsOk() (*int32, bool)`

GetEndedAtMsOk returns a tuple with the EndedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAtMs

`func (o *IngestSpansSpansInner) SetEndedAtMs(v int32)`

SetEndedAtMs sets EndedAtMs field to given value.


### GetId

`func (o *IngestSpansSpansInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *IngestSpansSpansInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *IngestSpansSpansInner) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *IngestSpansSpansInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetIdempotencyKey

`func (o *IngestSpansSpansInner) GetIdempotencyKey() string`

GetIdempotencyKey returns the IdempotencyKey field if non-nil, zero value otherwise.

### GetIdempotencyKeyOk

`func (o *IngestSpansSpansInner) GetIdempotencyKeyOk() (*string, bool)`

GetIdempotencyKeyOk returns a tuple with the IdempotencyKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdempotencyKey

`func (o *IngestSpansSpansInner) SetIdempotencyKey(v string)`

SetIdempotencyKey sets IdempotencyKey field to given value.


### GetKind

`func (o *IngestSpansSpansInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *IngestSpansSpansInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *IngestSpansSpansInner) SetKind(v string)`

SetKind sets Kind field to given value.


### GetMetadataJson

`func (o *IngestSpansSpansInner) GetMetadataJson() string`

GetMetadataJson returns the MetadataJson field if non-nil, zero value otherwise.

### GetMetadataJsonOk

`func (o *IngestSpansSpansInner) GetMetadataJsonOk() (*string, bool)`

GetMetadataJsonOk returns a tuple with the MetadataJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadataJson

`func (o *IngestSpansSpansInner) SetMetadataJson(v string)`

SetMetadataJson sets MetadataJson field to given value.

### HasMetadataJson

`func (o *IngestSpansSpansInner) HasMetadataJson() bool`

HasMetadataJson returns a boolean if a field has been set.

### SetMetadataJsonNil

`func (o *IngestSpansSpansInner) SetMetadataJsonNil(b bool)`

 SetMetadataJsonNil sets the value for MetadataJson to be an explicit nil

### UnsetMetadataJson
`func (o *IngestSpansSpansInner) UnsetMetadataJson()`

UnsetMetadataJson ensures that no value is present for MetadataJson, not even an explicit nil
### GetOrigin

`func (o *IngestSpansSpansInner) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *IngestSpansSpansInner) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *IngestSpansSpansInner) SetOrigin(v string)`

SetOrigin sets Origin field to given value.


### GetProjectId

`func (o *IngestSpansSpansInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *IngestSpansSpansInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *IngestSpansSpansInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *IngestSpansSpansInner) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### SetProjectIdNil

`func (o *IngestSpansSpansInner) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *IngestSpansSpansInner) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetStartedAtMs

`func (o *IngestSpansSpansInner) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *IngestSpansSpansInner) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *IngestSpansSpansInner) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.


### GetUserId

`func (o *IngestSpansSpansInner) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *IngestSpansSpansInner) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *IngestSpansSpansInner) SetUserId(v string)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *IngestSpansSpansInner) HasUserId() bool`

HasUserId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


