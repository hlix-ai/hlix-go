# ClusterTemplateListResponseInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FileCount** | **int32** | Files the template holds, its README not counted. |
**ForWho** | **string** | The README&#39;s \&quot;For:\&quot; line, as written. |
**Id** | **string** | What &#x60;start: { kind: \&quot;template\&quot;, id }&#x60; and &#x60;hlix init --template&#x60; take. |
**Summary** | **string** | The README&#39;s paragraph after the line of the product, as written. |
**Title** | **string** |  |

## Methods

### NewClusterTemplateListResponseInner

`func NewClusterTemplateListResponseInner(fileCount int32, forWho string, id string, summary string, title string, ) *ClusterTemplateListResponseInner`

NewClusterTemplateListResponseInner instantiates a new ClusterTemplateListResponseInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterTemplateListResponseInnerWithDefaults

`func NewClusterTemplateListResponseInnerWithDefaults() *ClusterTemplateListResponseInner`

NewClusterTemplateListResponseInnerWithDefaults instantiates a new ClusterTemplateListResponseInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetFileCount

`func (o *ClusterTemplateListResponseInner) GetFileCount() int32`

GetFileCount returns the FileCount field if non-nil, zero value otherwise.

### GetFileCountOk

`func (o *ClusterTemplateListResponseInner) GetFileCountOk() (*int32, bool)`

GetFileCountOk returns a tuple with the FileCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileCount

`func (o *ClusterTemplateListResponseInner) SetFileCount(v int32)`

SetFileCount sets FileCount field to given value.


### GetForWho

`func (o *ClusterTemplateListResponseInner) GetForWho() string`

GetForWho returns the ForWho field if non-nil, zero value otherwise.

### GetForWhoOk

`func (o *ClusterTemplateListResponseInner) GetForWhoOk() (*string, bool)`

GetForWhoOk returns a tuple with the ForWho field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForWho

`func (o *ClusterTemplateListResponseInner) SetForWho(v string)`

SetForWho sets ForWho field to given value.


### GetId

`func (o *ClusterTemplateListResponseInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterTemplateListResponseInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterTemplateListResponseInner) SetId(v string)`

SetId sets Id field to given value.


### GetSummary

`func (o *ClusterTemplateListResponseInner) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *ClusterTemplateListResponseInner) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *ClusterTemplateListResponseInner) SetSummary(v string)`

SetSummary sets Summary field to given value.


### GetTitle

`func (o *ClusterTemplateListResponseInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ClusterTemplateListResponseInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ClusterTemplateListResponseInner) SetTitle(v string)`

SetTitle sets Title field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


