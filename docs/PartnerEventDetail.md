# PartnerEventDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentName** | **NullableString** |  |
**Attempts** | **int32** |  |
**CreatedAt** | **float32** |  |
**DeliveredAt** | **NullableFloat32** |  |
**Id** | **string** |  |
**LastError** | **NullableString** |  |
**LastStatusCode** | **NullableInt32** |  |
**MaxAttempts** | **int32** |  |
**Mode** | **string** |  |
**NextAttemptAt** | **NullableFloat32** |  |
**Payload** | [**PartnerEventDetailPayload**](PartnerEventDetailPayload.md) |  |
**Status** | **string** |  |
**Type** | **string** |  |

## Methods

### NewPartnerEventDetail

`func NewPartnerEventDetail(agentName NullableString, attempts int32, createdAt float32, deliveredAt NullableFloat32, id string, lastError NullableString, lastStatusCode NullableInt32, maxAttempts int32, mode string, nextAttemptAt NullableFloat32, payload PartnerEventDetailPayload, status string, type_ string, ) *PartnerEventDetail`

NewPartnerEventDetail instantiates a new PartnerEventDetail object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerEventDetailWithDefaults

`func NewPartnerEventDetailWithDefaults() *PartnerEventDetail`

NewPartnerEventDetailWithDefaults instantiates a new PartnerEventDetail object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentName

`func (o *PartnerEventDetail) GetAgentName() string`

GetAgentName returns the AgentName field if non-nil, zero value otherwise.

### GetAgentNameOk

`func (o *PartnerEventDetail) GetAgentNameOk() (*string, bool)`

GetAgentNameOk returns a tuple with the AgentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentName

`func (o *PartnerEventDetail) SetAgentName(v string)`

SetAgentName sets AgentName field to given value.


### SetAgentNameNil

`func (o *PartnerEventDetail) SetAgentNameNil(b bool)`

 SetAgentNameNil sets the value for AgentName to be an explicit nil

### UnsetAgentName
`func (o *PartnerEventDetail) UnsetAgentName()`

UnsetAgentName ensures that no value is present for AgentName, not even an explicit nil
### GetAttempts

`func (o *PartnerEventDetail) GetAttempts() int32`

GetAttempts returns the Attempts field if non-nil, zero value otherwise.

### GetAttemptsOk

`func (o *PartnerEventDetail) GetAttemptsOk() (*int32, bool)`

GetAttemptsOk returns a tuple with the Attempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttempts

`func (o *PartnerEventDetail) SetAttempts(v int32)`

SetAttempts sets Attempts field to given value.


### GetCreatedAt

`func (o *PartnerEventDetail) GetCreatedAt() float32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *PartnerEventDetail) GetCreatedAtOk() (*float32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *PartnerEventDetail) SetCreatedAt(v float32)`

SetCreatedAt sets CreatedAt field to given value.


### GetDeliveredAt

`func (o *PartnerEventDetail) GetDeliveredAt() float32`

GetDeliveredAt returns the DeliveredAt field if non-nil, zero value otherwise.

### GetDeliveredAtOk

`func (o *PartnerEventDetail) GetDeliveredAtOk() (*float32, bool)`

GetDeliveredAtOk returns a tuple with the DeliveredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveredAt

`func (o *PartnerEventDetail) SetDeliveredAt(v float32)`

SetDeliveredAt sets DeliveredAt field to given value.


### SetDeliveredAtNil

`func (o *PartnerEventDetail) SetDeliveredAtNil(b bool)`

 SetDeliveredAtNil sets the value for DeliveredAt to be an explicit nil

### UnsetDeliveredAt
`func (o *PartnerEventDetail) UnsetDeliveredAt()`

UnsetDeliveredAt ensures that no value is present for DeliveredAt, not even an explicit nil
### GetId

`func (o *PartnerEventDetail) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PartnerEventDetail) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PartnerEventDetail) SetId(v string)`

SetId sets Id field to given value.


