# ClientRequestListRequestsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApprovedRevision** | **NullableInt32** |  |
**Attachments** | [**[]ClientRequestDetailAttachmentsInner**](ClientRequestDetailAttachmentsInner.md) |  |
**CanApprove** | **bool** |  |
**CanPost** | **bool** |  |
**CanRespond** | **bool** |  |
**CreatedAt** | **string** |  |
**CurrentPlan** | [**NullableClientRequestDetailCurrentPlan**](ClientRequestDetailCurrentPlan.md) |  |
**CycleId** | **NullableString** |  |
**DeliverableId** | **NullableString** | The delivery made for the request&#39;s cycle, when the caller may open it |
**Id** | **string** |  |
**LastMessage** | [**NullableClientRequestListRequestsInnerLastMessage**](ClientRequestListRequestsInnerLastMessage.md) |  |
**ProjectId** | **string** |  |
**RequestId** | **NullableString** |  |
**RequesterUserId** | **string** |  |
**Status** | **string** |  |
**StatusNote** | **NullableString** | The agency&#39;s note to the client, only while the request is paused or rejected |
**Title** | **string** |  |
**TurnPending** | **bool** |  |
**Unread** | **bool** | The assistant replied after the requester last opened the request; always false for anyone else |
**UpdatedAt** | **string** |  |

## Methods

### NewClientRequestListRequestsInner

`func NewClientRequestListRequestsInner(approvedRevision NullableInt32, attachments []ClientRequestDetailAttachmentsInner, canApprove bool, canPost bool, canRespond bool, createdAt string, currentPlan NullableClientRequestDetailCurrentPlan, cycleId NullableString, deliverableId NullableString, id string, lastMessage NullableClientRequestListRequestsInnerLastMessage, projectId string, requestId NullableString, requesterUserId string, status string, statusNote NullableString, title string, turnPending bool, unread bool, updatedAt string, ) *ClientRequestListRequestsInner`

NewClientRequestListRequestsInner instantiates a new ClientRequestListRequestsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientRequestListRequestsInnerWithDefaults

`func NewClientRequestListRequestsInnerWithDefaults() *ClientRequestListRequestsInner`

NewClientRequestListRequestsInnerWithDefaults instantiates a new ClientRequestListRequestsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetApprovedRevision

`func (o *ClientRequestListRequestsInner) GetApprovedRevision() int32`

GetApprovedRevision returns the ApprovedRevision field if non-nil, zero value otherwise.

### GetApprovedRevisionOk

`func (o *ClientRequestListRequestsInner) GetApprovedRevisionOk() (*int32, bool)`

GetApprovedRevisionOk returns a tuple with the ApprovedRevision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovedRevision

`func (o *ClientRequestListRequestsInner) SetApprovedRevision(v int32)`

SetApprovedRevision sets ApprovedRevision field to given value.


### SetApprovedRevisionNil

`func (o *ClientRequestListRequestsInner) SetApprovedRevisionNil(b bool)`

 SetApprovedRevisionNil sets the value for ApprovedRevision to be an explicit nil

### UnsetApprovedRevision
`func (o *ClientRequestListRequestsInner) UnsetApprovedRevision()`

UnsetApprovedRevision ensures that no value is present for ApprovedRevision, not even an explicit nil
### GetAttachments

`func (o *ClientRequestListRequestsInner) GetAttachments() []ClientRequestDetailAttachmentsInner`

GetAttachments returns the Attachments field if non-nil, zero value otherwise.

### GetAttachmentsOk

`func (o *ClientRequestListRequestsInner) GetAttachmentsOk() (*[]ClientRequestDetailAttachmentsInner, bool)`

GetAttachmentsOk returns a tuple with the Attachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachments

`func (o *ClientRequestListRequestsInner) SetAttachments(v []ClientRequestDetailAttachmentsInner)`

SetAttachments sets Attachments field to given value.


### GetCanApprove

`func (o *ClientRequestListRequestsInner) GetCanApprove() bool`

GetCanApprove returns the CanApprove field if non-nil, zero value otherwise.

### GetCanApproveOk

`func (o *ClientRequestListRequestsInner) GetCanApproveOk() (*bool, bool)`

