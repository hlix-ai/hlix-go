# UpsertLocalMirrorEntriesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | Pointer to **int32** |  | [optional]
**Kind** | Pointer to **string** |  | [optional] [default to "output"]
**Seq** | **int32** |  |
**Text** | **string** |  |

## Methods

### NewUpsertLocalMirrorEntriesInner

`func NewUpsertLocalMirrorEntriesInner(seq int32, text string, ) *UpsertLocalMirrorEntriesInner`

NewUpsertLocalMirrorEntriesInner instantiates a new UpsertLocalMirrorEntriesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewUpsertLocalMirrorEntriesInnerWithDefaults

`func NewUpsertLocalMirrorEntriesInnerWithDefaults() *UpsertLocalMirrorEntriesInner`

NewUpsertLocalMirrorEntriesInnerWithDefaults instantiates a new UpsertLocalMirrorEntriesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCreatedAt

`func (o *UpsertLocalMirrorEntriesInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *UpsertLocalMirrorEntriesInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *UpsertLocalMirrorEntriesInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *UpsertLocalMirrorEntriesInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetKind

`func (o *UpsertLocalMirrorEntriesInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *UpsertLocalMirrorEntriesInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *UpsertLocalMirrorEntriesInner) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *UpsertLocalMirrorEntriesInner) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetSeq

`func (o *UpsertLocalMirrorEntriesInner) GetSeq() int32`

GetSeq returns the Seq field if non-nil, zero value otherwise.

### GetSeqOk

`func (o *UpsertLocalMirrorEntriesInner) GetSeqOk() (*int32, bool)`

GetSeqOk returns a tuple with the Seq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeq

`func (o *UpsertLocalMirrorEntriesInner) SetSeq(v int32)`

SetSeq sets Seq field to given value.


### GetText

`func (o *UpsertLocalMirrorEntriesInner) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *UpsertLocalMirrorEntriesInner) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *UpsertLocalMirrorEntriesInner) SetText(v string)`

SetText sets Text field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


