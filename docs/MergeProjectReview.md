# MergeProjectReview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CycleId** | Pointer to **string** |  | [optional]
**HeadSha** | **string** |  |
**RepoId** | **string** |  |

## Methods

### NewMergeProjectReview

`func NewMergeProjectReview(headSha string, repoId string, ) *MergeProjectReview`

NewMergeProjectReview instantiates a new MergeProjectReview object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewMergeProjectReviewWithDefaults

`func NewMergeProjectReviewWithDefaults() *MergeProjectReview`

NewMergeProjectReviewWithDefaults instantiates a new MergeProjectReview object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCycleId

`func (o *MergeProjectReview) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *MergeProjectReview) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *MergeProjectReview) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.

### HasCycleId

`func (o *MergeProjectReview) HasCycleId() bool`

HasCycleId returns a boolean if a field has been set.

### GetHeadSha

`func (o *MergeProjectReview) GetHeadSha() string`

GetHeadSha returns the HeadSha field if non-nil, zero value otherwise.

### GetHeadShaOk

`func (o *MergeProjectReview) GetHeadShaOk() (*string, bool)`

GetHeadShaOk returns a tuple with the HeadSha field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadSha

`func (o *MergeProjectReview) SetHeadSha(v string)`

SetHeadSha sets HeadSha field to given value.


### GetRepoId

`func (o *MergeProjectReview) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *MergeProjectReview) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *MergeProjectReview) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


