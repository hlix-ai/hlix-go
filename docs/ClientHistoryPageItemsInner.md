# ClientHistoryPageItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Actor** | [**ClientActivityItemActor**](ClientActivityItemActor.md) |  |
**Detail** | **NullableString** |  |
**Id** | **string** |  |
**Invoice** | Pointer to [**ClientActionItemInvoice**](ClientActionItemInvoice.md) |  | [optional]
**OccurredAt** | **string** |  |
**ProjectId** | **NullableString** |  |
**Source** | [**ClientActivityItemSource**](ClientActivityItemSource.md) |  |
**Title** | **string** |  |
**Type** | **string** |  |

## Methods

### NewClientHistoryPageItemsInner

`func NewClientHistoryPageItemsInner(actor ClientActivityItemActor, detail NullableString, id string, occurredAt string, projectId NullableString, source ClientActivityItemSource, title string, type_ string, ) *ClientHistoryPageItemsInner`

NewClientHistoryPageItemsInner instantiates a new ClientHistoryPageItemsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientHistoryPageItemsInnerWithDefaults

`func NewClientHistoryPageItemsInnerWithDefaults() *ClientHistoryPageItemsInner`

NewClientHistoryPageItemsInnerWithDefaults instantiates a new ClientHistoryPageItemsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActor

`func (o *ClientHistoryPageItemsInner) GetActor() ClientActivityItemActor`

GetActor returns the Actor field if non-nil, zero value otherwise.

### GetActorOk

`func (o *ClientHistoryPageItemsInner) GetActorOk() (*ClientActivityItemActor, bool)`

GetActorOk returns a tuple with the Actor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActor

`func (o *ClientHistoryPageItemsInner) SetActor(v ClientActivityItemActor)`

SetActor sets Actor field to given value.


### GetDetail

`func (o *ClientHistoryPageItemsInner) GetDetail() string`

GetDetail returns the Detail field if non-nil, zero value otherwise.

### GetDetailOk

`func (o *ClientHistoryPageItemsInner) GetDetailOk() (*string, bool)`

GetDetailOk returns a tuple with the Detail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetail

`func (o *ClientHistoryPageItemsInner) SetDetail(v string)`

SetDetail sets Detail field to given value.


### SetDetailNil

`func (o *ClientHistoryPageItemsInner) SetDetailNil(b bool)`

 SetDetailNil sets the value for Detail to be an explicit nil

### UnsetDetail
`func (o *ClientHistoryPageItemsInner) UnsetDetail()`

UnsetDetail ensures that no value is present for Detail, not even an explicit nil
### GetId

`func (o *ClientHistoryPageItemsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClientHistoryPageItemsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClientHistoryPageItemsInner) SetId(v string)`

SetId sets Id field to given value.


### GetInvoice

`func (o *ClientHistoryPageItemsInner) GetInvoice() ClientActionItemInvoice`

GetInvoice returns the Invoice field if non-nil, zero value otherwise.

### GetInvoiceOk

`func (o *ClientHistoryPageItemsInner) GetInvoiceOk() (*ClientActionItemInvoice, bool)`

GetInvoiceOk returns a tuple with the Invoice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvoice

`func (o *ClientHistoryPageItemsInner) SetInvoice(v ClientActionItemInvoice)`

SetInvoice sets Invoice field to given value.

### HasInvoice

`func (o *ClientHistoryPageItemsInner) HasInvoice() bool`

HasInvoice returns a boolean if a field has been set.

### GetOccurredAt

`func (o *ClientHistoryPageItemsInner) GetOccurredAt() string`

GetOccurredAt returns the OccurredAt field if non-nil, zero value otherwise.

### GetOccurredAtOk

`func (o *ClientHistoryPageItemsInner) GetOccurredAtOk() (*string, bool)`

GetOccurredAtOk returns a tuple with the OccurredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOccurredAt

`func (o *ClientHistoryPageItemsInner) SetOccurredAt(v string)`

SetOccurredAt sets OccurredAt field to given value.


### GetProjectId

`func (o *ClientHistoryPageItemsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClientHistoryPageItemsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClientHistoryPageItemsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *ClientHistoryPageItemsInner) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *ClientHistoryPageItemsInner) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetSource

`func (o *ClientHistoryPageItemsInner) GetSource() ClientActivityItemSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ClientHistoryPageItemsInner) GetSourceOk() (*ClientActivityItemSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ClientHistoryPageItemsInner) SetSource(v ClientActivityItemSource)`

SetSource sets Source field to given value.


### GetTitle

`func (o *ClientHistoryPageItemsInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ClientHistoryPageItemsInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ClientHistoryPageItemsInner) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetType

`func (o *ClientHistoryPageItemsInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ClientHistoryPageItemsInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ClientHistoryPageItemsInner) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


