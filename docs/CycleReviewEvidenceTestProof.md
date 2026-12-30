# CycleReviewEvidenceTestProof

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Checks** | [**[]CycleReviewEvidenceTestProofChecksInner**](CycleReviewEvidenceTestProofChecksInner.md) |  |
**ReviewedAt** | **string** |  |
**Revision** | **string** |  |
**Steps** | Pointer to [**[]CycleReviewEvidenceTestProofStepsInner**](CycleReviewEvidenceTestProofStepsInner.md) |  | [optional]

## Methods

### NewCycleReviewEvidenceTestProof

`func NewCycleReviewEvidenceTestProof(checks []CycleReviewEvidenceTestProofChecksInner, reviewedAt string, revision string, ) *CycleReviewEvidenceTestProof`

NewCycleReviewEvidenceTestProof instantiates a new CycleReviewEvidenceTestProof object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCycleReviewEvidenceTestProofWithDefaults

`func NewCycleReviewEvidenceTestProofWithDefaults() *CycleReviewEvidenceTestProof`

NewCycleReviewEvidenceTestProofWithDefaults instantiates a new CycleReviewEvidenceTestProof object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChecks

`func (o *CycleReviewEvidenceTestProof) GetChecks() []CycleReviewEvidenceTestProofChecksInner`

GetChecks returns the Checks field if non-nil, zero value otherwise.

### GetChecksOk

`func (o *CycleReviewEvidenceTestProof) GetChecksOk() (*[]CycleReviewEvidenceTestProofChecksInner, bool)`

GetChecksOk returns a tuple with the Checks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecks

`func (o *CycleReviewEvidenceTestProof) SetChecks(v []CycleReviewEvidenceTestProofChecksInner)`

SetChecks sets Checks field to given value.


### GetReviewedAt

`func (o *CycleReviewEvidenceTestProof) GetReviewedAt() string`

GetReviewedAt returns the ReviewedAt field if non-nil, zero value otherwise.

### GetReviewedAtOk

`func (o *CycleReviewEvidenceTestProof) GetReviewedAtOk() (*string, bool)`

GetReviewedAtOk returns a tuple with the ReviewedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewedAt

`func (o *CycleReviewEvidenceTestProof) SetReviewedAt(v string)`

SetReviewedAt sets ReviewedAt field to given value.


### GetRevision

`func (o *CycleReviewEvidenceTestProof) GetRevision() string`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *CycleReviewEvidenceTestProof) GetRevisionOk() (*string, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *CycleReviewEvidenceTestProof) SetRevision(v string)`

SetRevision sets Revision field to given value.


### GetSteps

`func (o *CycleReviewEvidenceTestProof) GetSteps() []CycleReviewEvidenceTestProofStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *CycleReviewEvidenceTestProof) GetStepsOk() (*[]CycleReviewEvidenceTestProofStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *CycleReviewEvidenceTestProof) SetSteps(v []CycleReviewEvidenceTestProofStepsInner)`

SetSteps sets Steps field to given value.

### HasSteps

`func (o *CycleReviewEvidenceTestProof) HasSteps() bool`

HasSteps returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


