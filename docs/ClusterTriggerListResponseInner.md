# ClusterTriggerListResponseInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Projects** | **int32** |  |
**Reason** | Pointer to **string** |  | [optional]
**Source** | Pointer to **string** |  | [optional]
**State** | **string** |  |
**Stated** | **string** |  |
**TriggerKey** | **string** |  |

## Methods

### NewClusterTriggerListResponseInner

`func NewClusterTriggerListResponseInner(projects int32, state string, stated string, triggerKey string, ) *ClusterTriggerListResponseInner`

NewClusterTriggerListResponseInner instantiates a new ClusterTriggerListResponseInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterTriggerListResponseInnerWithDefaults

`func NewClusterTriggerListResponseInnerWithDefaults() *ClusterTriggerListResponseInner`

NewClusterTriggerListResponseInnerWithDefaults instantiates a new ClusterTriggerListResponseInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetProjects

`func (o *ClusterTriggerListResponseInner) GetProjects() int32`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ClusterTriggerListResponseInner) GetProjectsOk() (*int32, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ClusterTriggerListResponseInner) SetProjects(v int32)`

SetProjects sets Projects field to given value.


### GetReason

`func (o *ClusterTriggerListResponseInner) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ClusterTriggerListResponseInner) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ClusterTriggerListResponseInner) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *ClusterTriggerListResponseInner) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetSource

`func (o *ClusterTriggerListResponseInner) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ClusterTriggerListResponseInner) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ClusterTriggerListResponseInner) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *ClusterTriggerListResponseInner) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetState

`func (o *ClusterTriggerListResponseInner) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ClusterTriggerListResponseInner) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ClusterTriggerListResponseInner) SetState(v string)`

SetState sets State field to given value.


### GetStated

`func (o *ClusterTriggerListResponseInner) GetStated() string`

GetStated returns the Stated field if non-nil, zero value otherwise.

### GetStatedOk

`func (o *ClusterTriggerListResponseInner) GetStatedOk() (*string, bool)`

GetStatedOk returns a tuple with the Stated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStated

`func (o *ClusterTriggerListResponseInner) SetStated(v string)`

SetStated sets Stated field to given value.


### GetTriggerKey

`func (o *ClusterTriggerListResponseInner) GetTriggerKey() string`

GetTriggerKey returns the TriggerKey field if non-nil, zero value otherwise.

### GetTriggerKeyOk

`func (o *ClusterTriggerListResponseInner) GetTriggerKeyOk() (*string, bool)`

GetTriggerKeyOk returns a tuple with the TriggerKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggerKey

`func (o *ClusterTriggerListResponseInner) SetTriggerKey(v string)`

SetTriggerKey sets TriggerKey field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


