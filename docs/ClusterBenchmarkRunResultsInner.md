# ClusterBenchmarkRunResultsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseSha** | **NullableString** |  |
**ChargedMicros** | **int64** |  |
**CycleId** | **NullableString** |  |
**Expectation** | **NullableString** |  |
**Name** | **string** |  |
**Reason** | **NullableString** |  |
**Request** | **string** |  |
**Scores** | [**[]ClusterBenchmarkRunResultsInnerScoresInner**](ClusterBenchmarkRunResultsInnerScoresInner.md) |  |
**SourceCycleId** | **NullableString** |  |
**Status** | **string** |  |

## Methods

### NewClusterBenchmarkRunResultsInner

`func NewClusterBenchmarkRunResultsInner(baseSha NullableString, chargedMicros int64, cycleId NullableString, expectation NullableString, name string, reason NullableString, request string, scores []ClusterBenchmarkRunResultsInnerScoresInner, sourceCycleId NullableString, status string, ) *ClusterBenchmarkRunResultsInner`

NewClusterBenchmarkRunResultsInner instantiates a new ClusterBenchmarkRunResultsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterBenchmarkRunResultsInnerWithDefaults

`func NewClusterBenchmarkRunResultsInnerWithDefaults() *ClusterBenchmarkRunResultsInner`

NewClusterBenchmarkRunResultsInnerWithDefaults instantiates a new ClusterBenchmarkRunResultsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBaseSha

`func (o *ClusterBenchmarkRunResultsInner) GetBaseSha() string`

GetBaseSha returns the BaseSha field if non-nil, zero value otherwise.

### GetBaseShaOk

`func (o *ClusterBenchmarkRunResultsInner) GetBaseShaOk() (*string, bool)`

GetBaseShaOk returns a tuple with the BaseSha field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseSha

`func (o *ClusterBenchmarkRunResultsInner) SetBaseSha(v string)`

SetBaseSha sets BaseSha field to given value.


### SetBaseShaNil

`func (o *ClusterBenchmarkRunResultsInner) SetBaseShaNil(b bool)`

 SetBaseShaNil sets the value for BaseSha to be an explicit nil

### UnsetBaseSha
`func (o *ClusterBenchmarkRunResultsInner) UnsetBaseSha()`

UnsetBaseSha ensures that no value is present for BaseSha, not even an explicit nil
### GetChargedMicros

`func (o *ClusterBenchmarkRunResultsInner) GetChargedMicros() int64`

GetChargedMicros returns the ChargedMicros field if non-nil, zero value otherwise.

### GetChargedMicrosOk

`func (o *ClusterBenchmarkRunResultsInner) GetChargedMicrosOk() (*int64, bool)`

GetChargedMicrosOk returns a tuple with the ChargedMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChargedMicros

`func (o *ClusterBenchmarkRunResultsInner) SetChargedMicros(v int64)`

SetChargedMicros sets ChargedMicros field to given value.


### GetCycleId

`func (o *ClusterBenchmarkRunResultsInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *ClusterBenchmarkRunResultsInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *ClusterBenchmarkRunResultsInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *ClusterBenchmarkRunResultsInner) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *ClusterBenchmarkRunResultsInner) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetExpectation

`func (o *ClusterBenchmarkRunResultsInner) GetExpectation() string`

GetExpectation returns the Expectation field if non-nil, zero value otherwise.

### GetExpectationOk

`func (o *ClusterBenchmarkRunResultsInner) GetExpectationOk() (*string, bool)`

GetExpectationOk returns a tuple with the Expectation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpectation

`func (o *ClusterBenchmarkRunResultsInner) SetExpectation(v string)`

SetExpectation sets Expectation field to given value.


### SetExpectationNil

`func (o *ClusterBenchmarkRunResultsInner) SetExpectationNil(b bool)`

 SetExpectationNil sets the value for Expectation to be an explicit nil

### UnsetExpectation
`func (o *ClusterBenchmarkRunResultsInner) UnsetExpectation()`

UnsetExpectation ensures that no value is present for Expectation, not even an explicit nil
### GetName

`func (o *ClusterBenchmarkRunResultsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterBenchmarkRunResultsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterBenchmarkRunResultsInner) SetName(v string)`

SetName sets Name field to given value.


### GetReason

`func (o *ClusterBenchmarkRunResultsInner) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ClusterBenchmarkRunResultsInner) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ClusterBenchmarkRunResultsInner) SetReason(v string)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *ClusterBenchmarkRunResultsInner) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *ClusterBenchmarkRunResultsInner) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil
### GetRequest

`func (o *ClusterBenchmarkRunResultsInner) GetRequest() string`

GetRequest returns the Request field if non-nil, zero value otherwise.

### GetRequestOk

`func (o *ClusterBenchmarkRunResultsInner) GetRequestOk() (*string, bool)`

GetRequestOk returns a tuple with the Request field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequest

`func (o *ClusterBenchmarkRunResultsInner) SetRequest(v string)`

SetRequest sets Request field to given value.


### GetScores

`func (o *ClusterBenchmarkRunResultsInner) GetScores() []ClusterBenchmarkRunResultsInnerScoresInner`

GetScores returns the Scores field if non-nil, zero value otherwise.

### GetScoresOk

`func (o *ClusterBenchmarkRunResultsInner) GetScoresOk() (*[]ClusterBenchmarkRunResultsInnerScoresInner, bool)`

GetScoresOk returns a tuple with the Scores field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScores

`func (o *ClusterBenchmarkRunResultsInner) SetScores(v []ClusterBenchmarkRunResultsInnerScoresInner)`

SetScores sets Scores field to given value.


### GetSourceCycleId

`func (o *ClusterBenchmarkRunResultsInner) GetSourceCycleId() string`

GetSourceCycleId returns the SourceCycleId field if non-nil, zero value otherwise.

### GetSourceCycleIdOk

`func (o *ClusterBenchmarkRunResultsInner) GetSourceCycleIdOk() (*string, bool)`

GetSourceCycleIdOk returns a tuple with the SourceCycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceCycleId

`func (o *ClusterBenchmarkRunResultsInner) SetSourceCycleId(v string)`

SetSourceCycleId sets SourceCycleId field to given value.


### SetSourceCycleIdNil

`func (o *ClusterBenchmarkRunResultsInner) SetSourceCycleIdNil(b bool)`

 SetSourceCycleIdNil sets the value for SourceCycleId to be an explicit nil

### UnsetSourceCycleId
`func (o *ClusterBenchmarkRunResultsInner) UnsetSourceCycleId()`

UnsetSourceCycleId ensures that no value is present for SourceCycleId, not even an explicit nil
### GetStatus

`func (o *ClusterBenchmarkRunResultsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterBenchmarkRunResultsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterBenchmarkRunResultsInner) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


