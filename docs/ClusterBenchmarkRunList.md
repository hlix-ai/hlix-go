# ClusterBenchmarkRunList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NextCursor** | **NullableString** |  |
**Runs** | [**[]ClusterBenchmarkRunListRunsInner**](ClusterBenchmarkRunListRunsInner.md) |  |

## Methods

### NewClusterBenchmarkRunList

`func NewClusterBenchmarkRunList(nextCursor NullableString, runs []ClusterBenchmarkRunListRunsInner, ) *ClusterBenchmarkRunList`

NewClusterBenchmarkRunList instantiates a new ClusterBenchmarkRunList object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterBenchmarkRunListWithDefaults

`func NewClusterBenchmarkRunListWithDefaults() *ClusterBenchmarkRunList`

NewClusterBenchmarkRunListWithDefaults instantiates a new ClusterBenchmarkRunList object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetNextCursor

`func (o *ClusterBenchmarkRunList) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ClusterBenchmarkRunList) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ClusterBenchmarkRunList) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *ClusterBenchmarkRunList) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *ClusterBenchmarkRunList) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil
### GetRuns

`func (o *ClusterBenchmarkRunList) GetRuns() []ClusterBenchmarkRunListRunsInner`

GetRuns returns the Runs field if non-nil, zero value otherwise.

### GetRunsOk

`func (o *ClusterBenchmarkRunList) GetRunsOk() (*[]ClusterBenchmarkRunListRunsInner, bool)`

GetRunsOk returns a tuple with the Runs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuns

`func (o *ClusterBenchmarkRunList) SetRuns(v []ClusterBenchmarkRunListRunsInner)`

SetRuns sets Runs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


