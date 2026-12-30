# ProjectClusterListResponseInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Approvals** | **[]string** |  |
**ClusterId** | **string** |  |
**CostThisWeekMicros** | **int64** |  |
**Detached** | Pointer to **bool** |  | [optional] [default to true]
**MergedThisWeek** | **int32** | Cycles of this cluster whose work was merged in the last seven days. |
**Name** | **string** |  |
**PickedBy** | **NullableString** |  |
**Position** | **int32** |  |
**RunningCycles** | **int32** |  |
**Status** | **string** |  |
**TakesWork** | **bool** | Whether new work can name this cluster (&#x60;clusterId&#x60;): it delivers cycles. |
**Views** | **[]string** |  |

## Methods

### NewProjectClusterListResponseInner

`func NewProjectClusterListResponseInner(approvals []string, clusterId string, costThisWeekMicros int64, mergedThisWeek int32, name string, pickedBy NullableString, position int32, runningCycles int32, status string, takesWork bool, views []string, ) *ProjectClusterListResponseInner`

NewProjectClusterListResponseInner instantiates a new ProjectClusterListResponseInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectClusterListResponseInnerWithDefaults

`func NewProjectClusterListResponseInnerWithDefaults() *ProjectClusterListResponseInner`

NewProjectClusterListResponseInnerWithDefaults instantiates a new ProjectClusterListResponseInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetApprovals

`func (o *ProjectClusterListResponseInner) GetApprovals() []string`

GetApprovals returns the Approvals field if non-nil, zero value otherwise.

### GetApprovalsOk

`func (o *ProjectClusterListResponseInner) GetApprovalsOk() (*[]string, bool)`

GetApprovalsOk returns a tuple with the Approvals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovals

`func (o *ProjectClusterListResponseInner) SetApprovals(v []string)`

SetApprovals sets Approvals field to given value.


### GetClusterId

`func (o *ProjectClusterListResponseInner) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *ProjectClusterListResponseInner) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *ProjectClusterListResponseInner) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetCostThisWeekMicros

`func (o *ProjectClusterListResponseInner) GetCostThisWeekMicros() int64`

GetCostThisWeekMicros returns the CostThisWeekMicros field if non-nil, zero value otherwise.

### GetCostThisWeekMicrosOk

`func (o *ProjectClusterListResponseInner) GetCostThisWeekMicrosOk() (*int64, bool)`

GetCostThisWeekMicrosOk returns a tuple with the CostThisWeekMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostThisWeekMicros

`func (o *ProjectClusterListResponseInner) SetCostThisWeekMicros(v int64)`

SetCostThisWeekMicros sets CostThisWeekMicros field to given value.


### GetDetached

`func (o *ProjectClusterListResponseInner) GetDetached() bool`

GetDetached returns the Detached field if non-nil, zero value otherwise.

### GetDetachedOk

`func (o *ProjectClusterListResponseInner) GetDetachedOk() (*bool, bool)`

GetDetachedOk returns a tuple with the Detached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetached

`func (o *ProjectClusterListResponseInner) SetDetached(v bool)`

SetDetached sets Detached field to given value.

### HasDetached

`func (o *ProjectClusterListResponseInner) HasDetached() bool`

HasDetached returns a boolean if a field has been set.

### GetMergedThisWeek

`func (o *ProjectClusterListResponseInner) GetMergedThisWeek() int32`

GetMergedThisWeek returns the MergedThisWeek field if non-nil, zero value otherwise.

### GetMergedThisWeekOk

`func (o *ProjectClusterListResponseInner) GetMergedThisWeekOk() (*int32, bool)`

GetMergedThisWeekOk returns a tuple with the MergedThisWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMergedThisWeek

`func (o *ProjectClusterListResponseInner) SetMergedThisWeek(v int32)`

SetMergedThisWeek sets MergedThisWeek field to given value.


### GetName

`func (o *ProjectClusterListResponseInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ProjectClusterListResponseInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ProjectClusterListResponseInner) SetName(v string)`

SetName sets Name field to given value.


### GetPickedBy

`func (o *ProjectClusterListResponseInner) GetPickedBy() string`

GetPickedBy returns the PickedBy field if non-nil, zero value otherwise.

### GetPickedByOk

`func (o *ProjectClusterListResponseInner) GetPickedByOk() (*string, bool)`

GetPickedByOk returns a tuple with the PickedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPickedBy

`func (o *ProjectClusterListResponseInner) SetPickedBy(v string)`

SetPickedBy sets PickedBy field to given value.


### SetPickedByNil

`func (o *ProjectClusterListResponseInner) SetPickedByNil(b bool)`

 SetPickedByNil sets the value for PickedBy to be an explicit nil

### UnsetPickedBy
`func (o *ProjectClusterListResponseInner) UnsetPickedBy()`

UnsetPickedBy ensures that no value is present for PickedBy, not even an explicit nil
### GetPosition

`func (o *ProjectClusterListResponseInner) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *ProjectClusterListResponseInner) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *ProjectClusterListResponseInner) SetPosition(v int32)`

SetPosition sets Position field to given value.


### GetRunningCycles

`func (o *ProjectClusterListResponseInner) GetRunningCycles() int32`

GetRunningCycles returns the RunningCycles field if non-nil, zero value otherwise.

### GetRunningCyclesOk

`func (o *ProjectClusterListResponseInner) GetRunningCyclesOk() (*int32, bool)`

GetRunningCyclesOk returns a tuple with the RunningCycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunningCycles

`func (o *ProjectClusterListResponseInner) SetRunningCycles(v int32)`

SetRunningCycles sets RunningCycles field to given value.


### GetStatus

`func (o *ProjectClusterListResponseInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProjectClusterListResponseInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProjectClusterListResponseInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTakesWork

`func (o *ProjectClusterListResponseInner) GetTakesWork() bool`

GetTakesWork returns the TakesWork field if non-nil, zero value otherwise.

### GetTakesWorkOk

`func (o *ProjectClusterListResponseInner) GetTakesWorkOk() (*bool, bool)`

GetTakesWorkOk returns a tuple with the TakesWork field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTakesWork

`func (o *ProjectClusterListResponseInner) SetTakesWork(v bool)`

SetTakesWork sets TakesWork field to given value.


### GetViews

`func (o *ProjectClusterListResponseInner) GetViews() []string`

GetViews returns the Views field if non-nil, zero value otherwise.

### GetViewsOk

`func (o *ProjectClusterListResponseInner) GetViewsOk() (*[]string, bool)`

GetViewsOk returns a tuple with the Views field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViews

`func (o *ProjectClusterListResponseInner) SetViews(v []string)`

SetViews sets Views field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


