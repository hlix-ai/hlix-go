# CreateCanvasCommentsCommentsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Attachments** | Pointer to [**[]AnalyzeMediaSourceAnyOf1**](AnalyzeMediaSourceAnyOf1.md) |  | [optional]
**Body** | **string** |  |
**DraftCycleTitle** | Pointer to **NullableString** |  | [optional]
**ElementHint** | Pointer to [**NullableCanvasCommentPageCommentsInnerElementHint**](CanvasCommentPageCommentsInnerElementHint.md) |  | [optional]
**Id** | **string** |  |
**PageRoute** | **string** |  |
**X** | **float32** |  |
**Y** | **float32** |  |

## Methods

### NewCreateCanvasCommentsCommentsInner

`func NewCreateCanvasCommentsCommentsInner(body string, id string, pageRoute string, x float32, y float32, ) *CreateCanvasCommentsCommentsInner`

NewCreateCanvasCommentsCommentsInner instantiates a new CreateCanvasCommentsCommentsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCreateCanvasCommentsCommentsInnerWithDefaults

`func NewCreateCanvasCommentsCommentsInnerWithDefaults() *CreateCanvasCommentsCommentsInner`

NewCreateCanvasCommentsCommentsInnerWithDefaults instantiates a new CreateCanvasCommentsCommentsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAttachments

`func (o *CreateCanvasCommentsCommentsInner) GetAttachments() []AnalyzeMediaSourceAnyOf1`

GetAttachments returns the Attachments field if non-nil, zero value otherwise.

### GetAttachmentsOk

`func (o *CreateCanvasCommentsCommentsInner) GetAttachmentsOk() (*[]AnalyzeMediaSourceAnyOf1, bool)`

GetAttachmentsOk returns a tuple with the Attachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachments

`func (o *CreateCanvasCommentsCommentsInner) SetAttachments(v []AnalyzeMediaSourceAnyOf1)`

SetAttachments sets Attachments field to given value.

### HasAttachments

`func (o *CreateCanvasCommentsCommentsInner) HasAttachments() bool`

HasAttachments returns a boolean if a field has been set.

### GetBody

`func (o *CreateCanvasCommentsCommentsInner) GetBody() string`

GetBody returns the Body field if non-nil, zero value otherwise.

### GetBodyOk

`func (o *CreateCanvasCommentsCommentsInner) GetBodyOk() (*string, bool)`

GetBodyOk returns a tuple with the Body field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBody

`func (o *CreateCanvasCommentsCommentsInner) SetBody(v string)`

SetBody sets Body field to given value.


### GetDraftCycleTitle

`func (o *CreateCanvasCommentsCommentsInner) GetDraftCycleTitle() string`

GetDraftCycleTitle returns the DraftCycleTitle field if non-nil, zero value otherwise.

### GetDraftCycleTitleOk

`func (o *CreateCanvasCommentsCommentsInner) GetDraftCycleTitleOk() (*string, bool)`

GetDraftCycleTitleOk returns a tuple with the DraftCycleTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraftCycleTitle

`func (o *CreateCanvasCommentsCommentsInner) SetDraftCycleTitle(v string)`

SetDraftCycleTitle sets DraftCycleTitle field to given value.

### HasDraftCycleTitle

`func (o *CreateCanvasCommentsCommentsInner) HasDraftCycleTitle() bool`

HasDraftCycleTitle returns a boolean if a field has been set.

### SetDraftCycleTitleNil

`func (o *CreateCanvasCommentsCommentsInner) SetDraftCycleTitleNil(b bool)`

 SetDraftCycleTitleNil sets the value for DraftCycleTitle to be an explicit nil

### UnsetDraftCycleTitle
`func (o *CreateCanvasCommentsCommentsInner) UnsetDraftCycleTitle()`

UnsetDraftCycleTitle ensures that no value is present for DraftCycleTitle, not even an explicit nil
### GetElementHint

`func (o *CreateCanvasCommentsCommentsInner) GetElementHint() CanvasCommentPageCommentsInnerElementHint`

GetElementHint returns the ElementHint field if non-nil, zero value otherwise.

### GetElementHintOk

`func (o *CreateCanvasCommentsCommentsInner) GetElementHintOk() (*CanvasCommentPageCommentsInnerElementHint, bool)`

GetElementHintOk returns a tuple with the ElementHint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetElementHint

`func (o *CreateCanvasCommentsCommentsInner) SetElementHint(v CanvasCommentPageCommentsInnerElementHint)`

SetElementHint sets ElementHint field to given value.

### HasElementHint

`func (o *CreateCanvasCommentsCommentsInner) HasElementHint() bool`

HasElementHint returns a boolean if a field has been set.

### SetElementHintNil

`func (o *CreateCanvasCommentsCommentsInner) SetElementHintNil(b bool)`

 SetElementHintNil sets the value for ElementHint to be an explicit nil

### UnsetElementHint
`func (o *CreateCanvasCommentsCommentsInner) UnsetElementHint()`

UnsetElementHint ensures that no value is present for ElementHint, not even an explicit nil
### GetId

`func (o *CreateCanvasCommentsCommentsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateCanvasCommentsCommentsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateCanvasCommentsCommentsInner) SetId(v string)`

SetId sets Id field to given value.


### GetPageRoute

`func (o *CreateCanvasCommentsCommentsInner) GetPageRoute() string`

GetPageRoute returns the PageRoute field if non-nil, zero value otherwise.

### GetPageRouteOk

`func (o *CreateCanvasCommentsCommentsInner) GetPageRouteOk() (*string, bool)`

GetPageRouteOk returns a tuple with the PageRoute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageRoute

`func (o *CreateCanvasCommentsCommentsInner) SetPageRoute(v string)`

SetPageRoute sets PageRoute field to given value.


### GetX

`func (o *CreateCanvasCommentsCommentsInner) GetX() float32`

GetX returns the X field if non-nil, zero value otherwise.

### GetXOk

`func (o *CreateCanvasCommentsCommentsInner) GetXOk() (*float32, bool)`

GetXOk returns a tuple with the X field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetX

`func (o *CreateCanvasCommentsCommentsInner) SetX(v float32)`

SetX sets X field to given value.


### GetY

`func (o *CreateCanvasCommentsCommentsInner) GetY() float32`

GetY returns the Y field if non-nil, zero value otherwise.

### GetYOk

`func (o *CreateCanvasCommentsCommentsInner) GetYOk() (*float32, bool)`

GetYOk returns a tuple with the Y field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetY

`func (o *CreateCanvasCommentsCommentsInner) SetY(v float32)`

SetY sets Y field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


