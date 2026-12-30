# TaskWithInsight

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentId** | **NullableString** |  |
**Cost** | Pointer to [**CycleDetailCost**](CycleDetailCost.md) |  | [optional]
**CreatedAt** | **string** |  |
**CurrentStage** | **NullableString** |  |
**CycleId** | **NullableString** |  |
**CycleKind** | Pointer to **string** |  | [optional]
**DeliveryEvidence** | Pointer to [**CycleDetailTasksInnerDeliveryEvidence**](CycleDetailTasksInnerDeliveryEvidence.md) |  | [optional]
**Description** | **string** |  |
**DoingSince** | **NullableString** |  |
**DoneAt** | **NullableString** |  |
**DoneWhen** | **NullableString** |  |
**EstimateMicros** | Pointer to **int64** |  | [optional]
**EstimateSamples** | Pointer to **int32** |  | [optional]
**EstimateSource** | Pointer to **string** |  | [optional]
**HeadSha** | **NullableString** |  |
**Id** | **string** |  |
**ImplementationPlan** | **NullableString** |  |
**Iteration** | **int32** |  |
**Metadata** | **interface{}** |  |
**Note** | **NullableString** |  |
**OrganizationId** | **string** |  |
**Pipeline** | **interface{}** |  |
**ProjectId** | **string** |  |
**RepoId** | **NullableString** |  |
**RequirementsSummary** | **NullableString** |  |
**ReviewFeedback** | **NullableString** |  |
**ReviewRounds** | **int32** |  |
**Running** | Pointer to [**CycleDetailTasksInnerRunning**](CycleDetailTasksInnerRunning.md) |  | [optional]
**SortOrder** | **int32** |  |
**Source** | **string** |  |
**Status** | **string** |  |
**Title** | **NullableString** |  |
**UpdatedAt** | **string** |  |

## Methods

### NewTaskWithInsight

`func NewTaskWithInsight(agentId NullableString, createdAt string, currentStage NullableString, cycleId NullableString, description string, doingSince NullableString, doneAt NullableString, doneWhen NullableString, headSha NullableString, id string, implementationPlan NullableString, iteration int32, metadata interface{}, note NullableString, organizationId string, pipeline interface{}, projectId string, repoId NullableString, requirementsSummary NullableString, reviewFeedback NullableString, reviewRounds int32, sortOrder int32, source string, status string, title NullableString, updatedAt string, ) *TaskWithInsight`

NewTaskWithInsight instantiates a new TaskWithInsight object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTaskWithInsightWithDefaults

`func NewTaskWithInsightWithDefaults() *TaskWithInsight`

NewTaskWithInsightWithDefaults instantiates a new TaskWithInsight object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentId

`func (o *TaskWithInsight) GetAgentId() string`

GetAgentId returns the AgentId field if non-nil, zero value otherwise.

### GetAgentIdOk

`func (o *TaskWithInsight) GetAgentIdOk() (*string, bool)`

GetAgentIdOk returns a tuple with the AgentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentId

`func (o *TaskWithInsight) SetAgentId(v string)`

SetAgentId sets AgentId field to given value.


### SetAgentIdNil

`func (o *TaskWithInsight) SetAgentIdNil(b bool)`

 SetAgentIdNil sets the value for AgentId to be an explicit nil

### UnsetAgentId
`func (o *TaskWithInsight) UnsetAgentId()`

UnsetAgentId ensures that no value is present for AgentId, not even an explicit nil
### GetCost

`func (o *TaskWithInsight) GetCost() CycleDetailCost`

GetCost returns the Cost field if non-nil, zero value otherwise.

### GetCostOk

`func (o *TaskWithInsight) GetCostOk() (*CycleDetailCost, bool)`

GetCostOk returns a tuple with the Cost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCost

`func (o *TaskWithInsight) SetCost(v CycleDetailCost)`

SetCost sets Cost field to given value.

### HasCost

`func (o *TaskWithInsight) HasCost() bool`

HasCost returns a boolean if a field has been set.

### GetCreatedAt

