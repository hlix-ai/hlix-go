# ClusterBenchmarkListBenchmarksInnerLastRun

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | **string** |  |
**CaseCount** | **int32** |  |
**Cases** | [**ClusterBenchmarkListBenchmarksInnerLastRunCases**](ClusterBenchmarkListBenchmarksInnerLastRunCases.md) |  |
**ChargedMicros** | **NullableInt64** |  |
**ClusterRevisionId** | **string** |  |
**CreatedAt** | **string** |  |
**EstimateMicros** | **int64** |  |
**EstimateSamples** | **int32** |  |
**EstimateSource** | **string** |  |
**FinishedAt** | **NullableString** |  |
**Id** | **string** |  |
**Passed** | **int32** |  |
**ProjectId** | **string** |  |
**Scored** | **int32** |  |
**StartedBy** | **string** |  |
**Status** | **string** |  |

## Methods

### NewClusterBenchmarkListBenchmarksInnerLastRun

`func NewClusterBenchmarkListBenchmarksInnerLastRun(benchmark string, caseCount int32, cases ClusterBenchmarkListBenchmarksInnerLastRunCases, chargedMicros NullableInt64, clusterRevisionId string, createdAt string, estimateMicros int64, estimateSamples int32, estimateSource string, finishedAt NullableString, id string, passed int32, projectId string, scored int32, startedBy string, status string, ) *ClusterBenchmarkListBenchmarksInnerLastRun`

NewClusterBenchmarkListBenchmarksInnerLastRun instantiates a new ClusterBenchmarkListBenchmarksInnerLastRun object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterBenchmarkListBenchmarksInnerLastRunWithDefaults

`func NewClusterBenchmarkListBenchmarksInnerLastRunWithDefaults() *ClusterBenchmarkListBenchmarksInnerLastRun`

NewClusterBenchmarkListBenchmarksInnerLastRunWithDefaults instantiates a new ClusterBenchmarkListBenchmarksInnerLastRun object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBenchmark

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetBenchmark() string`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetBenchmarkOk() (*string, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetBenchmark(v string)`

SetBenchmark sets Benchmark field to given value.


### GetCaseCount

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetCaseCount() int32`

GetCaseCount returns the CaseCount field if non-nil, zero value otherwise.

### GetCaseCountOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetCaseCountOk() (*int32, bool)`

GetCaseCountOk returns a tuple with the CaseCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaseCount

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetCaseCount(v int32)`

SetCaseCount sets CaseCount field to given value.


### GetCases

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetCases() ClusterBenchmarkListBenchmarksInnerLastRunCases`

GetCases returns the Cases field if non-nil, zero value otherwise.

### GetCasesOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetCasesOk() (*ClusterBenchmarkListBenchmarksInnerLastRunCases, bool)`

GetCasesOk returns a tuple with the Cases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCases

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetCases(v ClusterBenchmarkListBenchmarksInnerLastRunCases)`

SetCases sets Cases field to given value.


### GetChargedMicros

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetChargedMicros() int64`

GetChargedMicros returns the ChargedMicros field if non-nil, zero value otherwise.

### GetChargedMicrosOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetChargedMicrosOk() (*int64, bool)`

GetChargedMicrosOk returns a tuple with the ChargedMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChargedMicros

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetChargedMicros(v int64)`

SetChargedMicros sets ChargedMicros field to given value.


### SetChargedMicrosNil

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetChargedMicrosNil(b bool)`

 SetChargedMicrosNil sets the value for ChargedMicros to be an explicit nil

### UnsetChargedMicros
`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) UnsetChargedMicros()`

UnsetChargedMicros ensures that no value is present for ChargedMicros, not even an explicit nil
### GetClusterRevisionId

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetClusterRevisionId() string`

GetClusterRevisionId returns the ClusterRevisionId field if non-nil, zero value otherwise.

### GetClusterRevisionIdOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetClusterRevisionIdOk() (*string, bool)`

GetClusterRevisionIdOk returns a tuple with the ClusterRevisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterRevisionId

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetClusterRevisionId(v string)`

SetClusterRevisionId sets ClusterRevisionId field to given value.


### GetCreatedAt

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetEstimateMicros

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetEstimateMicros() int64`

GetEstimateMicros returns the EstimateMicros field if non-nil, zero value otherwise.

### GetEstimateMicrosOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetEstimateMicrosOk() (*int64, bool)`

GetEstimateMicrosOk returns a tuple with the EstimateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateMicros

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetEstimateMicros(v int64)`

SetEstimateMicros sets EstimateMicros field to given value.


### GetEstimateSamples

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetEstimateSamples() int32`

GetEstimateSamples returns the EstimateSamples field if non-nil, zero value otherwise.

### GetEstimateSamplesOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetEstimateSamplesOk() (*int32, bool)`

GetEstimateSamplesOk returns a tuple with the EstimateSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSamples

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetEstimateSamples(v int32)`

SetEstimateSamples sets EstimateSamples field to given value.


### GetEstimateSource

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetEstimateSource() string`

GetEstimateSource returns the EstimateSource field if non-nil, zero value otherwise.

### GetEstimateSourceOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetEstimateSourceOk() (*string, bool)`

GetEstimateSourceOk returns a tuple with the EstimateSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSource

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetEstimateSource(v string)`

SetEstimateSource sets EstimateSource field to given value.


### GetFinishedAt

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetFinishedAt() string`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetFinishedAtOk() (*string, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetFinishedAt(v string)`

SetFinishedAt sets FinishedAt field to given value.


### SetFinishedAtNil

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetFinishedAtNil(b bool)`

 SetFinishedAtNil sets the value for FinishedAt to be an explicit nil

### UnsetFinishedAt
`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) UnsetFinishedAt()`

UnsetFinishedAt ensures that no value is present for FinishedAt, not even an explicit nil
### GetId

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetId(v string)`

SetId sets Id field to given value.


### GetPassed

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetPassed() int32`

GetPassed returns the Passed field if non-nil, zero value otherwise.

### GetPassedOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetPassedOk() (*int32, bool)`

GetPassedOk returns a tuple with the Passed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassed

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetPassed(v int32)`

SetPassed sets Passed field to given value.


### GetProjectId

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetScored

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetScored() int32`

GetScored returns the Scored field if non-nil, zero value otherwise.

### GetScoredOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetScoredOk() (*int32, bool)`

GetScoredOk returns a tuple with the Scored field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScored

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetScored(v int32)`

SetScored sets Scored field to given value.


### GetStartedBy

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetStartedBy() string`

GetStartedBy returns the StartedBy field if non-nil, zero value otherwise.

### GetStartedByOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetStartedByOk() (*string, bool)`

GetStartedByOk returns a tuple with the StartedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedBy

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetStartedBy(v string)`

SetStartedBy sets StartedBy field to given value.


### GetStatus

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterBenchmarkListBenchmarksInnerLastRun) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