### GetLastError

`func (o *PartnerEventDetail) GetLastError() string`

GetLastError returns the LastError field if non-nil, zero value otherwise.

### GetLastErrorOk

`func (o *PartnerEventDetail) GetLastErrorOk() (*string, bool)`

GetLastErrorOk returns a tuple with the LastError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastError

`func (o *PartnerEventDetail) SetLastError(v string)`

SetLastError sets LastError field to given value.


### SetLastErrorNil

`func (o *PartnerEventDetail) SetLastErrorNil(b bool)`

 SetLastErrorNil sets the value for LastError to be an explicit nil

### UnsetLastError
`func (o *PartnerEventDetail) UnsetLastError()`

UnsetLastError ensures that no value is present for LastError, not even an explicit nil
### GetLastStatusCode

`func (o *PartnerEventDetail) GetLastStatusCode() int32`

GetLastStatusCode returns the LastStatusCode field if non-nil, zero value otherwise.

### GetLastStatusCodeOk

`func (o *PartnerEventDetail) GetLastStatusCodeOk() (*int32, bool)`

GetLastStatusCodeOk returns a tuple with the LastStatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastStatusCode

`func (o *PartnerEventDetail) SetLastStatusCode(v int32)`

SetLastStatusCode sets LastStatusCode field to given value.


### SetLastStatusCodeNil

`func (o *PartnerEventDetail) SetLastStatusCodeNil(b bool)`

 SetLastStatusCodeNil sets the value for LastStatusCode to be an explicit nil

### UnsetLastStatusCode
`func (o *PartnerEventDetail) UnsetLastStatusCode()`

UnsetLastStatusCode ensures that no value is present for LastStatusCode, not even an explicit nil
### GetMaxAttempts

`func (o *PartnerEventDetail) GetMaxAttempts() int32`

GetMaxAttempts returns the MaxAttempts field if non-nil, zero value otherwise.

### GetMaxAttemptsOk

`func (o *PartnerEventDetail) GetMaxAttemptsOk() (*int32, bool)`

GetMaxAttemptsOk returns a tuple with the MaxAttempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAttempts

`func (o *PartnerEventDetail) SetMaxAttempts(v int32)`

SetMaxAttempts sets MaxAttempts field to given value.


### GetMode

`func (o *PartnerEventDetail) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *PartnerEventDetail) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *PartnerEventDetail) SetMode(v string)`

SetMode sets Mode field to given value.


### GetNextAttemptAt

`func (o *PartnerEventDetail) GetNextAttemptAt() float32`

GetNextAttemptAt returns the NextAttemptAt field if non-nil, zero value otherwise.

### GetNextAttemptAtOk

`func (o *PartnerEventDetail) GetNextAttemptAtOk() (*float32, bool)`

GetNextAttemptAtOk returns a tuple with the NextAttemptAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextAttemptAt

`func (o *PartnerEventDetail) SetNextAttemptAt(v float32)`

SetNextAttemptAt sets NextAttemptAt field to given value.


### SetNextAttemptAtNil

`func (o *PartnerEventDetail) SetNextAttemptAtNil(b bool)`

 SetNextAttemptAtNil sets the value for NextAttemptAt to be an explicit nil

### UnsetNextAttemptAt
`func (o *PartnerEventDetail) UnsetNextAttemptAt()`

UnsetNextAttemptAt ensures that no value is present for NextAttemptAt, not even an explicit nil
### GetPayload

`func (o *PartnerEventDetail) GetPayload() PartnerEventDetailPayload`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *PartnerEventDetail) GetPayloadOk() (*PartnerEventDetailPayload, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *PartnerEventDetail) SetPayload(v PartnerEventDetailPayload)`

SetPayload sets Payload field to given value.


### GetStatus

`func (o *PartnerEventDetail) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PartnerEventDetail) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PartnerEventDetail) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetType

`func (o *PartnerEventDetail) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PartnerEventDetail) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PartnerEventDetail) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


