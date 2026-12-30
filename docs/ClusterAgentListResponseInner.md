# ClusterAgentListResponseInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Access** | **string** |  |
**Harness** | Pointer to **string** |  | [optional]
**Missing** | Pointer to **bool** |  | [optional] [default to true]
**Model** | Pointer to **string** |  | [optional]
**Name** | **string** |  |
**Source** | **string** |  |
**Stages** | **[]string** |  |

## Methods

### NewClusterAgentListResponseInner

`func NewClusterAgentListResponseInner(access string, name string, source string, stages []string, ) *ClusterAgentListResponseInner`

NewClusterAgentListResponseInner instantiates a new ClusterAgentListResponseInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterAgentListResponseInnerWithDefaults

`func NewClusterAgentListResponseInnerWithDefaults() *ClusterAgentListResponseInner`

NewClusterAgentListResponseInnerWithDefaults instantiates a new ClusterAgentListResponseInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAccess

`func (o *ClusterAgentListResponseInner) GetAccess() string`

GetAccess returns the Access field if non-nil, zero value otherwise.

### GetAccessOk

`func (o *ClusterAgentListResponseInner) GetAccessOk() (*string, bool)`

GetAccessOk returns a tuple with the Access field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccess

`func (o *ClusterAgentListResponseInner) SetAccess(v string)`

SetAccess sets Access field to given value.


### GetHarness

`func (o *ClusterAgentListResponseInner) GetHarness() string`

GetHarness returns the Harness field if non-nil, zero value otherwise.

### GetHarnessOk

`func (o *ClusterAgentListResponseInner) GetHarnessOk() (*string, bool)`

GetHarnessOk returns a tuple with the Harness field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHarness

`func (o *ClusterAgentListResponseInner) SetHarness(v string)`

SetHarness sets Harness field to given value.

### HasHarness

`func (o *ClusterAgentListResponseInner) HasHarness() bool`

HasHarness returns a boolean if a field has been set.

### GetMissing

`func (o *ClusterAgentListResponseInner) GetMissing() bool`

GetMissing returns the Missing field if non-nil, zero value otherwise.

### GetMissingOk

`func (o *ClusterAgentListResponseInner) GetMissingOk() (*bool, bool)`

GetMissingOk returns a tuple with the Missing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMissing

`func (o *ClusterAgentListResponseInner) SetMissing(v bool)`

SetMissing sets Missing field to given value.

### HasMissing

`func (o *ClusterAgentListResponseInner) HasMissing() bool`

HasMissing returns a boolean if a field has been set.

### GetModel

`func (o *ClusterAgentListResponseInner) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *ClusterAgentListResponseInner) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *ClusterAgentListResponseInner) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *ClusterAgentListResponseInner) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetName

`func (o *ClusterAgentListResponseInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterAgentListResponseInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterAgentListResponseInner) SetName(v string)`

SetName sets Name field to given value.


### GetSource

`func (o *ClusterAgentListResponseInner) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ClusterAgentListResponseInner) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ClusterAgentListResponseInner) SetSource(v string)`

SetSource sets Source field to given value.


### GetStages

`func (o *ClusterAgentListResponseInner) GetStages() []string`

GetStages returns the Stages field if non-nil, zero value otherwise.

### GetStagesOk

`func (o *ClusterAgentListResponseInner) GetStagesOk() (*[]string, bool)`

GetStagesOk returns a tuple with the Stages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStages

`func (o *ClusterAgentListResponseInner) SetStages(v []string)`

SetStages sets Stages field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


