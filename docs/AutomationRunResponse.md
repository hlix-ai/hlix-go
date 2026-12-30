# AutomationRunResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutomationId** | **string** |  |
**CreatedAt** | **time.Time** |  |
**Event** | **map[string]interface{}** |  |
**Id** | **string** |  |
**Position** | **int32** |  |
**Reason** | **NullableString** |  |
**Revision** | **int32** |  |
**Status** | **string** |  |
**Steps** | [**[]AutomationRunResponseStepsInner**](AutomationRunResponseStepsInner.md) |  |
**UpdatedAt** | **time.Time** |  |

## Methods

### NewAutomationRunResponse

`func NewAutomationRunResponse(automationId string, createdAt time.Time, event map[string]interface{}, id string, position int32, reason NullableString, revision int32, status string, steps []AutomationRunResponseStepsInner, updatedAt time.Time, ) *AutomationRunResponse`

NewAutomationRunResponse instantiates a new AutomationRunResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationRunResponseWithDefaults

`func NewAutomationRunResponseWithDefaults() *AutomationRunResponse`

NewAutomationRunResponseWithDefaults instantiates a new AutomationRunResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutomationId

`func (o *AutomationRunResponse) GetAutomationId() string`

GetAutomationId returns the AutomationId field if non-nil, zero value otherwise.

### GetAutomationIdOk

`func (o *AutomationRunResponse) GetAutomationIdOk() (*string, bool)`

GetAutomationIdOk returns a tuple with the AutomationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomationId

`func (o *AutomationRunResponse) SetAutomationId(v string)`

SetAutomationId sets AutomationId field to given value.


### GetCreatedAt

`func (o *AutomationRunResponse) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AutomationRunResponse) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AutomationRunResponse) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetEvent

`func (o *AutomationRunResponse) GetEvent() map[string]interface{}`

GetEvent returns the Event field if non-nil, zero value otherwise.

### GetEventOk

`func (o *AutomationRunResponse) GetEventOk() (*map[string]interface{}, bool)`

GetEventOk returns a tuple with the Event field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvent

`func (o *AutomationRunResponse) SetEvent(v map[string]interface{})`

SetEvent sets Event field to given value.


### GetId

`func (o *AutomationRunResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutomationRunResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutomationRunResponse) SetId(v string)`

SetId sets Id field to given value.


### GetPosition

`func (o *AutomationRunResponse) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *AutomationRunResponse) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *AutomationRunResponse) SetPosition(v int32)`

SetPosition sets Position field to given value.


### GetReason

`func (o *AutomationRunResponse) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *AutomationRunResponse) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *AutomationRunResponse) SetReason(v string)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *AutomationRunResponse) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *AutomationRunResponse) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil
### GetRevision

`func (o *AutomationRunResponse) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *AutomationRunResponse) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *AutomationRunResponse) SetRevision(v int32)`

SetRevision sets Revision field to given value.


### GetStatus

`func (o *AutomationRunResponse) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AutomationRunResponse) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AutomationRunResponse) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetSteps

`func (o *AutomationRunResponse) GetSteps() []AutomationRunResponseStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *AutomationRunResponse) GetStepsOk() (*[]AutomationRunResponseStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *AutomationRunResponse) SetSteps(v []AutomationRunResponseStepsInner)`

SetSteps sets Steps field to given value.


### GetUpdatedAt

`func (o *AutomationRunResponse) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *AutomationRunResponse) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *AutomationRunResponse) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


