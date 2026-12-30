# ClusterBenchmarkReplayOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CycleNextCursor** | **NullableString** |  |
**Cycles** | [**[]ClusterBenchmarkReplayOptionsCyclesInner**](ClusterBenchmarkReplayOptionsCyclesInner.md) |  |
**RevisionNextCursor** | **NullableString** |  |
**Revisions** | [**[]ClusterBenchmarkReplayOptionsRevisionsInner**](ClusterBenchmarkReplayOptionsRevisionsInner.md) |  |

## Methods

### NewClusterBenchmarkReplayOptions

`func NewClusterBenchmarkReplayOptions(cycleNextCursor NullableString, cycles []ClusterBenchmarkReplayOptionsCyclesInner, revisionNextCursor NullableString, revisions []ClusterBenchmarkReplayOptionsRevisionsInner, ) *ClusterBenchmarkReplayOptions`

NewClusterBenchmarkReplayOptions instantiates a new ClusterBenchmarkReplayOptions object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterBenchmarkReplayOptionsWithDefaults

`func NewClusterBenchmarkReplayOptionsWithDefaults() *ClusterBenchmarkReplayOptions`

NewClusterBenchmarkReplayOptionsWithDefaults instantiates a new ClusterBenchmarkReplayOptions object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCycleNextCursor

`func (o *ClusterBenchmarkReplayOptions) GetCycleNextCursor() string`

GetCycleNextCursor returns the CycleNextCursor field if non-nil, zero value otherwise.

### GetCycleNextCursorOk

`func (o *ClusterBenchmarkReplayOptions) GetCycleNextCursorOk() (*string, bool)`

GetCycleNextCursorOk returns a tuple with the CycleNextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleNextCursor

`func (o *ClusterBenchmarkReplayOptions) SetCycleNextCursor(v string)`

SetCycleNextCursor sets CycleNextCursor field to given value.


### SetCycleNextCursorNil

`func (o *ClusterBenchmarkReplayOptions) SetCycleNextCursorNil(b bool)`

 SetCycleNextCursorNil sets the value for CycleNextCursor to be an explicit nil

### UnsetCycleNextCursor
`func (o *ClusterBenchmarkReplayOptions) UnsetCycleNextCursor()`

UnsetCycleNextCursor ensures that no value is present for CycleNextCursor, not even an explicit nil
### GetCycles

`func (o *ClusterBenchmarkReplayOptions) GetCycles() []ClusterBenchmarkReplayOptionsCyclesInner`

GetCycles returns the Cycles field if non-nil, zero value otherwise.

### GetCyclesOk

`func (o *ClusterBenchmarkReplayOptions) GetCyclesOk() (*[]ClusterBenchmarkReplayOptionsCyclesInner, bool)`

GetCyclesOk returns a tuple with the Cycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycles

`func (o *ClusterBenchmarkReplayOptions) SetCycles(v []ClusterBenchmarkReplayOptionsCyclesInner)`

SetCycles sets Cycles field to given value.


### GetRevisionNextCursor

`func (o *ClusterBenchmarkReplayOptions) GetRevisionNextCursor() string`

GetRevisionNextCursor returns the RevisionNextCursor field if non-nil, zero value otherwise.

### GetRevisionNextCursorOk

`func (o *ClusterBenchmarkReplayOptions) GetRevisionNextCursorOk() (*string, bool)`

GetRevisionNextCursorOk returns a tuple with the RevisionNextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevisionNextCursor

`func (o *ClusterBenchmarkReplayOptions) SetRevisionNextCursor(v string)`

SetRevisionNextCursor sets RevisionNextCursor field to given value.


### SetRevisionNextCursorNil

`func (o *ClusterBenchmarkReplayOptions) SetRevisionNextCursorNil(b bool)`

 SetRevisionNextCursorNil sets the value for RevisionNextCursor to be an explicit nil

### UnsetRevisionNextCursor
`func (o *ClusterBenchmarkReplayOptions) UnsetRevisionNextCursor()`

UnsetRevisionNextCursor ensures that no value is present for RevisionNextCursor, not even an explicit nil
### GetRevisions

`func (o *ClusterBenchmarkReplayOptions) GetRevisions() []ClusterBenchmarkReplayOptionsRevisionsInner`

GetRevisions returns the Revisions field if non-nil, zero value otherwise.

### GetRevisionsOk

`func (o *ClusterBenchmarkReplayOptions) GetRevisionsOk() (*[]ClusterBenchmarkReplayOptionsRevisionsInner, bool)`

GetRevisionsOk returns a tuple with the Revisions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevisions

`func (o *ClusterBenchmarkReplayOptions) SetRevisions(v []ClusterBenchmarkReplayOptionsRevisionsInner)`

SetRevisions sets Revisions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


