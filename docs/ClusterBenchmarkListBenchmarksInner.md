# ClusterBenchmarkListBenchmarksInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CaseCount** | **int32** |  |
**Description** | **string** |  |
**LastRun** | [**NullableClusterBenchmarkListBenchmarksInnerLastRun**](ClusterBenchmarkListBenchmarksInnerLastRun.md) |  |
**Name** | **string** |  |
**Scorers** | **[]string** |  |

## Methods

### NewClusterBenchmarkListBenchmarksInner

`func NewClusterBenchmarkListBenchmarksInner(caseCount int32, description string, lastRun NullableClusterBenchmarkListBenchmarksInnerLastRun, name string, scorers []string, ) *ClusterBenchmarkListBenchmarksInner`

NewClusterBenchmarkListBenchmarksInner instantiates a new ClusterBenchmarkListBenchmarksInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterBenchmarkListBenchmarksInnerWithDefaults

`func NewClusterBenchmarkListBenchmarksInnerWithDefaults() *ClusterBenchmarkListBenchmarksInner`

NewClusterBenchmarkListBenchmarksInnerWithDefaults instantiates a new ClusterBenchmarkListBenchmarksInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCaseCount

`func (o *ClusterBenchmarkListBenchmarksInner) GetCaseCount() int32`

GetCaseCount returns the CaseCount field if non-nil, zero value otherwise.

### GetCaseCountOk

`func (o *ClusterBenchmarkListBenchmarksInner) GetCaseCountOk() (*int32, bool)`

GetCaseCountOk returns a tuple with the CaseCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaseCount

`func (o *ClusterBenchmarkListBenchmarksInner) SetCaseCount(v int32)`

SetCaseCount sets CaseCount field to given value.


### GetDescription

`func (o *ClusterBenchmarkListBenchmarksInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ClusterBenchmarkListBenchmarksInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ClusterBenchmarkListBenchmarksInner) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetLastRun

`func (o *ClusterBenchmarkListBenchmarksInner) GetLastRun() ClusterBenchmarkListBenchmarksInnerLastRun`

GetLastRun returns the LastRun field if non-nil, zero value otherwise.

### GetLastRunOk

`func (o *ClusterBenchmarkListBenchmarksInner) GetLastRunOk() (*ClusterBenchmarkListBenchmarksInnerLastRun, bool)`

GetLastRunOk returns a tuple with the LastRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastRun

`func (o *ClusterBenchmarkListBenchmarksInner) SetLastRun(v ClusterBenchmarkListBenchmarksInnerLastRun)`

SetLastRun sets LastRun field to given value.


### SetLastRunNil

`func (o *ClusterBenchmarkListBenchmarksInner) SetLastRunNil(b bool)`

 SetLastRunNil sets the value for LastRun to be an explicit nil

### UnsetLastRun
`func (o *ClusterBenchmarkListBenchmarksInner) UnsetLastRun()`

UnsetLastRun ensures that no value is present for LastRun, not even an explicit nil
### GetName

`func (o *ClusterBenchmarkListBenchmarksInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterBenchmarkListBenchmarksInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterBenchmarkListBenchmarksInner) SetName(v string)`

SetName sets Name field to given value.


### GetScorers

`func (o *ClusterBenchmarkListBenchmarksInner) GetScorers() []string`

GetScorers returns the Scorers field if non-nil, zero value otherwise.

### GetScorersOk

`func (o *ClusterBenchmarkListBenchmarksInner) GetScorersOk() (*[]string, bool)`

GetScorersOk returns a tuple with the Scorers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScorers

`func (o *ClusterBenchmarkListBenchmarksInner) SetScorers(v []string)`

SetScorers sets Scorers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


