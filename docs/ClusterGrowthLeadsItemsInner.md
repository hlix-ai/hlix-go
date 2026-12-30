# ClusterGrowthLeadsItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Company** | [**ClusterGrowthLeadsItemsInnerCompany**](ClusterGrowthLeadsItemsInnerCompany.md) |  |
**CreatedAt** | **string** |  |
**Evidence** | [**[]ClusterGrowthCampaignsCampaignsInnerReachSampleEvidenceInner**](ClusterGrowthCampaignsCampaignsInnerReachSampleEvidenceInner.md) |  |
**FitScore** | **NullableInt32** |  |
**Id** | **string** |  |
**Person** | [**ClusterGrowthLeadsItemsInnerPerson**](ClusterGrowthLeadsItemsInnerPerson.md) |  |
**PlayId** | **string** |  |
**ProjectId** | **string** |  |
**ProjectName** | **string** |  |
**Provenance** | [**ClusterGrowthLeadsItemsInnerProvenance**](ClusterGrowthLeadsItemsInnerProvenance.md) |  |
**State** | **string** |  |
**Status** | **string** |  |
**UpdatedAt** | **string** |  |

## Methods

### NewClusterGrowthLeadsItemsInner

`func NewClusterGrowthLeadsItemsInner(company ClusterGrowthLeadsItemsInnerCompany, createdAt string, evidence []ClusterGrowthCampaignsCampaignsInnerReachSampleEvidenceInner, fitScore NullableInt32, id string, person ClusterGrowthLeadsItemsInnerPerson, playId string, projectId string, projectName string, provenance ClusterGrowthLeadsItemsInnerProvenance, state string, status string, updatedAt string, ) *ClusterGrowthLeadsItemsInner`

NewClusterGrowthLeadsItemsInner instantiates a new ClusterGrowthLeadsItemsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterGrowthLeadsItemsInnerWithDefaults

`func NewClusterGrowthLeadsItemsInnerWithDefaults() *ClusterGrowthLeadsItemsInner`

NewClusterGrowthLeadsItemsInnerWithDefaults instantiates a new ClusterGrowthLeadsItemsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCompany

`func (o *ClusterGrowthLeadsItemsInner) GetCompany() ClusterGrowthLeadsItemsInnerCompany`

GetCompany returns the Company field if non-nil, zero value otherwise.

### GetCompanyOk

`func (o *ClusterGrowthLeadsItemsInner) GetCompanyOk() (*ClusterGrowthLeadsItemsInnerCompany, bool)`

GetCompanyOk returns a tuple with the Company field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompany

`func (o *ClusterGrowthLeadsItemsInner) SetCompany(v ClusterGrowthLeadsItemsInnerCompany)`

SetCompany sets Company field to given value.


### GetCreatedAt

`func (o *ClusterGrowthLeadsItemsInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClusterGrowthLeadsItemsInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClusterGrowthLeadsItemsInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetEvidence

`func (o *ClusterGrowthLeadsItemsInner) GetEvidence() []ClusterGrowthCampaignsCampaignsInnerReachSampleEvidenceInner`

GetEvidence returns the Evidence field if non-nil, zero value otherwise.

### GetEvidenceOk

`func (o *ClusterGrowthLeadsItemsInner) GetEvidenceOk() (*[]ClusterGrowthCampaignsCampaignsInnerReachSampleEvidenceInner, bool)`

GetEvidenceOk returns a tuple with the Evidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidence

`func (o *ClusterGrowthLeadsItemsInner) SetEvidence(v []ClusterGrowthCampaignsCampaignsInnerReachSampleEvidenceInner)`

SetEvidence sets Evidence field to given value.


### GetFitScore

`func (o *ClusterGrowthLeadsItemsInner) GetFitScore() int32`

GetFitScore returns the FitScore field if non-nil, zero value otherwise.

### GetFitScoreOk

`func (o *ClusterGrowthLeadsItemsInner) GetFitScoreOk() (*int32, bool)`

GetFitScoreOk returns a tuple with the FitScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFitScore

`func (o *ClusterGrowthLeadsItemsInner) SetFitScore(v int32)`

SetFitScore sets FitScore field to given value.


### SetFitScoreNil

`func (o *ClusterGrowthLeadsItemsInner) SetFitScoreNil(b bool)`

 SetFitScoreNil sets the value for FitScore to be an explicit nil

### UnsetFitScore
`func (o *ClusterGrowthLeadsItemsInner) UnsetFitScore()`

UnsetFitScore ensures that no value is present for FitScore, not even an explicit nil
### GetId

`func (o *ClusterGrowthLeadsItemsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterGrowthLeadsItemsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterGrowthLeadsItemsInner) SetId(v string)`

SetId sets Id field to given value.


### GetPerson

`func (o *ClusterGrowthLeadsItemsInner) GetPerson() ClusterGrowthLeadsItemsInnerPerson`

GetPerson returns the Person field if non-nil, zero value otherwise.

### GetPersonOk

`func (o *ClusterGrowthLeadsItemsInner) GetPersonOk() (*ClusterGrowthLeadsItemsInnerPerson, bool)`

GetPersonOk returns a tuple with the Person field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPerson

`func (o *ClusterGrowthLeadsItemsInner) SetPerson(v ClusterGrowthLeadsItemsInnerPerson)`

SetPerson sets Person field to given value.


### GetPlayId

`func (o *ClusterGrowthLeadsItemsInner) GetPlayId() string`

GetPlayId returns the PlayId field if non-nil, zero value otherwise.

### GetPlayIdOk

`func (o *ClusterGrowthLeadsItemsInner) GetPlayIdOk() (*string, bool)`

GetPlayIdOk returns a tuple with the PlayId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlayId

`func (o *ClusterGrowthLeadsItemsInner) SetPlayId(v string)`

SetPlayId sets PlayId field to given value.


### GetProjectId

`func (o *ClusterGrowthLeadsItemsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterGrowthLeadsItemsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterGrowthLeadsItemsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *ClusterGrowthLeadsItemsInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *ClusterGrowthLeadsItemsInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *ClusterGrowthLeadsItemsInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetProvenance

`func (o *ClusterGrowthLeadsItemsInner) GetProvenance() ClusterGrowthLeadsItemsInnerProvenance`

GetProvenance returns the Provenance field if non-nil, zero value otherwise.

### GetProvenanceOk

`func (o *ClusterGrowthLeadsItemsInner) GetProvenanceOk() (*ClusterGrowthLeadsItemsInnerProvenance, bool)`

GetProvenanceOk returns a tuple with the Provenance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvenance

`func (o *ClusterGrowthLeadsItemsInner) SetProvenance(v ClusterGrowthLeadsItemsInnerProvenance)`

SetProvenance sets Provenance field to given value.


### GetState

`func (o *ClusterGrowthLeadsItemsInner) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ClusterGrowthLeadsItemsInner) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ClusterGrowthLeadsItemsInner) SetState(v string)`

SetState sets State field to given value.


### GetStatus

`func (o *ClusterGrowthLeadsItemsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterGrowthLeadsItemsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterGrowthLeadsItemsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetUpdatedAt

`func (o *ClusterGrowthLeadsItemsInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ClusterGrowthLeadsItemsInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ClusterGrowthLeadsItemsInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


