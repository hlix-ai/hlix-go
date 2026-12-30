# PreviewPagesPagesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Depth** | **int32** |  |
**Draft** | [**NullablePreviewPagesPagesInnerDraft**](PreviewPagesPagesInnerDraft.md) |  |
**Path** | **string** |  |
**Title** | **NullableString** |  |
**Url** | **string** | An address the caller can open: signed for a private preview. |
**Version** | **string** | Names the build this page shows; changes when that build does. |

## Methods

### NewPreviewPagesPagesInner

`func NewPreviewPagesPagesInner(depth int32, draft NullablePreviewPagesPagesInnerDraft, path string, title NullableString, url string, version string, ) *PreviewPagesPagesInner`

NewPreviewPagesPagesInner instantiates a new PreviewPagesPagesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPreviewPagesPagesInnerWithDefaults

`func NewPreviewPagesPagesInnerWithDefaults() *PreviewPagesPagesInner`

NewPreviewPagesPagesInnerWithDefaults instantiates a new PreviewPagesPagesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDepth

`func (o *PreviewPagesPagesInner) GetDepth() int32`

GetDepth returns the Depth field if non-nil, zero value otherwise.

### GetDepthOk

`func (o *PreviewPagesPagesInner) GetDepthOk() (*int32, bool)`

GetDepthOk returns a tuple with the Depth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDepth

`func (o *PreviewPagesPagesInner) SetDepth(v int32)`

SetDepth sets Depth field to given value.


### GetDraft

`func (o *PreviewPagesPagesInner) GetDraft() PreviewPagesPagesInnerDraft`

GetDraft returns the Draft field if non-nil, zero value otherwise.

### GetDraftOk

`func (o *PreviewPagesPagesInner) GetDraftOk() (*PreviewPagesPagesInnerDraft, bool)`

GetDraftOk returns a tuple with the Draft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraft

`func (o *PreviewPagesPagesInner) SetDraft(v PreviewPagesPagesInnerDraft)`

SetDraft sets Draft field to given value.


### SetDraftNil

`func (o *PreviewPagesPagesInner) SetDraftNil(b bool)`

 SetDraftNil sets the value for Draft to be an explicit nil

### UnsetDraft
`func (o *PreviewPagesPagesInner) UnsetDraft()`

UnsetDraft ensures that no value is present for Draft, not even an explicit nil
### GetPath

`func (o *PreviewPagesPagesInner) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *PreviewPagesPagesInner) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *PreviewPagesPagesInner) SetPath(v string)`

SetPath sets Path field to given value.


### GetTitle

`func (o *PreviewPagesPagesInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *PreviewPagesPagesInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *PreviewPagesPagesInner) SetTitle(v string)`

SetTitle sets Title field to given value.


### SetTitleNil

`func (o *PreviewPagesPagesInner) SetTitleNil(b bool)`

 SetTitleNil sets the value for Title to be an explicit nil

### UnsetTitle
`func (o *PreviewPagesPagesInner) UnsetTitle()`

UnsetTitle ensures that no value is present for Title, not even an explicit nil
### GetUrl

`func (o *PreviewPagesPagesInner) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *PreviewPagesPagesInner) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *PreviewPagesPagesInner) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetVersion

`func (o *PreviewPagesPagesInner) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *PreviewPagesPagesInner) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *PreviewPagesPagesInner) SetVersion(v string)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


