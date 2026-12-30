# AutomationRunsResponseItemsInner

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

### NewAutomationRunsResponseItemsInner

`func NewAutomationRunsResponseItemsInner(automationId string, createdAt time.Time, event map[string]interface{}, id string, position int32, reason NullableString, revision int32, status string, steps []AutomationRunResponseStepsInner, updatedAt time.Time, ) *AutomationRunsResponseItemsInner`

NewAutomationRunsResponseItemsInner instantiates a new AutomationRunsResponseItemsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationRunsResponseItemsInnerWithDefaults

`func NewAutomationRunsResponseItemsInnerWithDefaults() *AutomationRunsResponseItemsInner`

NewAutomationRunsResponseItemsInnerWithDefaults instantiates a new AutomationRunsResponseItemsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutomationId

`func (o *AutomationRunsResponseItemsInner) GetAutomationId() string`

GetAutomationId returns the AutomationId field if non-nil, zero value otherwise.

### GetAutomationIdOk

`func (o *AutomationRunsResponseItemsInner) GetAutomationIdOk() (*string, bool)`

GetAutomationIdOk returns a tuple with the AutomationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomationId

`func (o *AutomationRunsResponseItemsInner) SetAutomationId(v string)`

SetAutomationId sets AutomationId field to given value.


### GetCreatedAt

`func (o *AutomationRunsResponseItemsInner) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AutomationRunsResponseItemsInner) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AutomationRunsResponseItemsInner) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetEvent

`func (o *AutomationRunsResponseItemsInner) GetEvent() map[string]interface{}`

GetEvent returns the Event field if non-nil, zero value otherwise.

### GetEventOk

`func (o *AutomationRunsResponseItemsInner) GetEventOk() (*map[string]interface{}, bool)`

GetEventOk returns a tuple with the Event field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvent

`func (o *AutomationRunsResponseItemsInner) SetEvent(v map[string]interface{})`

SetEvent sets Event field to given value.


### GetId

`func (o *AutomationRunsResponseItemsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutomationRunsResponseItemsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutomationRunsResponseItemsInner) SetId(v string)`

SetId sets Id field to given value.


### GetPosition

`func (o *AutomationRunsResponseItemsInner) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *AutomationRunsResponseItemsInner) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *AutomationRunsResponseItemsInner) SetPosition(v int32)`

SetPosition sets Position field to given value.


### GetReason

`func (o *AutomationRunsResponseItemsInner) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *AutomationRunsResponseItemsInner) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *AutomationRunsResponseItemsInner) SetReason(v string)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *AutomationRunsResponseItemsInner) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *AutomationRunsResponseItemsInner) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil
### GetRevision

`func (o *AutomationRunsResponseItemsInner) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *AutomationRunsResponseItemsInner) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *AutomationRunsResponseItemsInner) SetRevision(v int32)`

SetRevision sets Revision field to given value.


### GetStatus

`func (o *AutomationRunsResponseItemsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AutomationRunsResponseItemsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AutomationRunsResponseItemsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetSteps

`func (o *AutomationRunsResponseItemsInner) GetSteps() []AutomationRunResponseStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *AutomationRunsResponseItemsInner) GetStepsOk() (*[]AutomationRunResponseStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *AutomationRunsResponseItemsInner) SetSteps(v []AutomationRunResponseStepsInner)`

SetSteps sets Steps field to given value.


### GetUpdatedAt

`func (o *AutomationRunsResponseItemsInner) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *AutomationRunsResponseItemsInner) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *AutomationRunsResponseItemsInner) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


