# DeploymentPages

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Edges** | [**[]DeploymentPagesEdgesInner**](DeploymentPagesEdgesInner.md) |  |
**Pages** | [**[]DeploymentPagesPagesInner**](DeploymentPagesPagesInner.md) |  |
**Truncated** | **bool** |  |

## Methods

### NewDeploymentPages

`func NewDeploymentPages(edges []DeploymentPagesEdgesInner, pages []DeploymentPagesPagesInner, truncated bool, ) *DeploymentPages`

NewDeploymentPages instantiates a new DeploymentPages object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewDeploymentPagesWithDefaults

`func NewDeploymentPagesWithDefaults() *DeploymentPages`

NewDeploymentPagesWithDefaults instantiates a new DeploymentPages object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEdges

`func (o *DeploymentPages) GetEdges() []DeploymentPagesEdgesInner`

GetEdges returns the Edges field if non-nil, zero value otherwise.

### GetEdgesOk

`func (o *DeploymentPages) GetEdgesOk() (*[]DeploymentPagesEdgesInner, bool)`

GetEdgesOk returns a tuple with the Edges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEdges

`func (o *DeploymentPages) SetEdges(v []DeploymentPagesEdgesInner)`

SetEdges sets Edges field to given value.


### GetPages

`func (o *DeploymentPages) GetPages() []DeploymentPagesPagesInner`

GetPages returns the Pages field if non-nil, zero value otherwise.

### GetPagesOk

`func (o *DeploymentPages) GetPagesOk() (*[]DeploymentPagesPagesInner, bool)`

GetPagesOk returns a tuple with the Pages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPages

`func (o *DeploymentPages) SetPages(v []DeploymentPagesPagesInner)`

SetPages sets Pages field to given value.


### GetTruncated

`func (o *DeploymentPages) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *DeploymentPages) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *DeploymentPages) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