`func (o *TaskWithInsight) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *TaskWithInsight) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *TaskWithInsight) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCurrentStage

`func (o *TaskWithInsight) GetCurrentStage() string`

GetCurrentStage returns the CurrentStage field if non-nil, zero value otherwise.

### GetCurrentStageOk

`func (o *TaskWithInsight) GetCurrentStageOk() (*string, bool)`

GetCurrentStageOk returns a tuple with the CurrentStage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentStage

`func (o *TaskWithInsight) SetCurrentStage(v string)`

SetCurrentStage sets CurrentStage field to given value.


### SetCurrentStageNil

`func (o *TaskWithInsight) SetCurrentStageNil(b bool)`

 SetCurrentStageNil sets the value for CurrentStage to be an explicit nil

### UnsetCurrentStage
`func (o *TaskWithInsight) UnsetCurrentStage()`

UnsetCurrentStage ensures that no value is present for CurrentStage, not even an explicit nil
### GetCycleId

`func (o *TaskWithInsight) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *TaskWithInsight) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *TaskWithInsight) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *TaskWithInsight) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *TaskWithInsight) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetCycleKind

`func (o *TaskWithInsight) GetCycleKind() string`

GetCycleKind returns the CycleKind field if non-nil, zero value otherwise.

### GetCycleKindOk

`func (o *TaskWithInsight) GetCycleKindOk() (*string, bool)`

GetCycleKindOk returns a tuple with the CycleKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleKind

`func (o *TaskWithInsight) SetCycleKind(v string)`

SetCycleKind sets CycleKind field to given value.

### HasCycleKind

`func (o *TaskWithInsight) HasCycleKind() bool`

HasCycleKind returns a boolean if a field has been set.

### GetDeliveryEvidence

`func (o *TaskWithInsight) GetDeliveryEvidence() CycleDetailTasksInnerDeliveryEvidence`

GetDeliveryEvidence returns the DeliveryEvidence field if non-nil, zero value otherwise.

### GetDeliveryEvidenceOk

`func (o *TaskWithInsight) GetDeliveryEvidenceOk() (*CycleDetailTasksInnerDeliveryEvidence, bool)`

GetDeliveryEvidenceOk returns a tuple with the DeliveryEvidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryEvidence

`func (o *TaskWithInsight) SetDeliveryEvidence(v CycleDetailTasksInnerDeliveryEvidence)`

SetDeliveryEvidence sets DeliveryEvidence field to given value.

### HasDeliveryEvidence

`func (o *TaskWithInsight) HasDeliveryEvidence() bool`

HasDeliveryEvidence returns a boolean if a field has been set.

### GetDescription

