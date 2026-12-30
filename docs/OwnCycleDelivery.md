# OwnCycleDelivery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Branch** | **string** | The default branch the work goes into. |
**Delivered** | **bool** | False when its person continued the cycle meanwhile: what was opened or merged stands, and the cycle goes on. |
**PullRequestUrl** | **NullableString** | The pull request on GitHub. Null when the work was merged into &#x60;branch&#x60;. |

## Methods

### NewOwnCycleDelivery

`func NewOwnCycleDelivery(branch string, delivered bool, pullRequestUrl NullableString, ) *OwnCycleDelivery`

NewOwnCycleDelivery instantiates a new OwnCycleDelivery object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOwnCycleDeliveryWithDefaults

`func NewOwnCycleDeliveryWithDefaults() *OwnCycleDelivery`

NewOwnCycleDeliveryWithDefaults instantiates a new OwnCycleDelivery object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBranch

`func (o *OwnCycleDelivery) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *OwnCycleDelivery) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *OwnCycleDelivery) SetBranch(v string)`

SetBranch sets Branch field to given value.


### GetDelivered

`func (o *OwnCycleDelivery) GetDelivered() bool`

GetDelivered returns the Delivered field if non-nil, zero value otherwise.

### GetDeliveredOk

`func (o *OwnCycleDelivery) GetDeliveredOk() (*bool, bool)`

GetDeliveredOk returns a tuple with the Delivered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivered

`func (o *OwnCycleDelivery) SetDelivered(v bool)`

SetDelivered sets Delivered field to given value.


### GetPullRequestUrl

`func (o *OwnCycleDelivery) GetPullRequestUrl() string`

GetPullRequestUrl returns the PullRequestUrl field if non-nil, zero value otherwise.

### GetPullRequestUrlOk

`func (o *OwnCycleDelivery) GetPullRequestUrlOk() (*string, bool)`

GetPullRequestUrlOk returns a tuple with the PullRequestUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPullRequestUrl

`func (o *OwnCycleDelivery) SetPullRequestUrl(v string)`

SetPullRequestUrl sets PullRequestUrl field to given value.


### SetPullRequestUrlNil

`func (o *OwnCycleDelivery) SetPullRequestUrlNil(b bool)`

 SetPullRequestUrlNil sets the value for PullRequestUrl to be an explicit nil

### UnsetPullRequestUrl
`func (o *OwnCycleDelivery) UnsetPullRequestUrl()`

UnsetPullRequestUrl ensures that no value is present for PullRequestUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


