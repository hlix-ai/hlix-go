# CanvasCommentPage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Comments** | [**[]CanvasCommentPageCommentsInner**](CanvasCommentPageCommentsInner.md) |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewCanvasCommentPage

`func NewCanvasCommentPage(comments []CanvasCommentPageCommentsInner, nextCursor NullableString, ) *CanvasCommentPage`

NewCanvasCommentPage instantiates a new CanvasCommentPage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCanvasCommentPageWithDefaults

`func NewCanvasCommentPageWithDefaults() *CanvasCommentPage`

NewCanvasCommentPageWithDefaults instantiates a new CanvasCommentPage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetComments

`func (o *CanvasCommentPage) GetComments() []CanvasCommentPageCommentsInner`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *CanvasCommentPage) GetCommentsOk() (*[]CanvasCommentPageCommentsInner, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *CanvasCommentPage) SetComments(v []CanvasCommentPageCommentsInner)`

SetComments sets Comments field to given value.


### GetNextCursor

`func (o *CanvasCommentPage) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *CanvasCommentPage) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *CanvasCommentPage) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *CanvasCommentPage) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *CanvasCommentPage) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