GetCanApproveOk returns a tuple with the CanApprove field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanApprove

`func (o *ClientRequestListRequestsInner) SetCanApprove(v bool)`

SetCanApprove sets CanApprove field to given value.


### GetCanPost

`func (o *ClientRequestListRequestsInner) GetCanPost() bool`

GetCanPost returns the CanPost field if non-nil, zero value otherwise.

### GetCanPostOk

`func (o *ClientRequestListRequestsInner) GetCanPostOk() (*bool, bool)`

GetCanPostOk returns a tuple with the CanPost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanPost

`func (o *ClientRequestListRequestsInner) SetCanPost(v bool)`

SetCanPost sets CanPost field to given value.


### GetCanRespond

`func (o *ClientRequestListRequestsInner) GetCanRespond() bool`

GetCanRespond returns the CanRespond field if non-nil, zero value otherwise.

### GetCanRespondOk

`func (o *ClientRequestListRequestsInner) GetCanRespondOk() (*bool, bool)`

GetCanRespondOk returns a tuple with the CanRespond field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanRespond

`func (o *ClientRequestListRequestsInner) SetCanRespond(v bool)`

SetCanRespond sets CanRespond field to given value.


### GetCreatedAt

`func (o *ClientRequestListRequestsInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClientRequestListRequestsInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClientRequestListRequestsInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCurrentPlan

`func (o *ClientRequestListRequestsInner) GetCurrentPlan() ClientRequestDetailCurrentPlan`

GetCurrentPlan returns the CurrentPlan field if non-nil, zero value otherwise.

### GetCurrentPlanOk

`func (o *ClientRequestListRequestsInner) GetCurrentPlanOk() (*ClientRequestDetailCurrentPlan, bool)`

GetCurrentPlanOk returns a tuple with the CurrentPlan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPlan

`func (o *ClientRequestListRequestsInner) SetCurrentPlan(v ClientRequestDetailCurrentPlan)`

SetCurrentPlan sets CurrentPlan field to given value.


### SetCurrentPlanNil

`func (o *ClientRequestListRequestsInner) SetCurrentPlanNil(b bool)`

 SetCurrentPlanNil sets the value for CurrentPlan to be an explicit nil

### UnsetCurrentPlan
`func (o *ClientRequestListRequestsInner) UnsetCurrentPlan()`

UnsetCurrentPlan ensures that no value is present for CurrentPlan, not even an explicit nil
### GetCycleId

`func (o *ClientRequestListRequestsInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *ClientRequestListRequestsInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *ClientRequestListRequestsInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *ClientRequestListRequestsInner) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *ClientRequestListRequestsInner) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDeliverableId

`func (o *ClientRequestListRequestsInner) GetDeliverableId() string`

GetDeliverableId returns the DeliverableId field if non-nil, zero value otherwise.

### GetDeliverableIdOk

`func (o *ClientRequestListRequestsInner) GetDeliverableIdOk() (*string, bool)`

GetDeliverableIdOk returns a tuple with the DeliverableId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliverableId

`func (o *ClientRequestListRequestsInner) SetDeliverableId(v string)`

SetDeliverableId sets DeliverableId field to given value.


### SetDeliverableIdNil

`func (o *ClientRequestListRequestsInner) SetDeliverableIdNil(b bool)`

 SetDeliverableIdNil sets the value for DeliverableId to be an explicit nil

### UnsetDeliverableId
`func (o *ClientRequestListRequestsInner) UnsetDeliverableId()`

UnsetDeliverableId ensures that no value is present for DeliverableId, not even an explicit nil
### GetId

`func (o *ClientRequestListRequestsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClientRequestListRequestsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClientRequestListRequestsInner) SetId(v string)`

SetId sets Id field to given value.


### GetLastMessage

`func (o *ClientRequestListRequestsInner) GetLastMessage() ClientRequestListRequestsInnerLastMessage`

GetLastMessage returns the LastMessage field if non-nil, zero value otherwise.

### GetLastMessageOk

`func (o *ClientRequestListRequestsInner) GetLastMessageOk() (*ClientRequestListRequestsInnerLastMessage, bool)`

