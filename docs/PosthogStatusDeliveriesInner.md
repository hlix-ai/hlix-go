# PosthogStatusDeliveriesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EventId** | **string** |  |
**IssueId** | **string** |  |
**IssueUrl** | **string** |  |
**OccurredAt** | **time.Time** |  |
**Transition** | **string** |  |
**Work** | [**[]PosthogStatusDeliveriesInnerWorkInner**](PosthogStatusDeliveriesInnerWorkInner.md) | What the project&#39;s automations started for this delivery: the request each filed and the cycle the project manager made of it. |

## Methods

### NewPosthogStatusDeliveriesInner

`func NewPosthogStatusDeliveriesInner(eventId string, issueId string, issueUrl string, occurredAt time.Time, transition string, work []PosthogStatusDeliveriesInnerWorkInner, ) *PosthogStatusDeliveriesInner`

NewPosthogStatusDeliveriesInner instantiates a new PosthogStatusDeliveriesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPosthogStatusDeliveriesInnerWithDefaults

`func NewPosthogStatusDeliveriesInnerWithDefaults() *PosthogStatusDeliveriesInner`

NewPosthogStatusDeliveriesInnerWithDefaults instantiates a new PosthogStatusDeliveriesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEventId

`func (o *PosthogStatusDeliveriesInner) GetEventId() string`

GetEventId returns the EventId field if non-nil, zero value otherwise.

### GetEventIdOk

`func (o *PosthogStatusDeliveriesInner) GetEventIdOk() (*string, bool)`

GetEventIdOk returns a tuple with the EventId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventId

`func (o *PosthogStatusDeliveriesInner) SetEventId(v string)`

SetEventId sets EventId field to given value.


### GetIssueId

`func (o *PosthogStatusDeliveriesInner) GetIssueId() string`

GetIssueId returns the IssueId field if non-nil, zero value otherwise.

### GetIssueIdOk

`func (o *PosthogStatusDeliveriesInner) GetIssueIdOk() (*string, bool)`

GetIssueIdOk returns a tuple with the IssueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssueId

`func (o *PosthogStatusDeliveriesInner) SetIssueId(v string)`

SetIssueId sets IssueId field to given value.


### GetIssueUrl

`func (o *PosthogStatusDeliveriesInner) GetIssueUrl() string`

GetIssueUrl returns the IssueUrl field if non-nil, zero value otherwise.

### GetIssueUrlOk

`func (o *PosthogStatusDeliveriesInner) GetIssueUrlOk() (*string, bool)`

GetIssueUrlOk returns a tuple with the IssueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssueUrl

`func (o *PosthogStatusDeliveriesInner) SetIssueUrl(v string)`

SetIssueUrl sets IssueUrl field to given value.


### GetOccurredAt

`func (o *PosthogStatusDeliveriesInner) GetOccurredAt() time.Time`

GetOccurredAt returns the OccurredAt field if non-nil, zero value otherwise.

### GetOccurredAtOk

`func (o *PosthogStatusDeliveriesInner) GetOccurredAtOk() (*time.Time, bool)`

GetOccurredAtOk returns a tuple with the OccurredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOccurredAt

`func (o *PosthogStatusDeliveriesInner) SetOccurredAt(v time.Time)`

SetOccurredAt sets OccurredAt field to given value.


### GetTransition

`func (o *PosthogStatusDeliveriesInner) GetTransition() string`

GetTransition returns the Transition field if non-nil, zero value otherwise.

### GetTransitionOk

`func (o *PosthogStatusDeliveriesInner) GetTransitionOk() (*string, bool)`

GetTransitionOk returns a tuple with the Transition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransition

`func (o *PosthogStatusDeliveriesInner) SetTransition(v string)`

SetTransition sets Transition field to given value.


### GetWork

`func (o *PosthogStatusDeliveriesInner) GetWork() []PosthogStatusDeliveriesInnerWorkInner`

GetWork returns the Work field if non-nil, zero value otherwise.

### GetWorkOk

`func (o *PosthogStatusDeliveriesInner) GetWorkOk() (*[]PosthogStatusDeliveriesInnerWorkInner, bool)`

GetWorkOk returns a tuple with the Work field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWork

`func (o *PosthogStatusDeliveriesInner) SetWork(v []PosthogStatusDeliveriesInnerWorkInner)`

SetWork sets Work field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


