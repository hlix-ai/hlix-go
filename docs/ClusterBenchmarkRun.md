# ClusterBenchmarkRun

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
**Results** | [**[]ClusterBenchmarkRunResultsInner**](ClusterBenchmarkRunResultsInner.md) |  |
**Scored** | **int32** |  |
**StartedBy** | **string** |  |
**Status** | **string** |  |

## Methods

### NewClusterBenchmarkRun

`func NewClusterBenchmarkRun(benchmark string, caseCount int32, cases ClusterBenchmarkListBenchmarksInnerLastRunCases, chargedMicros NullableInt64, clusterRevisionId string, createdAt string, estimateMicros int64, estimateSamples int32, estimateSource string, finishedAt NullableString, id string, passed int32, projectId string, results []ClusterBenchmarkRunResultsInner, scored int32, startedBy string, status string, ) *ClusterBenchmarkRun`

NewClusterBenchmarkRun instantiates a new ClusterBenchmarkRun object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterBenchmarkRunWithDefaults

`func NewClusterBenchmarkRunWithDefaults() *ClusterBenchmarkRun`

NewClusterBenchmarkRunWithDefaults instantiates a new ClusterBenchmarkRun object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBenchmark

`func (o *ClusterBenchmarkRun) GetBenchmark() string`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *ClusterBenchmarkRun) GetBenchmarkOk() (*string, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *ClusterBenchmarkRun) SetBenchmark(v string)`

SetBenchmark sets Benchmark field to given value.


### GetCaseCount

`func (o *ClusterBenchmarkRun) GetCaseCount() int32`

GetCaseCount returns the CaseCount field if non-nil, zero value otherwise.

### GetCaseCountOk

`func (o *ClusterBenchmarkRun) GetCaseCountOk() (*int32, bool)`

GetCaseCountOk returns a tuple with the CaseCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaseCount

`func (o *ClusterBenchmarkRun) SetCaseCount(v int32)`

SetCaseCount sets CaseCount field to given value.


### GetCases

`func (o *ClusterBenchmarkRun) GetCases() ClusterBenchmarkListBenchmarksInnerLastRunCases`

GetCases returns the Cases field if non-nil, zero value otherwise.

### GetCasesOk

`func (o *ClusterBenchmarkRun) GetCasesOk() (*ClusterBenchmarkListBenchmarksInnerLastRunCases, bool)`

GetCasesOk returns a tuple with the Cases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCases

`func (o *ClusterBenchmarkRun) SetCases(v ClusterBenchmarkListBenchmarksInnerLastRunCases)`

SetCases sets Cases field to given value.


### GetChargedMicros

`func (o *ClusterBenchmarkRun) GetChargedMicros() int64`

GetChargedMicros returns the ChargedMicros field if non-nil, zero value otherwise.

### GetChargedMicrosOk

`func (o *ClusterBenchmarkRun) GetChargedMicrosOk() (*int64, bool)`

GetChargedMicrosOk returns a tuple with the ChargedMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChargedMicros

`func (o *ClusterBenchmarkRun) SetChargedMicros(v int64)`

SetChargedMicros sets ChargedMicros field to given value.


### SetChargedMicrosNil

`func (o *ClusterBenchmarkRun) SetChargedMicrosNil(b bool)`

 SetChargedMicrosNil sets the value for ChargedMicros to be an explicit nil

### UnsetChargedMicros
`func (o *ClusterBenchmarkRun) UnsetChargedMicros()`

UnsetChargedMicros ensures that no value is present for ChargedMicros, not even an explicit nil
### GetClusterRevisionId

`func (o *ClusterBenchmarkRun) GetClusterRevisionId() string`

GetClusterRevisionId returns the ClusterRevisionId field if non-nil, zero value otherwise.

### GetClusterRevisionIdOk

`func (o *ClusterBenchmarkRun) GetClusterRevisionIdOk() (*string, bool)`

GetClusterRevisionIdOk returns a tuple with the ClusterRevisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterRevisionId

`func (o *ClusterBenchmarkRun) SetClusterRevisionId(v string)`

SetClusterRevisionId sets ClusterRevisionId field to given value.


### GetCreatedAt

`func (o *ClusterBenchmarkRun) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClusterBenchmarkRun) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClusterBenchmarkRun) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetEstimateMicros

`func (o *ClusterBenchmarkRun) GetEstimateMicros() int64`

