# PartnerEventResendEvent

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

### NewPartnerEventResendEvent

`func NewPartnerEventResendEvent(agentName NullableString, attempts int32, createdAt float32, deliveredAt NullableFloat32, id string, lastError NullableString, lastStatusCode NullableInt32, maxAttempts int32, mode string, nextAttemptAt NullableFloat32, payload PartnerEventDetailPayload, status string, type_ string, ) *PartnerEventResendEvent`

NewPartnerEventResendEvent instantiates a new PartnerEventResendEvent object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerEventResendEventWithDefaults

`func NewPartnerEventResendEventWithDefaults() *PartnerEventResendEvent`

NewPartnerEventResendEventWithDefaults instantiates a new PartnerEventResendEvent object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentName

`func (o *PartnerEventResendEvent) GetAgentName() string`

GetAgentName returns the AgentName field if non-nil, zero value otherwise.

### GetAgentNameOk

`func (o *PartnerEventResendEvent) GetAgentNameOk() (*string, bool)`

GetAgentNameOk returns a tuple with the AgentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentName

`func (o *PartnerEventResendEvent) SetAgentName(v string)`

SetAgentName sets AgentName field to given value.


### SetAgentNameNil

`func (o *PartnerEventResendEvent) SetAgentNameNil(b bool)`

 SetAgentNameNil sets the value for AgentName to be an explicit nil

### UnsetAgentName
`func (o *PartnerEventResendEvent) UnsetAgentName()`

UnsetAgentName ensures that no value is present for AgentName, not even an explicit nil
### GetAttempts

`func (o *PartnerEventResendEvent) GetAttempts() int32`

GetAttempts returns the Attempts field if non-nil, zero value otherwise.

### GetAttemptsOk

`func (o *PartnerEventResendEvent) GetAttemptsOk() (*int32, bool)`

GetAttemptsOk returns a tuple with the Attempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttempts

`func (o *PartnerEventResendEvent) SetAttempts(v int32)`

SetAttempts sets Attempts field to given value.


### GetCreatedAt

`func (o *PartnerEventResendEvent) GetCreatedAt() float32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *PartnerEventResendEvent) GetCreatedAtOk() (*float32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *PartnerEventResendEvent) SetCreatedAt(v float32)`

SetCreatedAt sets CreatedAt field to given value.


### GetDeliveredAt

`func (o *PartnerEventResendEvent) GetDeliveredAt() float32`

GetDeliveredAt returns the DeliveredAt field if non-nil, zero value otherwise.

### GetDeliveredAtOk

`func (o *PartnerEventResendEvent) GetDeliveredAtOk() (*float32, bool)`

GetDeliveredAtOk returns a tuple with the DeliveredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveredAt

`func (o *PartnerEventResendEvent) SetDeliveredAt(v float32)`

SetDeliveredAt sets DeliveredAt field to given value.


### SetDeliveredAtNil

`func (o *PartnerEventResendEvent) SetDeliveredAtNil(b bool)`

 SetDeliveredAtNil sets the value for DeliveredAt to be an explicit nil

### UnsetDeliveredAt
`func (o *PartnerEventResendEvent) UnsetDeliveredAt()`

UnsetDeliveredAt ensures that no value is present for DeliveredAt, not even an explicit nil
### GetId

`func (o *PartnerEventResendEvent) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PartnerEventResendEvent) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PartnerEventResendEvent) SetId(v string)`

SetId sets Id field to given value.


### GetLastError

`func (o *PartnerEventResendEvent) GetLastError() string`

GetLastError returns the LastError field if non-nil, zero value otherwise.

### GetLastErrorOk

`func (o *PartnerEventResendEvent) GetLastErrorOk() (*string, bool)`

GetLastErrorOk returns a tuple with the LastError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastError

`func (o *PartnerEventResendEvent) SetLastError(v string)`

SetLastError sets LastError field to given value.


### SetLastErrorNil

`func (o *PartnerEventResendEvent) SetLastErrorNil(b bool)`

 SetLastErrorNil sets the value for LastError to be an explicit nil

### UnsetLastError
`func (o *PartnerEventResendEvent) UnsetLastError()`

UnsetLastError ensures that no value is present for LastError, not even an explicit nil
### GetLastStatusCode

`func (o *PartnerEventResendEvent) GetLastStatusCode() int32`

GetLastStatusCode returns the LastStatusCode field if non-nil, zero value otherwise.

### GetLastStatusCodeOk

`func (o *PartnerEventResendEvent) GetLastStatusCodeOk() (*int32, bool)`

GetLastStatusCodeOk returns a tuple with the LastStatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastStatusCode

`func (o *PartnerEventResendEvent) SetLastStatusCode(v int32)`

SetLastStatusCode sets LastStatusCode field to given value.


### SetLastStatusCodeNil

`func (o *PartnerEventResendEvent) SetLastStatusCodeNil(b bool)`

 SetLastStatusCodeNil sets the value for LastStatusCode to be an explicit nil

### UnsetLastStatusCode
`func (o *PartnerEventResendEvent) UnsetLastStatusCode()`

UnsetLastStatusCode ensures that no value is present for LastStatusCode, not even an explicit nil
### GetMaxAttempts

`func (o *PartnerEventResendEvent) GetMaxAttempts() int32`

GetMaxAttempts returns the MaxAttempts field if non-nil, zero value otherwise.

### GetMaxAttemptsOk

`func (o *PartnerEventResendEvent) GetMaxAttemptsOk() (*int32, bool)`

GetMaxAttemptsOk returns a tuple with the MaxAttempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAttempts

`func (o *PartnerEventResendEvent) SetMaxAttempts(v int32)`

SetMaxAttempts sets MaxAttempts field to given value.


### GetMode

`func (o *PartnerEventResendEvent) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *PartnerEventResendEvent) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *PartnerEventResendEvent) SetMode(v string)`

SetMode sets Mode field to given value.


### GetNextAttemptAt

`func (o *PartnerEventResendEvent) GetNextAttemptAt() float32`

GetNextAttemptAt returns the NextAttemptAt field if non-nil, zero value otherwise.

### GetNextAttemptAtOk

`func (o *PartnerEventResendEvent) GetNextAttemptAtOk() (*float32, bool)`

GetNextAttemptAtOk returns a tuple with the NextAttemptAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextAttemptAt

`func (o *PartnerEventResendEvent) SetNextAttemptAt(v float32)`

SetNextAttemptAt sets NextAttemptAt field to given value.


### SetNextAttemptAtNil

`func (o *PartnerEventResendEvent) SetNextAttemptAtNil(b bool)`

 SetNextAttemptAtNil sets the value for NextAttemptAt to be an explicit nil

### UnsetNextAttemptAt
`func (o *PartnerEventResendEvent) UnsetNextAttemptAt()`

UnsetNextAttemptAt ensures that no value is present for NextAttemptAt, not even an explicit nil
### GetPayload

`func (o *PartnerEventResendEvent) GetPayload() PartnerEventDetailPayload`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *PartnerEventResendEvent) GetPayloadOk() (*PartnerEventDetailPayload, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *PartnerEventResendEvent) SetPayload(v PartnerEventDetailPayload)`

SetPayload sets Payload field to given value.


### GetStatus

`func (o *PartnerEventResendEvent) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PartnerEventResendEvent) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PartnerEventResendEvent) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetType

`func (o *PartnerEventResendEvent) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PartnerEventResendEvent) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PartnerEventResendEvent) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


