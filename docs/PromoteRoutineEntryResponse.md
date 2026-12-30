# PromoteRoutineEntryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlreadyPromoted** | **bool** |  |
**Entry** | [**ProjectRoutineInboxEntriesInner**](ProjectRoutineInboxEntriesInner.md) |  |
**OperationId** | **string** |  |

## Methods

### NewPromoteRoutineEntryResponse

`func NewPromoteRoutineEntryResponse(alreadyPromoted bool, entry ProjectRoutineInboxEntriesInner, operationId string, ) *PromoteRoutineEntryResponse`

NewPromoteRoutineEntryResponse instantiates a new PromoteRoutineEntryResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPromoteRoutineEntryResponseWithDefaults

`func NewPromoteRoutineEntryResponseWithDefaults() *PromoteRoutineEntryResponse`

NewPromoteRoutineEntryResponseWithDefaults instantiates a new PromoteRoutineEntryResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAlreadyPromoted

`func (o *PromoteRoutineEntryResponse) GetAlreadyPromoted() bool`

GetAlreadyPromoted returns the AlreadyPromoted field if non-nil, zero value otherwise.

### GetAlreadyPromotedOk

`func (o *PromoteRoutineEntryResponse) GetAlreadyPromotedOk() (*bool, bool)`

GetAlreadyPromotedOk returns a tuple with the AlreadyPromoted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlreadyPromoted

`func (o *PromoteRoutineEntryResponse) SetAlreadyPromoted(v bool)`

SetAlreadyPromoted sets AlreadyPromoted field to given value.


### GetEntry

`func (o *PromoteRoutineEntryResponse) GetEntry() ProjectRoutineInboxEntriesInner`

GetEntry returns the Entry field if non-nil, zero value otherwise.

### GetEntryOk

`func (o *PromoteRoutineEntryResponse) GetEntryOk() (*ProjectRoutineInboxEntriesInner, bool)`

GetEntryOk returns a tuple with the Entry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntry

`func (o *PromoteRoutineEntryResponse) SetEntry(v ProjectRoutineInboxEntriesInner)`

SetEntry sets Entry field to given value.


### GetOperationId

`func (o *PromoteRoutineEntryResponse) GetOperationId() string`

GetOperationId returns the OperationId field if non-nil, zero value otherwise.

### GetOperationIdOk

`func (o *PromoteRoutineEntryResponse) GetOperationIdOk() (*string, bool)`

GetOperationIdOk returns a tuple with the OperationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperationId

`func (o *PromoteRoutineEntryResponse) SetOperationId(v string)`

SetOperationId sets OperationId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


