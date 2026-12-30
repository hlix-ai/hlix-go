# ClusterDraftSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Agents** | **[]string** |  |
**Approvals** | **[]string** |  |
**Changes** | **int32** |  |
**Estimate** | [**NullableClusterDraftSummaryEstimate**](ClusterDraftSummaryEstimate.md) |  |
**Runtime** | **string** |  |
**Stages** | **[]string** |  |
**StartsFrom** | **NullableString** | The name of the built-in cluster the draft extends, or null for a cluster written from nothing. |
**Triggers** | **[]string** |  |

## Methods

### NewClusterDraftSummary

`func NewClusterDraftSummary(agents []string, approvals []string, changes int32, estimate NullableClusterDraftSummaryEstimate, runtime string, stages []string, startsFrom NullableString, triggers []string, ) *ClusterDraftSummary`

NewClusterDraftSummary instantiates a new ClusterDraftSummary object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterDraftSummaryWithDefaults

`func NewClusterDraftSummaryWithDefaults() *ClusterDraftSummary`

NewClusterDraftSummaryWithDefaults instantiates a new ClusterDraftSummary object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgents

`func (o *ClusterDraftSummary) GetAgents() []string`

GetAgents returns the Agents field if non-nil, zero value otherwise.

### GetAgentsOk

`func (o *ClusterDraftSummary) GetAgentsOk() (*[]string, bool)`

GetAgentsOk returns a tuple with the Agents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgents

`func (o *ClusterDraftSummary) SetAgents(v []string)`

SetAgents sets Agents field to given value.


### GetApprovals

`func (o *ClusterDraftSummary) GetApprovals() []string`

GetApprovals returns the Approvals field if non-nil, zero value otherwise.

### GetApprovalsOk

`func (o *ClusterDraftSummary) GetApprovalsOk() (*[]string, bool)`

GetApprovalsOk returns a tuple with the Approvals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovals

`func (o *ClusterDraftSummary) SetApprovals(v []string)`

SetApprovals sets Approvals field to given value.


### GetChanges

`func (o *ClusterDraftSummary) GetChanges() int32`

GetChanges returns the Changes field if non-nil, zero value otherwise.

### GetChangesOk

`func (o *ClusterDraftSummary) GetChangesOk() (*int32, bool)`

GetChangesOk returns a tuple with the Changes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChanges

`func (o *ClusterDraftSummary) SetChanges(v int32)`

SetChanges sets Changes field to given value.


### GetEstimate

`func (o *ClusterDraftSummary) GetEstimate() ClusterDraftSummaryEstimate`

GetEstimate returns the Estimate field if non-nil, zero value otherwise.

### GetEstimateOk

`func (o *ClusterDraftSummary) GetEstimateOk() (*ClusterDraftSummaryEstimate, bool)`

GetEstimateOk returns a tuple with the Estimate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEstimate

`func (o *ClusterDraftSummary) SetEstimate(v ClusterDraftSummaryEstimate)`

SetEstimate sets Estimate field to given value.


### SetEstimateNil

`func (o *ClusterDraftSummary) SetEstimateNil(b bool)`

 SetEstimateNil sets the value for Estimate to be an explicit nil

### UnsetEstimate
`func (o *ClusterDraftSummary) UnsetEstimate()`

UnsetEstimate ensures that no value is present for Estimate, not even an explicit nil
### GetRuntime

`func (o *ClusterDraftSummary) GetRuntime() string`

GetRuntime returns the Runtime field if non-nil, zero value otherwise.

### GetRuntimeOk

`func (o *ClusterDraftSummary) GetRuntimeOk() (*string, bool)`

GetRuntimeOk returns a tuple with the Runtime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuntime

`func (o *ClusterDraftSummary) SetRuntime(v string)`

SetRuntime sets Runtime field to given value.


### GetStages

`func (o *ClusterDraftSummary) GetStages() []string`

GetStages returns the Stages field if non-nil, zero value otherwise.

### GetStagesOk

`func (o *ClusterDraftSummary) GetStagesOk() (*[]string, bool)`

GetStagesOk returns a tuple with the Stages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStages

`func (o *ClusterDraftSummary) SetStages(v []string)`

SetStages sets Stages field to given value.


### GetStartsFrom

`func (o *ClusterDraftSummary) GetStartsFrom() string`

GetStartsFrom returns the StartsFrom field if non-nil, zero value otherwise.

### GetStartsFromOk

`func (o *ClusterDraftSummary) GetStartsFromOk() (*string, bool)`

GetStartsFromOk returns a tuple with the StartsFrom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartsFrom

`func (o *ClusterDraftSummary) SetStartsFrom(v string)`

SetStartsFrom sets StartsFrom field to given value.


### SetStartsFromNil

`func (o *ClusterDraftSummary) SetStartsFromNil(b bool)`

 SetStartsFromNil sets the value for StartsFrom to be an explicit nil

### UnsetStartsFrom
`func (o *ClusterDraftSummary) UnsetStartsFrom()`

UnsetStartsFrom ensures that no value is present for StartsFrom, not even an explicit nil
### GetTriggers

`func (o *ClusterDraftSummary) GetTriggers() []string`

GetTriggers returns the Triggers field if non-nil, zero value otherwise.

### GetTriggersOk

`func (o *ClusterDraftSummary) GetTriggersOk() (*[]string, bool)`

GetTriggersOk returns a tuple with the Triggers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggers

`func (o *ClusterDraftSummary) SetTriggers(v []string)`

SetTriggers sets Triggers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


