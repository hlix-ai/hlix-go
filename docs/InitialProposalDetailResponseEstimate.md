# InitialProposalDetailResponseEstimate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Tasks** | [**map[string]InitialProposalDetailResponseEstimateTasksValue**](InitialProposalDetailResponseEstimateTasksValue.md) |  |
**TotalMicros** | **int64** |  |

## Methods

### NewInitialProposalDetailResponseEstimate

`func NewInitialProposalDetailResponseEstimate(tasks map[string]InitialProposalDetailResponseEstimateTasksValue, totalMicros int64, ) *InitialProposalDetailResponseEstimate`

NewInitialProposalDetailResponseEstimate instantiates a new InitialProposalDetailResponseEstimate object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewInitialProposalDetailResponseEstimateWithDefaults

`func NewInitialProposalDetailResponseEstimateWithDefaults() *InitialProposalDetailResponseEstimate`

NewInitialProposalDetailResponseEstimateWithDefaults instantiates a new InitialProposalDetailResponseEstimate object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetTasks

`func (o *InitialProposalDetailResponseEstimate) GetTasks() map[string]InitialProposalDetailResponseEstimateTasksValue`

GetTasks returns the Tasks field if non-nil, zero value otherwise.

### GetTasksOk

`func (o *InitialProposalDetailResponseEstimate) GetTasksOk() (*map[string]InitialProposalDetailResponseEstimateTasksValue, bool)`

GetTasksOk returns a tuple with the Tasks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasks

`func (o *InitialProposalDetailResponseEstimate) SetTasks(v map[string]InitialProposalDetailResponseEstimateTasksValue)`

SetTasks sets Tasks field to given value.


### GetTotalMicros

`func (o *InitialProposalDetailResponseEstimate) GetTotalMicros() int64`

GetTotalMicros returns the TotalMicros field if non-nil, zero value otherwise.

### GetTotalMicrosOk

`func (o *InitialProposalDetailResponseEstimate) GetTotalMicrosOk() (*int64, bool)`

GetTotalMicrosOk returns a tuple with the TotalMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalMicros

`func (o *InitialProposalDetailResponseEstimate) SetTotalMicros(v int64)`

SetTotalMicros sets TotalMicros field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


