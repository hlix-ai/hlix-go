# PreviewPages

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Edges** | [**[]PreviewPagesEdgesInner**](PreviewPagesEdgesInner.md) |  |
**Pages** | [**[]PreviewPagesPagesInner**](PreviewPagesPagesInner.md) |  |
**Truncated** | **bool** |  |

## Methods

### NewPreviewPages

`func NewPreviewPages(edges []PreviewPagesEdgesInner, pages []PreviewPagesPagesInner, truncated bool, ) *PreviewPages`

NewPreviewPages instantiates a new PreviewPages object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPreviewPagesWithDefaults

`func NewPreviewPagesWithDefaults() *PreviewPages`

NewPreviewPagesWithDefaults instantiates a new PreviewPages object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEdges

`func (o *PreviewPages) GetEdges() []PreviewPagesEdgesInner`

GetEdges returns the Edges field if non-nil, zero value otherwise.

### GetEdgesOk

`func (o *PreviewPages) GetEdgesOk() (*[]PreviewPagesEdgesInner, bool)`

GetEdgesOk returns a tuple with the Edges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEdges

`func (o *PreviewPages) SetEdges(v []PreviewPagesEdgesInner)`

SetEdges sets Edges field to given value.


### GetPages

`func (o *PreviewPages) GetPages() []PreviewPagesPagesInner`

GetPages returns the Pages field if non-nil, zero value otherwise.

### GetPagesOk

`func (o *PreviewPages) GetPagesOk() (*[]PreviewPagesPagesInner, bool)`

GetPagesOk returns a tuple with the Pages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPages

`func (o *PreviewPages) SetPages(v []PreviewPagesPagesInner)`

SetPages sets Pages field to given value.


### GetTruncated

`func (o *PreviewPages) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *PreviewPages) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *PreviewPages) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