`func (o *TaskWithInsight) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *TaskWithInsight) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *TaskWithInsight) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDoingSince

`func (o *TaskWithInsight) GetDoingSince() string`

GetDoingSince returns the DoingSince field if non-nil, zero value otherwise.

### GetDoingSinceOk

`func (o *TaskWithInsight) GetDoingSinceOk() (*string, bool)`

GetDoingSinceOk returns a tuple with the DoingSince field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDoingSince

`func (o *TaskWithInsight) SetDoingSince(v string)`

SetDoingSince sets DoingSince field to given value.


### SetDoingSinceNil

`func (o *TaskWithInsight) SetDoingSinceNil(b bool)`

 SetDoingSinceNil sets the value for DoingSince to be an explicit nil

### UnsetDoingSince
`func (o *TaskWithInsight) UnsetDoingSince()`

UnsetDoingSince ensures that no value is present for DoingSince, not even an explicit nil
### GetDoneAt

`func (o *TaskWithInsight) GetDoneAt() string`

GetDoneAt returns the DoneAt field if non-nil, zero value otherwise.

### GetDoneAtOk

`func (o *TaskWithInsight) GetDoneAtOk() (*string, bool)`

GetDoneAtOk returns a tuple with the DoneAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDoneAt

`func (o *TaskWithInsight) SetDoneAt(v string)`

SetDoneAt sets DoneAt field to given value.


### SetDoneAtNil

`func (o *TaskWithInsight) SetDoneAtNil(b bool)`

 SetDoneAtNil sets the value for DoneAt to be an explicit nil

### UnsetDoneAt
`func (o *TaskWithInsight) UnsetDoneAt()`

UnsetDoneAt ensures that no value is present for DoneAt, not even an explicit nil
### GetDoneWhen

`func (o *TaskWithInsight) GetDoneWhen() string`

GetDoneWhen returns the DoneWhen field if non-nil, zero value otherwise.

### GetDoneWhenOk

`func (o *TaskWithInsight) GetDoneWhenOk() (*string, bool)`

GetDoneWhenOk returns a tuple with the DoneWhen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDoneWhen

`func (o *TaskWithInsight) SetDoneWhen(v string)`

SetDoneWhen sets DoneWhen field to given value.


### SetDoneWhenNil

`func (o *TaskWithInsight) SetDoneWhenNil(b bool)`

 SetDoneWhenNil sets the value for DoneWhen to be an explicit nil

### UnsetDoneWhen
`func (o *TaskWithInsight) UnsetDoneWhen()`

UnsetDoneWhen ensures that no value is present for DoneWhen, not even an explicit nil
### GetEstimateMicros

`func (o *TaskWithInsight) GetEstimateMicros() int64`

GetEstimateMicros returns the EstimateMicros field if non-nil, zero value otherwise.

### GetEstimateMicrosOk

`func (o *TaskWithInsight) GetEstimateMicrosOk() (*int64, bool)`

GetEstimateMicrosOk returns a tuple with the EstimateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateMicros

`func (o *TaskWithInsight) SetEstimateMicros(v int64)`

SetEstimateMicros sets EstimateMicros field to given value.

### HasEstimateMicros

`func (o *TaskWithInsight) HasEstimateMicros() bool`

HasEstimateMicros returns a boolean if a field has been set.

### GetEstimateSamples

`func (o *TaskWithInsight) GetEstimateSamples() int32`

GetEstimateSamples returns the EstimateSamples field if non-nil, zero value otherwise.

### GetEstimateSamplesOk

`func (o *TaskWithInsight) GetEstimateSamplesOk() (*int32, bool)`

GetEstimateSamplesOk returns a tuple with the EstimateSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSamples

`func (o *TaskWithInsight) SetEstimateSamples(v int32)`

SetEstimateSamples sets EstimateSamples field to given value.

### HasEstimateSamples

`func (o *TaskWithInsight) HasEstimateSamples() bool`

HasEstimateSamples returns a boolean if a field has been set.

### GetEstimateSource

`func (o *TaskWithInsight) GetEstimateSource() string`

GetEstimateSource returns the EstimateSource field if non-nil, zero value otherwise.

### GetEstimateSourceOk

`func (o *TaskWithInsight) GetEstimateSourceOk() (*string, bool)`

GetEstimateSourceOk returns a tuple with the EstimateSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSource

`func (o *TaskWithInsight) SetEstimateSource(v string)`

SetEstimateSource sets EstimateSource field to given value.

### HasEstimateSource

`func (o *TaskWithInsight) HasEstimateSource() bool`

HasEstimateSource returns a boolean if a field has been set.

### GetHeadSha

`func (o *TaskWithInsight) GetHeadSha() string`

GetHeadSha returns the HeadSha field if non-nil, zero value otherwise.

### GetHeadShaOk

`func (o *TaskWithInsight) GetHeadShaOk() (*string, bool)`

GetHeadShaOk returns a tuple with the HeadSha field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadSha

`func (o *TaskWithInsight) SetHeadSha(v string)`

SetHeadSha sets HeadSha field to given value.


### SetHeadShaNil

`func (o *TaskWithInsight) SetHeadShaNil(b bool)`

 SetHeadShaNil sets the value for HeadSha to be an explicit nil

### UnsetHeadSha
`func (o *TaskWithInsight) UnsetHeadSha()`

UnsetHeadSha ensures that no value is present for HeadSha, not even an explicit nil
### GetId

`func (o *TaskWithInsight) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *TaskWithInsight) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *TaskWithInsight) SetId(v string)`

SetId sets Id field to given value.


### GetImplementationPlan

`func (o *TaskWithInsight) GetImplementationPlan() string`

GetImplementationPlan returns the ImplementationPlan field if non-nil, zero value otherwise.

### GetImplementationPlanOk

`func (o *TaskWithInsight) GetImplementationPlanOk() (*string, bool)`

GetImplementationPlanOk returns a tuple with the ImplementationPlan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImplementationPlan

`func (o *TaskWithInsight) SetImplementationPlan(v string)`

SetImplementationPlan sets ImplementationPlan field to given value.


### SetImplementationPlanNil

`func (o *TaskWithInsight) SetImplementationPlanNil(b bool)`

 SetImplementationPlanNil sets the value for ImplementationPlan to be an explicit nil

### UnsetImplementationPlan
`func (o *TaskWithInsight) UnsetImplementationPlan()`

UnsetImplementationPlan ensures that no value is present for ImplementationPlan, not even an explicit nil
### GetIteration

`func (o *TaskWithInsight) GetIteration() int32`

GetIteration returns the Iteration field if non-nil, zero value otherwise.

### GetIterationOk

`func (o *TaskWithInsight) GetIterationOk() (*int32, bool)`

GetIterationOk returns a tuple with the Iteration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIteration

`func (o *TaskWithInsight) SetIteration(v int32)`

SetIteration sets Iteration field to given value.


### GetMetadata

`func (o *TaskWithInsight) GetMetadata() interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *TaskWithInsight) GetMetadataOk() (*interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *TaskWithInsight) SetMetadata(v interface{})`

SetMetadata sets Metadata field to given value.


### SetMetadataNil

`func (o *TaskWithInsight) SetMetadataNil(b bool)`

 SetMetadataNil sets the value for Metadata to be an explicit nil

### UnsetMetadata
`func (o *TaskWithInsight) UnsetMetadata()`

UnsetMetadata ensures that no value is present for Metadata, not even an explicit nil
### GetNote

`func (o *TaskWithInsight) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *TaskWithInsight) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *TaskWithInsight) SetNote(v string)`

SetNote sets Note field to given value.


### SetNoteNil

`func (o *TaskWithInsight) SetNoteNil(b bool)`

 SetNoteNil sets the value for Note to be an explicit nil

### UnsetNote
`func (o *TaskWithInsight) UnsetNote()`

UnsetNote ensures that no value is present for Note, not even an explicit nil
### GetOrganizationId

`func (o *TaskWithInsight) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *TaskWithInsight) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *TaskWithInsight) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetPipeline

