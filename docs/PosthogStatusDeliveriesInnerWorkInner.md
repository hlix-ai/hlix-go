# PosthogStatusDeliveriesInnerWorkInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutomationId** | **string** |  |
**AutomationName** | **string** |  |
**Cycle** | [**NullablePosthogStatusDeliveriesInnerWorkInnerCycle**](PosthogStatusDeliveriesInnerWorkInnerCycle.md) |  |
**RequestId** | **NullableString** |  |
**Skipped** | **NullableString** | Why the delivery filed no request of its own: it joined a waiting delivery of the same issue, or the automation already had its most deliveries waiting. |
**Status** | **string** |  |

## Methods

### NewPosthogStatusDeliveriesInnerWorkInner

`func NewPosthogStatusDeliveriesInnerWorkInner(automationId string, automationName string, cycle NullablePosthogStatusDeliveriesInnerWorkInnerCycle, requestId NullableString, skipped NullableString, status string, ) *PosthogStatusDeliveriesInnerWorkInner`

NewPosthogStatusDeliveriesInnerWorkInner instantiates a new PosthogStatusDeliveriesInnerWorkInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPosthogStatusDeliveriesInnerWorkInnerWithDefaults

`func NewPosthogStatusDeliveriesInnerWorkInnerWithDefaults() *PosthogStatusDeliveriesInnerWorkInner`

NewPosthogStatusDeliveriesInnerWorkInnerWithDefaults instantiates a new PosthogStatusDeliveriesInnerWorkInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutomationId

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetAutomationId() string`

GetAutomationId returns the AutomationId field if non-nil, zero value otherwise.

### GetAutomationIdOk

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetAutomationIdOk() (*string, bool)`

GetAutomationIdOk returns a tuple with the AutomationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomationId

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetAutomationId(v string)`

SetAutomationId sets AutomationId field to given value.


### GetAutomationName

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetAutomationName() string`

GetAutomationName returns the AutomationName field if non-nil, zero value otherwise.

### GetAutomationNameOk

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetAutomationNameOk() (*string, bool)`

GetAutomationNameOk returns a tuple with the AutomationName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomationName

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetAutomationName(v string)`

SetAutomationName sets AutomationName field to given value.


### GetCycle

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetCycle() PosthogStatusDeliveriesInnerWorkInnerCycle`

GetCycle returns the Cycle field if non-nil, zero value otherwise.

### GetCycleOk

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetCycleOk() (*PosthogStatusDeliveriesInnerWorkInnerCycle, bool)`

GetCycleOk returns a tuple with the Cycle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycle

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetCycle(v PosthogStatusDeliveriesInnerWorkInnerCycle)`

SetCycle sets Cycle field to given value.


### SetCycleNil

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetCycleNil(b bool)`

 SetCycleNil sets the value for Cycle to be an explicit nil

### UnsetCycle
`func (o *PosthogStatusDeliveriesInnerWorkInner) UnsetCycle()`

UnsetCycle ensures that no value is present for Cycle, not even an explicit nil
### GetRequestId

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.


### SetRequestIdNil

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetRequestIdNil(b bool)`

 SetRequestIdNil sets the value for RequestId to be an explicit nil

### UnsetRequestId
`func (o *PosthogStatusDeliveriesInnerWorkInner) UnsetRequestId()`

UnsetRequestId ensures that no value is present for RequestId, not even an explicit nil
### GetSkipped

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetSkipped() string`

GetSkipped returns the Skipped field if non-nil, zero value otherwise.

### GetSkippedOk

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetSkippedOk() (*string, bool)`

GetSkippedOk returns a tuple with the Skipped field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipped

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetSkipped(v string)`

SetSkipped sets Skipped field to given value.


### SetSkippedNil

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetSkippedNil(b bool)`

 SetSkippedNil sets the value for Skipped to be an explicit nil

### UnsetSkipped
`func (o *PosthogStatusDeliveriesInnerWorkInner) UnsetSkipped()`

UnsetSkipped ensures that no value is present for Skipped, not even an explicit nil
### GetStatus

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PosthogStatusDeliveriesInnerWorkInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PosthogStatusDeliveriesInnerWorkInner) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


