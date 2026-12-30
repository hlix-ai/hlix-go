# WhatYouMissedProjectsInnerRowsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CycleId** | Pointer to **string** |  | [optional]
**Detail** | Pointer to **interface{}** |  | [optional]
**GroupKey** | **string** |  |
**Id** | **string** |  |
**Importance** | **string** | Never &#x60;routine&#x60; or &#x60;progress&#x60; in this list. |
**Repeats** | Pointer to **float32** |  | [optional]
**Status** | **string** |  |
**StepId** | **string** | What happened, as the chat&#39;s timeline names it (&#x60;project-merged&#x60;, &#x60;project-cycleNeedsDecision&#x60;, ...). |
**Timestamp** | **float32** | When it happened, ms since the epoch. |

## Methods

### NewWhatYouMissedProjectsInnerRowsInner

`func NewWhatYouMissedProjectsInnerRowsInner(groupKey string, id string, importance string, status string, stepId string, timestamp float32, ) *WhatYouMissedProjectsInnerRowsInner`

NewWhatYouMissedProjectsInnerRowsInner instantiates a new WhatYouMissedProjectsInnerRowsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWhatYouMissedProjectsInnerRowsInnerWithDefaults

`func NewWhatYouMissedProjectsInnerRowsInnerWithDefaults() *WhatYouMissedProjectsInnerRowsInner`

NewWhatYouMissedProjectsInnerRowsInnerWithDefaults instantiates a new WhatYouMissedProjectsInnerRowsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCycleId

`func (o *WhatYouMissedProjectsInnerRowsInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *WhatYouMissedProjectsInnerRowsInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.

### HasCycleId

`func (o *WhatYouMissedProjectsInnerRowsInner) HasCycleId() bool`

HasCycleId returns a boolean if a field has been set.

### GetDetail

`func (o *WhatYouMissedProjectsInnerRowsInner) GetDetail() interface{}`

GetDetail returns the Detail field if non-nil, zero value otherwise.

### GetDetailOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetDetailOk() (*interface{}, bool)`

GetDetailOk returns a tuple with the Detail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetail

`func (o *WhatYouMissedProjectsInnerRowsInner) SetDetail(v interface{})`

SetDetail sets Detail field to given value.

### HasDetail

`func (o *WhatYouMissedProjectsInnerRowsInner) HasDetail() bool`

HasDetail returns a boolean if a field has been set.

### SetDetailNil

`func (o *WhatYouMissedProjectsInnerRowsInner) SetDetailNil(b bool)`

 SetDetailNil sets the value for Detail to be an explicit nil

### UnsetDetail
`func (o *WhatYouMissedProjectsInnerRowsInner) UnsetDetail()`

UnsetDetail ensures that no value is present for Detail, not even an explicit nil
### GetGroupKey

`func (o *WhatYouMissedProjectsInnerRowsInner) GetGroupKey() string`

GetGroupKey returns the GroupKey field if non-nil, zero value otherwise.

### GetGroupKeyOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetGroupKeyOk() (*string, bool)`

GetGroupKeyOk returns a tuple with the GroupKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupKey

`func (o *WhatYouMissedProjectsInnerRowsInner) SetGroupKey(v string)`

SetGroupKey sets GroupKey field to given value.


### GetId

`func (o *WhatYouMissedProjectsInnerRowsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WhatYouMissedProjectsInnerRowsInner) SetId(v string)`

SetId sets Id field to given value.


### GetImportance

`func (o *WhatYouMissedProjectsInnerRowsInner) GetImportance() string`

GetImportance returns the Importance field if non-nil, zero value otherwise.

### GetImportanceOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetImportanceOk() (*string, bool)`

GetImportanceOk returns a tuple with the Importance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImportance

`func (o *WhatYouMissedProjectsInnerRowsInner) SetImportance(v string)`

SetImportance sets Importance field to given value.


### GetRepeats

`func (o *WhatYouMissedProjectsInnerRowsInner) GetRepeats() float32`

GetRepeats returns the Repeats field if non-nil, zero value otherwise.

### GetRepeatsOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetRepeatsOk() (*float32, bool)`

GetRepeatsOk returns a tuple with the Repeats field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepeats

`func (o *WhatYouMissedProjectsInnerRowsInner) SetRepeats(v float32)`

SetRepeats sets Repeats field to given value.

### HasRepeats

`func (o *WhatYouMissedProjectsInnerRowsInner) HasRepeats() bool`

HasRepeats returns a boolean if a field has been set.

### GetStatus

`func (o *WhatYouMissedProjectsInnerRowsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *WhatYouMissedProjectsInnerRowsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetStepId

`func (o *WhatYouMissedProjectsInnerRowsInner) GetStepId() string`

GetStepId returns the StepId field if non-nil, zero value otherwise.

### GetStepIdOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetStepIdOk() (*string, bool)`

GetStepIdOk returns a tuple with the StepId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStepId

`func (o *WhatYouMissedProjectsInnerRowsInner) SetStepId(v string)`

SetStepId sets StepId field to given value.


### GetTimestamp

`func (o *WhatYouMissedProjectsInnerRowsInner) GetTimestamp() float32`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *WhatYouMissedProjectsInnerRowsInner) GetTimestampOk() (*float32, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *WhatYouMissedProjectsInnerRowsInner) SetTimestamp(v float32)`

SetTimestamp sets Timestamp field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