`func (o *TaskWithInsight) GetPipeline() interface{}`

GetPipeline returns the Pipeline field if non-nil, zero value otherwise.

### GetPipelineOk

`func (o *TaskWithInsight) GetPipelineOk() (*interface{}, bool)`

GetPipelineOk returns a tuple with the Pipeline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPipeline

`func (o *TaskWithInsight) SetPipeline(v interface{})`

SetPipeline sets Pipeline field to given value.


### SetPipelineNil

`func (o *TaskWithInsight) SetPipelineNil(b bool)`

 SetPipelineNil sets the value for Pipeline to be an explicit nil

### UnsetPipeline
`func (o *TaskWithInsight) UnsetPipeline()`

UnsetPipeline ensures that no value is present for Pipeline, not even an explicit nil
### GetProjectId

`func (o *TaskWithInsight) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *TaskWithInsight) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *TaskWithInsight) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRepoId

`func (o *TaskWithInsight) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *TaskWithInsight) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *TaskWithInsight) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.


### SetRepoIdNil

`func (o *TaskWithInsight) SetRepoIdNil(b bool)`

 SetRepoIdNil sets the value for RepoId to be an explicit nil

### UnsetRepoId
`func (o *TaskWithInsight) UnsetRepoId()`

UnsetRepoId ensures that no value is present for RepoId, not even an explicit nil
### GetRequirementsSummary

`func (o *TaskWithInsight) GetRequirementsSummary() string`

GetRequirementsSummary returns the RequirementsSummary field if non-nil, zero value otherwise.

### GetRequirementsSummaryOk

`func (o *TaskWithInsight) GetRequirementsSummaryOk() (*string, bool)`

