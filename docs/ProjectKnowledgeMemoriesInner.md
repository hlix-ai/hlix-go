# ProjectKnowledgeMemoriesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Category** | **string** |  |
**Confidence** | **float32** |  |
**CreatedAt** | **string** |  |
**Evidence** | Pointer to [**[]MemoryEvidenceInner**](MemoryEvidenceInner.md) |  | [optional]
**Id** | **string** |  |
**Key** | **string** |  |
**OrganizationId** | **string** |  |
**Scope** | **string** |  |
**ScopeId** | **string** |  |
**Score** | Pointer to **float32** |  | [optional]
**Source** | **string** |  |
**Status** | **string** |  |
**UpdatedAt** | **string** |  |
**Value** | **string** |  |

## Methods

### NewProjectKnowledgeMemoriesInner

`func NewProjectKnowledgeMemoriesInner(category string, confidence float32, createdAt string, id string, key string, organizationId string, scope string, scopeId string, source string, status string, updatedAt string, value string, ) *ProjectKnowledgeMemoriesInner`

NewProjectKnowledgeMemoriesInner instantiates a new ProjectKnowledgeMemoriesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectKnowledgeMemoriesInnerWithDefaults

`func NewProjectKnowledgeMemoriesInnerWithDefaults() *ProjectKnowledgeMemoriesInner`

NewProjectKnowledgeMemoriesInnerWithDefaults instantiates a new ProjectKnowledgeMemoriesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCategory

`func (o *ProjectKnowledgeMemoriesInner) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *ProjectKnowledgeMemoriesInner) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *ProjectKnowledgeMemoriesInner) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetConfidence

`func (o *ProjectKnowledgeMemoriesInner) GetConfidence() float32`

GetConfidence returns the Confidence field if non-nil, zero value otherwise.

### GetConfidenceOk

`func (o *ProjectKnowledgeMemoriesInner) GetConfidenceOk() (*float32, bool)`

GetConfidenceOk returns a tuple with the Confidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidence

`func (o *ProjectKnowledgeMemoriesInner) SetConfidence(v float32)`

SetConfidence sets Confidence field to given value.


### GetCreatedAt

`func (o *ProjectKnowledgeMemoriesInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ProjectKnowledgeMemoriesInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ProjectKnowledgeMemoriesInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetEvidence

`func (o *ProjectKnowledgeMemoriesInner) GetEvidence() []MemoryEvidenceInner`

GetEvidence returns the Evidence field if non-nil, zero value otherwise.

### GetEvidenceOk

`func (o *ProjectKnowledgeMemoriesInner) GetEvidenceOk() (*[]MemoryEvidenceInner, bool)`

GetEvidenceOk returns a tuple with the Evidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidence

`func (o *ProjectKnowledgeMemoriesInner) SetEvidence(v []MemoryEvidenceInner)`

SetEvidence sets Evidence field to given value.

### HasEvidence

`func (o *ProjectKnowledgeMemoriesInner) HasEvidence() bool`

HasEvidence returns a boolean if a field has been set.

### GetId

`func (o *ProjectKnowledgeMemoriesInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectKnowledgeMemoriesInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectKnowledgeMemoriesInner) SetId(v string)`

SetId sets Id field to given value.


### GetKey

`func (o *ProjectKnowledgeMemoriesInner) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *ProjectKnowledgeMemoriesInner) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *ProjectKnowledgeMemoriesInner) SetKey(v string)`

SetKey sets Key field to given value.


### GetOrganizationId

`func (o *ProjectKnowledgeMemoriesInner) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ProjectKnowledgeMemoriesInner) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ProjectKnowledgeMemoriesInner) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetScope

`func (o *ProjectKnowledgeMemoriesInner) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *ProjectKnowledgeMemoriesInner) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *ProjectKnowledgeMemoriesInner) SetScope(v string)`

SetScope sets Scope field to given value.


### GetScopeId

`func (o *ProjectKnowledgeMemoriesInner) GetScopeId() string`

GetScopeId returns the ScopeId field if non-nil, zero value otherwise.

### GetScopeIdOk

`func (o *ProjectKnowledgeMemoriesInner) GetScopeIdOk() (*string, bool)`

GetScopeIdOk returns a tuple with the ScopeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopeId

`func (o *ProjectKnowledgeMemoriesInner) SetScopeId(v string)`

SetScopeId sets ScopeId field to given value.


### GetScore

`func (o *ProjectKnowledgeMemoriesInner) GetScore() float32`

GetScore returns the Score field if non-nil, zero value otherwise.

### GetScoreOk

`func (o *ProjectKnowledgeMemoriesInner) GetScoreOk() (*float32, bool)`

GetScoreOk returns a tuple with the Score field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScore

`func (o *ProjectKnowledgeMemoriesInner) SetScore(v float32)`

SetScore sets Score field to given value.

### HasScore

`func (o *ProjectKnowledgeMemoriesInner) HasScore() bool`

HasScore returns a boolean if a field has been set.

### GetSource

`func (o *ProjectKnowledgeMemoriesInner) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ProjectKnowledgeMemoriesInner) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ProjectKnowledgeMemoriesInner) SetSource(v string)`

SetSource sets Source field to given value.


### GetStatus

`func (o *ProjectKnowledgeMemoriesInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProjectKnowledgeMemoriesInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProjectKnowledgeMemoriesInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetUpdatedAt

`func (o *ProjectKnowledgeMemoriesInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ProjectKnowledgeMemoriesInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ProjectKnowledgeMemoriesInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetValue

`func (o *ProjectKnowledgeMemoriesInner) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ProjectKnowledgeMemoriesInner) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ProjectKnowledgeMemoriesInner) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


