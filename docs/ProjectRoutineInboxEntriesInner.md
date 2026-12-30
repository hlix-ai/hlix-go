# ProjectRoutineInboxEntriesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Audience** | **string** |  |
**Body** | **string** |  |
**CreatedAt** | **float32** |  |
**CycleId** | Pointer to **string** |  | [optional]
**DismissedAt** | Pointer to **float32** |  | [optional]
**Id** | **string** |  |
**Kind** | **string** |  |
**Metadata** | Pointer to **map[string]interface{}** |  | [optional]
**Priority** | **string** |  |
**PromotedAt** | Pointer to **float32** |  | [optional]
**PromotedOperationId** | Pointer to **string** |  | [optional]
**ScheduleId** | Pointer to **string** |  | [optional]
**State** | **string** |  |
**Summary** | **string** |  |
**Title** | **string** |  |

## Methods

### NewProjectRoutineInboxEntriesInner

`func NewProjectRoutineInboxEntriesInner(audience string, body string, createdAt float32, id string, kind string, priority string, state string, summary string, title string, ) *ProjectRoutineInboxEntriesInner`

NewProjectRoutineInboxEntriesInner instantiates a new ProjectRoutineInboxEntriesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectRoutineInboxEntriesInnerWithDefaults

`func NewProjectRoutineInboxEntriesInnerWithDefaults() *ProjectRoutineInboxEntriesInner`

NewProjectRoutineInboxEntriesInnerWithDefaults instantiates a new ProjectRoutineInboxEntriesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAudience

`func (o *ProjectRoutineInboxEntriesInner) GetAudience() string`

GetAudience returns the Audience field if non-nil, zero value otherwise.

### GetAudienceOk

`func (o *ProjectRoutineInboxEntriesInner) GetAudienceOk() (*string, bool)`

GetAudienceOk returns a tuple with the Audience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudience

`func (o *ProjectRoutineInboxEntriesInner) SetAudience(v string)`

SetAudience sets Audience field to given value.


### GetBody

`func (o *ProjectRoutineInboxEntriesInner) GetBody() string`

GetBody returns the Body field if non-nil, zero value otherwise.

### GetBodyOk

`func (o *ProjectRoutineInboxEntriesInner) GetBodyOk() (*string, bool)`

GetBodyOk returns a tuple with the Body field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBody

`func (o *ProjectRoutineInboxEntriesInner) SetBody(v string)`

SetBody sets Body field to given value.


### GetCreatedAt

`func (o *ProjectRoutineInboxEntriesInner) GetCreatedAt() float32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ProjectRoutineInboxEntriesInner) GetCreatedAtOk() (*float32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ProjectRoutineInboxEntriesInner) SetCreatedAt(v float32)`

SetCreatedAt sets CreatedAt field to given value.


### GetCycleId

`func (o *ProjectRoutineInboxEntriesInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *ProjectRoutineInboxEntriesInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *ProjectRoutineInboxEntriesInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.

### HasCycleId

`func (o *ProjectRoutineInboxEntriesInner) HasCycleId() bool`

HasCycleId returns a boolean if a field has been set.

### GetDismissedAt

`func (o *ProjectRoutineInboxEntriesInner) GetDismissedAt() float32`

GetDismissedAt returns the DismissedAt field if non-nil, zero value otherwise.

### GetDismissedAtOk

`func (o *ProjectRoutineInboxEntriesInner) GetDismissedAtOk() (*float32, bool)`

GetDismissedAtOk returns a tuple with the DismissedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDismissedAt

`func (o *ProjectRoutineInboxEntriesInner) SetDismissedAt(v float32)`

SetDismissedAt sets DismissedAt field to given value.

### HasDismissedAt

`func (o *ProjectRoutineInboxEntriesInner) HasDismissedAt() bool`

HasDismissedAt returns a boolean if a field has been set.

### GetId

`func (o *ProjectRoutineInboxEntriesInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectRoutineInboxEntriesInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectRoutineInboxEntriesInner) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *ProjectRoutineInboxEntriesInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ProjectRoutineInboxEntriesInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ProjectRoutineInboxEntriesInner) SetKind(v string)`

SetKind sets Kind field to given value.


### GetMetadata

`func (o *ProjectRoutineInboxEntriesInner) GetMetadata() map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *ProjectRoutineInboxEntriesInner) GetMetadataOk() (*map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *ProjectRoutineInboxEntriesInner) SetMetadata(v map[string]interface{})`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *ProjectRoutineInboxEntriesInner) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetPriority

`func (o *ProjectRoutineInboxEntriesInner) GetPriority() string`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *ProjectRoutineInboxEntriesInner) GetPriorityOk() (*string, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *ProjectRoutineInboxEntriesInner) SetPriority(v string)`

SetPriority sets Priority field to given value.


### GetPromotedAt

`func (o *ProjectRoutineInboxEntriesInner) GetPromotedAt() float32`

GetPromotedAt returns the PromotedAt field if non-nil, zero value otherwise.

### GetPromotedAtOk

`func (o *ProjectRoutineInboxEntriesInner) GetPromotedAtOk() (*float32, bool)`

GetPromotedAtOk returns a tuple with the PromotedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromotedAt

`func (o *ProjectRoutineInboxEntriesInner) SetPromotedAt(v float32)`

SetPromotedAt sets PromotedAt field to given value.

### HasPromotedAt

`func (o *ProjectRoutineInboxEntriesInner) HasPromotedAt() bool`

HasPromotedAt returns a boolean if a field has been set.

### GetPromotedOperationId

`func (o *ProjectRoutineInboxEntriesInner) GetPromotedOperationId() string`

GetPromotedOperationId returns the PromotedOperationId field if non-nil, zero value otherwise.

### GetPromotedOperationIdOk

`func (o *ProjectRoutineInboxEntriesInner) GetPromotedOperationIdOk() (*string, bool)`

GetPromotedOperationIdOk returns a tuple with the PromotedOperationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromotedOperationId

`func (o *ProjectRoutineInboxEntriesInner) SetPromotedOperationId(v string)`

SetPromotedOperationId sets PromotedOperationId field to given value.

### HasPromotedOperationId

`func (o *ProjectRoutineInboxEntriesInner) HasPromotedOperationId() bool`

HasPromotedOperationId returns a boolean if a field has been set.

### GetScheduleId

`func (o *ProjectRoutineInboxEntriesInner) GetScheduleId() string`

GetScheduleId returns the ScheduleId field if non-nil, zero value otherwise.

### GetScheduleIdOk

`func (o *ProjectRoutineInboxEntriesInner) GetScheduleIdOk() (*string, bool)`

GetScheduleIdOk returns a tuple with the ScheduleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduleId

`func (o *ProjectRoutineInboxEntriesInner) SetScheduleId(v string)`

SetScheduleId sets ScheduleId field to given value.

### HasScheduleId

`func (o *ProjectRoutineInboxEntriesInner) HasScheduleId() bool`

HasScheduleId returns a boolean if a field has been set.

### GetState

`func (o *ProjectRoutineInboxEntriesInner) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ProjectRoutineInboxEntriesInner) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ProjectRoutineInboxEntriesInner) SetState(v string)`

SetState sets State field to given value.


### GetSummary

`func (o *ProjectRoutineInboxEntriesInner) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *ProjectRoutineInboxEntriesInner) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *ProjectRoutineInboxEntriesInner) SetSummary(v string)`

SetSummary sets Summary field to given value.


### GetTitle

`func (o *ProjectRoutineInboxEntriesInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ProjectRoutineInboxEntriesInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ProjectRoutineInboxEntriesInner) SetTitle(v string)`

SetTitle sets Title field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


