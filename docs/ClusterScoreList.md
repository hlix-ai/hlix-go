# ClusterScoreList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NextCursor** | **NullableString** |  |
**Scores** | [**[]ClusterScoreListScoresInner**](ClusterScoreListScoresInner.md) |  |

## Methods

### NewClusterScoreList

`func NewClusterScoreList(nextCursor NullableString, scores []ClusterScoreListScoresInner, ) *ClusterScoreList`

NewClusterScoreList instantiates a new ClusterScoreList object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterScoreListWithDefaults

`func NewClusterScoreListWithDefaults() *ClusterScoreList`

NewClusterScoreListWithDefaults instantiates a new ClusterScoreList object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetNextCursor

`func (o *ClusterScoreList) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ClusterScoreList) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ClusterScoreList) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *ClusterScoreList) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *ClusterScoreList) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil
### GetScores

`func (o *ClusterScoreList) GetScores() []ClusterScoreListScoresInner`

GetScores returns the Scores field if non-nil, zero value otherwise.

### GetScoresOk

`func (o *ClusterScoreList) GetScoresOk() (*[]ClusterScoreListScoresInner, bool)`

GetScoresOk returns a tuple with the Scores field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScores

`func (o *ClusterScoreList) SetScores(v []ClusterScoreListScoresInner)`

SetScores sets Scores field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