GetRequirementsSummaryOk returns a tuple with the RequirementsSummary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequirementsSummary

`func (o *TaskWithInsight) SetRequirementsSummary(v string)`

SetRequirementsSummary sets RequirementsSummary field to given value.


### SetRequirementsSummaryNil

`func (o *TaskWithInsight) SetRequirementsSummaryNil(b bool)`

 SetRequirementsSummaryNil sets the value for RequirementsSummary to be an explicit nil

### UnsetRequirementsSummary
`func (o *TaskWithInsight) UnsetRequirementsSummary()`

UnsetRequirementsSummary ensures that no value is present for RequirementsSummary, not even an explicit nil
### GetReviewFeedback

`func (o *TaskWithInsight) GetReviewFeedback() string`

GetReviewFeedback returns the ReviewFeedback field if non-nil, zero value otherwise.

### GetReviewFeedbackOk

`func (o *TaskWithInsight) GetReviewFeedbackOk() (*string, bool)`

GetReviewFeedbackOk returns a tuple with the ReviewFeedback field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewFeedback

`func (o *TaskWithInsight) SetReviewFeedback(v string)`

SetReviewFeedback sets ReviewFeedback field to given value.


### SetReviewFeedbackNil

`func (o *TaskWithInsight) SetReviewFeedbackNil(b bool)`

 SetReviewFeedbackNil sets the value for ReviewFeedback to be an explicit nil

### UnsetReviewFeedback
`func (o *TaskWithInsight) UnsetReviewFeedback()`

UnsetReviewFeedback ensures that no value is present for ReviewFeedback, not even an explicit nil
### GetReviewRounds

`func (o *TaskWithInsight) GetReviewRounds() int32`

GetReviewRounds returns the ReviewRounds field if non-nil, zero value otherwise.

### GetReviewRoundsOk

`func (o *TaskWithInsight) GetReviewRoundsOk() (*int32, bool)`

GetReviewRoundsOk returns a tuple with the ReviewRounds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewRounds

`func (o *TaskWithInsight) SetReviewRounds(v int32)`

SetReviewRounds sets ReviewRounds field to given value.


### GetRunning

`func (o *TaskWithInsight) GetRunning() CycleDetailTasksInnerRunning`

GetRunning returns the Running field if non-nil, zero value otherwise.

### GetRunningOk

`func (o *TaskWithInsight) GetRunningOk() (*CycleDetailTasksInnerRunning, bool)`

GetRunningOk returns a tuple with the Running field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunning

`func (o *TaskWithInsight) SetRunning(v CycleDetailTasksInnerRunning)`

SetRunning sets Running field to given value.

### HasRunning

`func (o *TaskWithInsight) HasRunning() bool`

HasRunning returns a boolean if a field has been set.

### GetSortOrder

`func (o *TaskWithInsight) GetSortOrder() int32`

GetSortOrder returns the SortOrder field if non-nil, zero value otherwise.

### GetSortOrderOk

`func (o *TaskWithInsight) GetSortOrderOk() (*int32, bool)`

GetSortOrderOk returns a tuple with the SortOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSortOrder

`func (o *TaskWithInsight) SetSortOrder(v int32)`

SetSortOrder sets SortOrder field to given value.


### GetSource

`func (o *TaskWithInsight) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *TaskWithInsight) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *TaskWithInsight) SetSource(v string)`

SetSource sets Source field to given value.


### GetStatus

`func (o *TaskWithInsight) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *TaskWithInsight) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *TaskWithInsight) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTitle

`func (o *TaskWithInsight) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *TaskWithInsight) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *TaskWithInsight) SetTitle(v string)`

SetTitle sets Title field to given value.


### SetTitleNil

`func (o *TaskWithInsight) SetTitleNil(b bool)`

 SetTitleNil sets the value for Title to be an explicit nil

### UnsetTitle
`func (o *TaskWithInsight) UnsetTitle()`

UnsetTitle ensures that no value is present for Title, not even an explicit nil
### GetUpdatedAt

`func (o *TaskWithInsight) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *TaskWithInsight) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *TaskWithInsight) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