GetEstimateMicros returns the EstimateMicros field if non-nil, zero value otherwise.

### GetEstimateMicrosOk

`func (o *ClusterBenchmarkRun) GetEstimateMicrosOk() (*int64, bool)`

GetEstimateMicrosOk returns a tuple with the EstimateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateMicros

`func (o *ClusterBenchmarkRun) SetEstimateMicros(v int64)`

SetEstimateMicros sets EstimateMicros field to given value.


### GetEstimateSamples

`func (o *ClusterBenchmarkRun) GetEstimateSamples() int32`

GetEstimateSamples returns the EstimateSamples field if non-nil, zero value otherwise.

### GetEstimateSamplesOk

`func (o *ClusterBenchmarkRun) GetEstimateSamplesOk() (*int32, bool)`

GetEstimateSamplesOk returns a tuple with the EstimateSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSamples

`func (o *ClusterBenchmarkRun) SetEstimateSamples(v int32)`

SetEstimateSamples sets EstimateSamples field to given value.


### GetEstimateSource

`func (o *ClusterBenchmarkRun) GetEstimateSource() string`

GetEstimateSource returns the EstimateSource field if non-nil, zero value otherwise.

### GetEstimateSourceOk

`func (o *ClusterBenchmarkRun) GetEstimateSourceOk() (*string, bool)`

GetEstimateSourceOk returns a tuple with the EstimateSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSource

`func (o *ClusterBenchmarkRun) SetEstimateSource(v string)`

SetEstimateSource sets EstimateSource field to given value.


### GetFinishedAt

`func (o *ClusterBenchmarkRun) GetFinishedAt() string`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *ClusterBenchmarkRun) GetFinishedAtOk() (*string, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *ClusterBenchmarkRun) SetFinishedAt(v string)`

SetFinishedAt sets FinishedAt field to given value.


### SetFinishedAtNil

`func (o *ClusterBenchmarkRun) SetFinishedAtNil(b bool)`

 SetFinishedAtNil sets the value for FinishedAt to be an explicit nil

### UnsetFinishedAt
`func (o *ClusterBenchmarkRun) UnsetFinishedAt()`

UnsetFinishedAt ensures that no value is present for FinishedAt, not even an explicit nil
### GetId

`func (o *ClusterBenchmarkRun) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterBenchmarkRun) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterBenchmarkRun) SetId(v string)`

SetId sets Id field to given value.


### GetPassed

`func (o *ClusterBenchmarkRun) GetPassed() int32`

GetPassed returns the Passed field if non-nil, zero value otherwise.

### GetPassedOk

`func (o *ClusterBenchmarkRun) GetPassedOk() (*int32, bool)`

GetPassedOk returns a tuple with the Passed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassed

`func (o *ClusterBenchmarkRun) SetPassed(v int32)`

SetPassed sets Passed field to given value.


### GetProjectId

`func (o *ClusterBenchmarkRun) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterBenchmarkRun) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterBenchmarkRun) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetResults

`func (o *ClusterBenchmarkRun) GetResults() []ClusterBenchmarkRunResultsInner`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *ClusterBenchmarkRun) GetResultsOk() (*[]ClusterBenchmarkRunResultsInner, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *ClusterBenchmarkRun) SetResults(v []ClusterBenchmarkRunResultsInner)`

SetResults sets Results field to given value.


### GetScored

`func (o *ClusterBenchmarkRun) GetScored() int32`

GetScored returns the Scored field if non-nil, zero value otherwise.

### GetScoredOk

`func (o *ClusterBenchmarkRun) GetScoredOk() (*int32, bool)`

GetScoredOk returns a tuple with the Scored field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScored

`func (o *ClusterBenchmarkRun) SetScored(v int32)`

SetScored sets Scored field to given value.


### GetStartedBy

`func (o *ClusterBenchmarkRun) GetStartedBy() string`

GetStartedBy returns the StartedBy field if non-nil, zero value otherwise.

### GetStartedByOk

`func (o *ClusterBenchmarkRun) GetStartedByOk() (*string, bool)`

GetStartedByOk returns a tuple with the StartedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedBy

`func (o *ClusterBenchmarkRun) SetStartedBy(v string)`

SetStartedBy sets StartedBy field to given value.


### GetStatus

`func (o *ClusterBenchmarkRun) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterBenchmarkRun) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterBenchmarkRun) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


