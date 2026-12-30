# ClientRequestPlanRevision

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AttachmentIds** | **[]string** |  |
**CreatedAt** | **string** |  |
**Plan** | [**ClientRequestDetailCurrentPlanPlan**](ClientRequestDetailCurrentPlanPlan.md) |  |
**Revision** | **int32** |  |

## Methods

### NewClientRequestPlanRevision

`func NewClientRequestPlanRevision(attachmentIds []string, createdAt string, plan ClientRequestDetailCurrentPlanPlan, revision int32, ) *ClientRequestPlanRevision`

NewClientRequestPlanRevision instantiates a new ClientRequestPlanRevision object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientRequestPlanRevisionWithDefaults

`func NewClientRequestPlanRevisionWithDefaults() *ClientRequestPlanRevision`

NewClientRequestPlanRevisionWithDefaults instantiates a new ClientRequestPlanRevision object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAttachmentIds

`func (o *ClientRequestPlanRevision) GetAttachmentIds() []string`

GetAttachmentIds returns the AttachmentIds field if non-nil, zero value otherwise.

### GetAttachmentIdsOk

`func (o *ClientRequestPlanRevision) GetAttachmentIdsOk() (*[]string, bool)`

GetAttachmentIdsOk returns a tuple with the AttachmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachmentIds

`func (o *ClientRequestPlanRevision) SetAttachmentIds(v []string)`

SetAttachmentIds sets AttachmentIds field to given value.


### GetCreatedAt

`func (o *ClientRequestPlanRevision) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClientRequestPlanRevision) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClientRequestPlanRevision) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetPlan

`func (o *ClientRequestPlanRevision) GetPlan() ClientRequestDetailCurrentPlanPlan`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *ClientRequestPlanRevision) GetPlanOk() (*ClientRequestDetailCurrentPlanPlan, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *ClientRequestPlanRevision) SetPlan(v ClientRequestDetailCurrentPlanPlan)`

SetPlan sets Plan field to given value.


### GetRevision

`func (o *ClientRequestPlanRevision) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *ClientRequestPlanRevision) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *ClientRequestPlanRevision) SetRevision(v int32)`

SetRevision sets Revision field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


