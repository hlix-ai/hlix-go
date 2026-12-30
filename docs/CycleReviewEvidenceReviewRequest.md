# CycleReviewEvidenceReviewRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CanMerge** | Pointer to **bool** |  | [optional]
**Revision** | **string** |  |
**State** | **string** |  |
**TargetBranch** | **string** |  |
**Url** | **string** |  |

## Methods

### NewCycleReviewEvidenceReviewRequest

`func NewCycleReviewEvidenceReviewRequest(revision string, state string, targetBranch string, url string, ) *CycleReviewEvidenceReviewRequest`

NewCycleReviewEvidenceReviewRequest instantiates a new CycleReviewEvidenceReviewRequest object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCycleReviewEvidenceReviewRequestWithDefaults

`func NewCycleReviewEvidenceReviewRequestWithDefaults() *CycleReviewEvidenceReviewRequest`

NewCycleReviewEvidenceReviewRequestWithDefaults instantiates a new CycleReviewEvidenceReviewRequest object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCanMerge

`func (o *CycleReviewEvidenceReviewRequest) GetCanMerge() bool`

GetCanMerge returns the CanMerge field if non-nil, zero value otherwise.

### GetCanMergeOk

`func (o *CycleReviewEvidenceReviewRequest) GetCanMergeOk() (*bool, bool)`

GetCanMergeOk returns a tuple with the CanMerge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanMerge

`func (o *CycleReviewEvidenceReviewRequest) SetCanMerge(v bool)`

SetCanMerge sets CanMerge field to given value.

### HasCanMerge

`func (o *CycleReviewEvidenceReviewRequest) HasCanMerge() bool`

HasCanMerge returns a boolean if a field has been set.

### GetRevision

`func (o *CycleReviewEvidenceReviewRequest) GetRevision() string`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *CycleReviewEvidenceReviewRequest) GetRevisionOk() (*string, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *CycleReviewEvidenceReviewRequest) SetRevision(v string)`

SetRevision sets Revision field to given value.


### GetState

`func (o *CycleReviewEvidenceReviewRequest) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *CycleReviewEvidenceReviewRequest) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *CycleReviewEvidenceReviewRequest) SetState(v string)`

SetState sets State field to given value.


### GetTargetBranch

`func (o *CycleReviewEvidenceReviewRequest) GetTargetBranch() string`

GetTargetBranch returns the TargetBranch field if non-nil, zero value otherwise.

### GetTargetBranchOk

`func (o *CycleReviewEvidenceReviewRequest) GetTargetBranchOk() (*string, bool)`

GetTargetBranchOk returns a tuple with the TargetBranch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetBranch

`func (o *CycleReviewEvidenceReviewRequest) SetTargetBranch(v string)`

SetTargetBranch sets TargetBranch field to given value.


### GetUrl

`func (o *CycleReviewEvidenceReviewRequest) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *CycleReviewEvidenceReviewRequest) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *CycleReviewEvidenceReviewRequest) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


