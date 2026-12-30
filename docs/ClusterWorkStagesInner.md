# ClusterWorkStagesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Count** | **int32** | How many items the cluster still has to move on from this stage. |
**Stage** | **string** | The stage&#39;s id in the cluster&#39;s blueprint. |
**Waiting** | **int32** | How many of them only a person can move on. |

## Methods

### NewClusterWorkStagesInner

`func NewClusterWorkStagesInner(count int32, stage string, waiting int32, ) *ClusterWorkStagesInner`

NewClusterWorkStagesInner instantiates a new ClusterWorkStagesInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterWorkStagesInnerWithDefaults

`func NewClusterWorkStagesInnerWithDefaults() *ClusterWorkStagesInner`

NewClusterWorkStagesInnerWithDefaults instantiates a new ClusterWorkStagesInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCount

`func (o *ClusterWorkStagesInner) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *ClusterWorkStagesInner) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *ClusterWorkStagesInner) SetCount(v int32)`

SetCount sets Count field to given value.


### GetStage

`func (o *ClusterWorkStagesInner) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *ClusterWorkStagesInner) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *ClusterWorkStagesInner) SetStage(v string)`

SetStage sets Stage field to given value.


### GetWaiting

`func (o *ClusterWorkStagesInner) GetWaiting() int32`

GetWaiting returns the Waiting field if non-nil, zero value otherwise.

### GetWaitingOk

`func (o *ClusterWorkStagesInner) GetWaitingOk() (*int32, bool)`

GetWaitingOk returns a tuple with the Waiting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaiting

`func (o *ClusterWorkStagesInner) SetWaiting(v int32)`

SetWaiting sets Waiting field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


