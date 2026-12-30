# CanvasCommentPageCommentsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Attachments** | [**[]CanvasCommentPageCommentsInnerAttachmentsInner**](CanvasCommentPageCommentsInnerAttachmentsInner.md) |  |
**AuthorId** | **NullableString** |  |
**Body** | **string** |  |
**CreatedAt** | **string** |  |
**Cycle** | [**NullableCanvasCommentPageCommentsInnerCycle**](CanvasCommentPageCommentsInnerCycle.md) |  |
**ElementHint** | [**NullableCanvasCommentPageCommentsInnerElementHint**](CanvasCommentPageCommentsInnerElementHint.md) |  |
**Id** | **string** |  |
**PageRoute** | **string** |  |
**Resolved** | **bool** |  |
**ResolvedAt** | **NullableString** |  |
**Status** | **string** |  |
**TaskId** | **NullableString** |  |
**X** | **float32** |  |
**Y** | **float32** |  |

## Methods

### NewCanvasCommentPageCommentsInner

`func NewCanvasCommentPageCommentsInner(attachments []CanvasCommentPageCommentsInnerAttachmentsInner, authorId NullableString, body string, createdAt string, cycle NullableCanvasCommentPageCommentsInnerCycle, elementHint NullableCanvasCommentPageCommentsInnerElementHint, id string, pageRoute string, resolved bool, resolvedAt NullableString, status string, taskId NullableString, x float32, y float32, ) *CanvasCommentPageCommentsInner`

NewCanvasCommentPageCommentsInner instantiates a new CanvasCommentPageCommentsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCanvasCommentPageCommentsInnerWithDefaults

`func NewCanvasCommentPageCommentsInnerWithDefaults() *CanvasCommentPageCommentsInner`

NewCanvasCommentPageCommentsInnerWithDefaults instantiates a new CanvasCommentPageCommentsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAttachments

`func (o *CanvasCommentPageCommentsInner) GetAttachments() []CanvasCommentPageCommentsInnerAttachmentsInner`

GetAttachments returns the Attachments field if non-nil, zero value otherwise.

### GetAttachmentsOk

`func (o *CanvasCommentPageCommentsInner) GetAttachmentsOk() (*[]CanvasCommentPageCommentsInnerAttachmentsInner, bool)`

GetAttachmentsOk returns a tuple with the Attachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachments

`func (o *CanvasCommentPageCommentsInner) SetAttachments(v []CanvasCommentPageCommentsInnerAttachmentsInner)`

SetAttachments sets Attachments field to given value.


### GetAuthorId

`func (o *CanvasCommentPageCommentsInner) GetAuthorId() string`

GetAuthorId returns the AuthorId field if non-nil, zero value otherwise.

### GetAuthorIdOk

`func (o *CanvasCommentPageCommentsInner) GetAuthorIdOk() (*string, bool)`

GetAuthorIdOk returns a tuple with the AuthorId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorId

`func (o *CanvasCommentPageCommentsInner) SetAuthorId(v string)`

SetAuthorId sets AuthorId field to given value.


### SetAuthorIdNil

`func (o *CanvasCommentPageCommentsInner) SetAuthorIdNil(b bool)`

 SetAuthorIdNil sets the value for AuthorId to be an explicit nil

### UnsetAuthorId
`func (o *CanvasCommentPageCommentsInner) UnsetAuthorId()`

UnsetAuthorId ensures that no value is present for AuthorId, not even an explicit nil
### GetBody

`func (o *CanvasCommentPageCommentsInner) GetBody() string`

GetBody returns the Body field if non-nil, zero value otherwise.

### GetBodyOk

`func (o *CanvasCommentPageCommentsInner) GetBodyOk() (*string, bool)`

GetBodyOk returns a tuple with the Body field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBody

`func (o *CanvasCommentPageCommentsInner) SetBody(v string)`

SetBody sets Body field to given value.


### GetCreatedAt

`func (o *CanvasCommentPageCommentsInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CanvasCommentPageCommentsInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CanvasCommentPageCommentsInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCycle

`func (o *CanvasCommentPageCommentsInner) GetCycle() CanvasCommentPageCommentsInnerCycle`

GetCycle returns the Cycle field if non-nil, zero value otherwise.

### GetCycleOk

`func (o *CanvasCommentPageCommentsInner) GetCycleOk() (*CanvasCommentPageCommentsInnerCycle, bool)`

GetCycleOk returns a tuple with the Cycle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycle

`func (o *CanvasCommentPageCommentsInner) SetCycle(v CanvasCommentPageCommentsInnerCycle)`

SetCycle sets Cycle field to given value.


### SetCycleNil

`func (o *CanvasCommentPageCommentsInner) SetCycleNil(b bool)`

 SetCycleNil sets the value for Cycle to be an explicit nil

### UnsetCycle
`func (o *CanvasCommentPageCommentsInner) UnsetCycle()`

UnsetCycle ensures that no value is present for Cycle, not even an explicit nil
### GetElementHint

`func (o *CanvasCommentPageCommentsInner) GetElementHint() CanvasCommentPageCommentsInnerElementHint`

GetElementHint returns the ElementHint field if non-nil, zero value otherwise.

### GetElementHintOk

`func (o *CanvasCommentPageCommentsInner) GetElementHintOk() (*CanvasCommentPageCommentsInnerElementHint, bool)`

GetElementHintOk returns a tuple with the ElementHint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetElementHint

`func (o *CanvasCommentPageCommentsInner) SetElementHint(v CanvasCommentPageCommentsInnerElementHint)`

SetElementHint sets ElementHint field to given value.


### SetElementHintNil

`func (o *CanvasCommentPageCommentsInner) SetElementHintNil(b bool)`

 SetElementHintNil sets the value for ElementHint to be an explicit nil

### UnsetElementHint
`func (o *CanvasCommentPageCommentsInner) UnsetElementHint()`

UnsetElementHint ensures that no value is present for ElementHint, not even an explicit nil
### GetId

`func (o *CanvasCommentPageCommentsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CanvasCommentPageCommentsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CanvasCommentPageCommentsInner) SetId(v string)`

SetId sets Id field to given value.


### GetPageRoute

`func (o *CanvasCommentPageCommentsInner) GetPageRoute() string`

GetPageRoute returns the PageRoute field if non-nil, zero value otherwise.

### GetPageRouteOk

`func (o *CanvasCommentPageCommentsInner) GetPageRouteOk() (*string, bool)`

GetPageRouteOk returns a tuple with the PageRoute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageRoute

`func (o *CanvasCommentPageCommentsInner) SetPageRoute(v string)`

SetPageRoute sets PageRoute field to given value.


### GetResolved

`func (o *CanvasCommentPageCommentsInner) GetResolved() bool`

GetResolved returns the Resolved field if non-nil, zero value otherwise.

### GetResolvedOk

`func (o *CanvasCommentPageCommentsInner) GetResolvedOk() (*bool, bool)`

GetResolvedOk returns a tuple with the Resolved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolved

`func (o *CanvasCommentPageCommentsInner) SetResolved(v bool)`

SetResolved sets Resolved field to given value.


### GetResolvedAt

`func (o *CanvasCommentPageCommentsInner) GetResolvedAt() string`

GetResolvedAt returns the ResolvedAt field if non-nil, zero value otherwise.

### GetResolvedAtOk

`func (o *CanvasCommentPageCommentsInner) GetResolvedAtOk() (*string, bool)`

GetResolvedAtOk returns a tuple with the ResolvedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolvedAt

`func (o *CanvasCommentPageCommentsInner) SetResolvedAt(v string)`

SetResolvedAt sets ResolvedAt field to given value.


### SetResolvedAtNil

`func (o *CanvasCommentPageCommentsInner) SetResolvedAtNil(b bool)`

 SetResolvedAtNil sets the value for ResolvedAt to be an explicit nil

### UnsetResolvedAt
`func (o *CanvasCommentPageCommentsInner) UnsetResolvedAt()`

UnsetResolvedAt ensures that no value is present for ResolvedAt, not even an explicit nil
### GetStatus

`func (o *CanvasCommentPageCommentsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CanvasCommentPageCommentsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CanvasCommentPageCommentsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTaskId

`func (o *CanvasCommentPageCommentsInner) GetTaskId() string`

GetTaskId returns the TaskId field if non-nil, zero value otherwise.

### GetTaskIdOk

`func (o *CanvasCommentPageCommentsInner) GetTaskIdOk() (*string, bool)`

GetTaskIdOk returns a tuple with the TaskId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskId

`func (o *CanvasCommentPageCommentsInner) SetTaskId(v string)`

SetTaskId sets TaskId field to given value.


### SetTaskIdNil

`func (o *CanvasCommentPageCommentsInner) SetTaskIdNil(b bool)`

 SetTaskIdNil sets the value for TaskId to be an explicit nil

### UnsetTaskId
`func (o *CanvasCommentPageCommentsInner) UnsetTaskId()`

UnsetTaskId ensures that no value is present for TaskId, not even an explicit nil
### GetX

`func (o *CanvasCommentPageCommentsInner) GetX() float32`

GetX returns the X field if non-nil, zero value otherwise.

### GetXOk

`func (o *CanvasCommentPageCommentsInner) GetXOk() (*float32, bool)`

GetXOk returns a tuple with the X field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetX

`func (o *CanvasCommentPageCommentsInner) SetX(v float32)`

SetX sets X field to given value.


### GetY

`func (o *CanvasCommentPageCommentsInner) GetY() float32`

GetY returns the Y field if non-nil, zero value otherwise.

### GetYOk

`func (o *CanvasCommentPageCommentsInner) GetYOk() (*float32, bool)`

GetYOk returns a tuple with the Y field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetY

`func (o *CanvasCommentPageCommentsInner) SetY(v float32)`

SetY sets Y field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


