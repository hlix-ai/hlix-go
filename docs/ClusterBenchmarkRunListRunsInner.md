# ClusterBenchmarkRunListRunsInner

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

### NewClusterBenchmarkRunListRunsInner

`func NewClusterBenchmarkRunListRunsInner(benchmark string, caseCount int32, cases ClusterBenchmarkListBenchmarksInnerLastRunCases, chargedMicros NullableInt64, clusterRevisionId string, createdAt string, estimateMicros int64, estimateSamples int32, estimateSource string, finishedAt NullableString, id string, passed int32, projectId string, scored int32, startedBy string, status string, ) *ClusterBenchmarkRunListRunsInner`

NewClusterBenchmarkRunListRunsInner instantiates a new ClusterBenchmarkRunListRunsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterBenchmarkRunListRunsInnerWithDefaults

`func NewClusterBenchmarkRunListRunsInnerWithDefaults() *ClusterBenchmarkRunListRunsInner`

NewClusterBenchmarkRunListRunsInnerWithDefaults instantiates a new ClusterBenchmarkRunListRunsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBenchmark

`func (o *ClusterBenchmarkRunListRunsInner) GetBenchmark() string`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *ClusterBenchmarkRunListRunsInner) GetBenchmarkOk() (*string, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *ClusterBenchmarkRunListRunsInner) SetBenchmark(v string)`

SetBenchmark sets Benchmark field to given value.


### GetCaseCount

`func (o *ClusterBenchmarkRunListRunsInner) GetCaseCount() int32`

GetCaseCount returns the CaseCount field if non-nil, zero value otherwise.

### GetCaseCountOk

`func (o *ClusterBenchmarkRunListRunsInner) GetCaseCountOk() (*int32, bool)`

GetCaseCountOk returns a tuple with the CaseCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaseCount

`func (o *ClusterBenchmarkRunListRunsInner) SetCaseCount(v int32)`

SetCaseCount sets CaseCount field to given value.


### GetCases

`func (o *ClusterBenchmarkRunListRunsInner) GetCases() ClusterBenchmarkListBenchmarksInnerLastRunCases`

GetCases returns the Cases field if non-nil, zero value otherwise.

### GetCasesOk

`func (o *ClusterBenchmarkRunListRunsInner) GetCasesOk() (*ClusterBenchmarkListBenchmarksInnerLastRunCases, bool)`

GetCasesOk returns a tuple with the Cases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCases

`func (o *ClusterBenchmarkRunListRunsInner) SetCases(v ClusterBenchmarkListBenchmarksInnerLastRunCases)`

SetCases sets Cases field to given value.


### GetChargedMicros

`func (o *ClusterBenchmarkRunListRunsInner) GetChargedMicros() int64`

GetChargedMicros returns the ChargedMicros field if non-nil, zero value otherwise.

### GetChargedMicrosOk

`func (o *ClusterBenchmarkRunListRunsInner) GetChargedMicrosOk() (*int64, bool)`

GetChargedMicrosOk returns a tuple with the ChargedMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChargedMicros

`func (o *ClusterBenchmarkRunListRunsInner) SetChargedMicros(v int64)`

SetChargedMicros sets ChargedMicros field to given value.


### SetChargedMicrosNil

`func (o *ClusterBenchmarkRunListRunsInner) SetChargedMicrosNil(b bool)`

 SetChargedMicrosNil sets the value for ChargedMicros to be an explicit nil

### UnsetChargedMicros
`func (o *ClusterBenchmarkRunListRunsInner) UnsetChargedMicros()`

UnsetChargedMicros ensures that no value is present for ChargedMicros, not even an explicit nil
### GetClusterRevisionId

`func (o *ClusterBenchmarkRunListRunsInner) GetClusterRevisionId() string`

GetClusterRevisionId returns the ClusterRevisionId field if non-nil, zero value otherwise.

### GetClusterRevisionIdOk

`func (o *ClusterBenchmarkRunListRunsInner) GetClusterRevisionIdOk() (*string, bool)`

GetClusterRevisionIdOk returns a tuple with the ClusterRevisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterRevisionId

`func (o *ClusterBenchmarkRunListRunsInner) SetClusterRevisionId(v string)`

SetClusterRevisionId sets ClusterRevisionId field to given value.


### GetCreatedAt

`func (o *ClusterBenchmarkRunListRunsInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClusterBenchmarkRunListRunsInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClusterBenchmarkRunListRunsInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetEstimateMicros

`func (o *ClusterBenchmarkRunListRunsInner) GetEstimateMicros() int64`

GetEstimateMicros returns the EstimateMicros field if non-nil, zero value otherwise.

### GetEstimateMicrosOk

`func (o *ClusterBenchmarkRunListRunsInner) GetEstimateMicrosOk() (*int64, bool)`

GetEstimateMicrosOk returns a tuple with the EstimateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateMicros

`func (o *ClusterBenchmarkRunListRunsInner) SetEstimateMicros(v int64)`

SetEstimateMicros sets EstimateMicros field to given value.


### GetEstimateSamples

`func (o *ClusterBenchmarkRunListRunsInner) GetEstimateSamples() int32`

GetEstimateSamples returns the EstimateSamples field if non-nil, zero value otherwise.

### GetEstimateSamplesOk

`func (o *ClusterBenchmarkRunListRunsInner) GetEstimateSamplesOk() (*int32, bool)`

GetEstimateSamplesOk returns a tuple with the EstimateSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSamples

`func (o *ClusterBenchmarkRunListRunsInner) SetEstimateSamples(v int32)`

SetEstimateSamples sets EstimateSamples field to given value.


### GetEstimateSource

`func (o *ClusterBenchmarkRunListRunsInner) GetEstimateSource() string`

GetEstimateSource returns the EstimateSource field if non-nil, zero value otherwise.

### GetEstimateSourceOk

`func (o *ClusterBenchmarkRunListRunsInner) GetEstimateSourceOk() (*string, bool)`

GetEstimateSourceOk returns a tuple with the EstimateSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimateSource

`func (o *ClusterBenchmarkRunListRunsInner) SetEstimateSource(v string)`

SetEstimateSource sets EstimateSource field to given value.


### GetFinishedAt

`func (o *ClusterBenchmarkRunListRunsInner) GetFinishedAt() string`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *ClusterBenchmarkRunListRunsInner) GetFinishedAtOk() (*string, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *ClusterBenchmarkRunListRunsInner) SetFinishedAt(v string)`

SetFinishedAt sets FinishedAt field to given value.


### SetFinishedAtNil

`func (o *ClusterBenchmarkRunListRunsInner) SetFinishedAtNil(b bool)`

 SetFinishedAtNil sets the value for FinishedAt to be an explicit nil

### UnsetFinishedAt
`func (o *ClusterBenchmarkRunListRunsInner) UnsetFinishedAt()`

UnsetFinishedAt ensures that no value is present for FinishedAt, not even an explicit nil
### GetId

`func (o *ClusterBenchmarkRunListRunsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterBenchmarkRunListRunsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterBenchmarkRunListRunsInner) SetId(v string)`

SetId sets Id field to given value.


### GetPassed

`func (o *ClusterBenchmarkRunListRunsInner) GetPassed() int32`

GetPassed returns the Passed field if non-nil, zero value otherwise.

### GetPassedOk

`func (o *ClusterBenchmarkRunListRunsInner) GetPassedOk() (*int32, bool)`

GetPassedOk returns a tuple with the Passed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassed

`func (o *ClusterBenchmarkRunListRunsInner) SetPassed(v int32)`

SetPassed sets Passed field to given value.


### GetProjectId

`func (o *ClusterBenchmarkRunListRunsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterBenchmarkRunListRunsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterBenchmarkRunListRunsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetScored

`func (o *ClusterBenchmarkRunListRunsInner) GetScored() int32`

GetScored returns the Scored field if non-nil, zero value otherwise.

### GetScoredOk

`func (o *ClusterBenchmarkRunListRunsInner) GetScoredOk() (*int32, bool)`

GetScoredOk returns a tuple with the Scored field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScored

`func (o *ClusterBenchmarkRunListRunsInner) SetScored(v int32)`

SetScored sets Scored field to given value.


### GetStartedBy

`func (o *ClusterBenchmarkRunListRunsInner) GetStartedBy() string`

GetStartedBy returns the StartedBy field if non-nil, zero value otherwise.

### GetStartedByOk

`func (o *ClusterBenchmarkRunListRunsInner) GetStartedByOk() (*string, bool)`

GetStartedByOk returns a tuple with the StartedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedBy

`func (o *ClusterBenchmarkRunListRunsInner) SetStartedBy(v string)`

SetStartedBy sets StartedBy field to given value.


### GetStatus

`func (o *ClusterBenchmarkRunListRunsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterBenchmarkRunListRunsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterBenchmarkRunListRunsInner) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