GetLastMessageOk returns a tuple with the LastMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastMessage

`func (o *ClientRequestListRequestsInner) SetLastMessage(v ClientRequestListRequestsInnerLastMessage)`

SetLastMessage sets LastMessage field to given value.


### SetLastMessageNil

`func (o *ClientRequestListRequestsInner) SetLastMessageNil(b bool)`

 SetLastMessageNil sets the value for LastMessage to be an explicit nil

### UnsetLastMessage
`func (o *ClientRequestListRequestsInner) UnsetLastMessage()`

UnsetLastMessage ensures that no value is present for LastMessage, not even an explicit nil
### GetProjectId

`func (o *ClientRequestListRequestsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClientRequestListRequestsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClientRequestListRequestsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRequestId

`func (o *ClientRequestListRequestsInner) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *ClientRequestListRequestsInner) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *ClientRequestListRequestsInner) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.


### SetRequestIdNil

`func (o *ClientRequestListRequestsInner) SetRequestIdNil(b bool)`

 SetRequestIdNil sets the value for RequestId to be an explicit nil

### UnsetRequestId
`func (o *ClientRequestListRequestsInner) UnsetRequestId()`

UnsetRequestId ensures that no value is present for RequestId, not even an explicit nil
### GetRequesterUserId

`func (o *ClientRequestListRequestsInner) GetRequesterUserId() string`

GetRequesterUserId returns the RequesterUserId field if non-nil, zero value otherwise.

### GetRequesterUserIdOk

`func (o *ClientRequestListRequestsInner) GetRequesterUserIdOk() (*string, bool)`

GetRequesterUserIdOk returns a tuple with the RequesterUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequesterUserId

`func (o *ClientRequestListRequestsInner) SetRequesterUserId(v string)`

SetRequesterUserId sets RequesterUserId field to given value.


### GetStatus

`func (o *ClientRequestListRequestsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClientRequestListRequestsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClientRequestListRequestsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetStatusNote

`func (o *ClientRequestListRequestsInner) GetStatusNote() string`

GetStatusNote returns the StatusNote field if non-nil, zero value otherwise.

### GetStatusNoteOk

`func (o *ClientRequestListRequestsInner) GetStatusNoteOk() (*string, bool)`

GetStatusNoteOk returns a tuple with the StatusNote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusNote

`func (o *ClientRequestListRequestsInner) SetStatusNote(v string)`

SetStatusNote sets StatusNote field to given value.


### SetStatusNoteNil

`func (o *ClientRequestListRequestsInner) SetStatusNoteNil(b bool)`

 SetStatusNoteNil sets the value for StatusNote to be an explicit nil

### UnsetStatusNote
`func (o *ClientRequestListRequestsInner) UnsetStatusNote()`

UnsetStatusNote ensures that no value is present for StatusNote, not even an explicit nil
### GetTitle

`func (o *ClientRequestListRequestsInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ClientRequestListRequestsInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ClientRequestListRequestsInner) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetTurnPending

`func (o *ClientRequestListRequestsInner) GetTurnPending() bool`

GetTurnPending returns the TurnPending field if non-nil, zero value otherwise.

### GetTurnPendingOk

`func (o *ClientRequestListRequestsInner) GetTurnPendingOk() (*bool, bool)`

GetTurnPendingOk returns a tuple with the TurnPending field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTurnPending

`func (o *ClientRequestListRequestsInner) SetTurnPending(v bool)`

SetTurnPending sets TurnPending field to given value.


### GetUnread

`func (o *ClientRequestListRequestsInner) GetUnread() bool`

GetUnread returns the Unread field if non-nil, zero value otherwise.

### GetUnreadOk

`func (o *ClientRequestListRequestsInner) GetUnreadOk() (*bool, bool)`

GetUnreadOk returns a tuple with the Unread field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnread

`func (o *ClientRequestListRequestsInner) SetUnread(v bool)`

SetUnread sets Unread field to given value.


### GetUpdatedAt

`func (o *ClientRequestListRequestsInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ClientRequestListRequestsInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ClientRequestListRequestsInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


