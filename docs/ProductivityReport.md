# ProductivityReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BySize** | [**[]ClusterInsightsReportDeliverySizesInner**](ClusterInsightsReportDeliverySizesInner.md) |  |
**CyclesDone** | **int32** |  |
**GeneratedAt** | **string** |  |
**MedianCostMicros** | **NullableInt64** |  |
**MedianMsToDone** | **NullableInt32** |  |
**MediansSampled** | **bool** |  |
**Period** | [**AgencyBillingReportPeriod**](AgencyBillingReportPeriod.md) |  |
**ProjectId** | **NullableString** |  |
**TasksDone** | **int32** |  |
**TasksPerDay** | [**[]ProductivityReportTasksPerDayInner**](ProductivityReportTasksPerDayInner.md) |  |

## Methods

### NewProductivityReport

`func NewProductivityReport(bySize []ClusterInsightsReportDeliverySizesInner, cyclesDone int32, generatedAt string, medianCostMicros NullableInt64, medianMsToDone NullableInt32, mediansSampled bool, period AgencyBillingReportPeriod, projectId NullableString, tasksDone int32, tasksPerDay []ProductivityReportTasksPerDayInner, ) *ProductivityReport`

NewProductivityReport instantiates a new ProductivityReport object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProductivityReportWithDefaults

`func NewProductivityReportWithDefaults() *ProductivityReport`

NewProductivityReportWithDefaults instantiates a new ProductivityReport object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBySize

`func (o *ProductivityReport) GetBySize() []ClusterInsightsReportDeliverySizesInner`

GetBySize returns the BySize field if non-nil, zero value otherwise.

### GetBySizeOk

`func (o *ProductivityReport) GetBySizeOk() (*[]ClusterInsightsReportDeliverySizesInner, bool)`

GetBySizeOk returns a tuple with the BySize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBySize

`func (o *ProductivityReport) SetBySize(v []ClusterInsightsReportDeliverySizesInner)`

SetBySize sets BySize field to given value.


### GetCyclesDone

`func (o *ProductivityReport) GetCyclesDone() int32`

GetCyclesDone returns the CyclesDone field if non-nil, zero value otherwise.

### GetCyclesDoneOk

`func (o *ProductivityReport) GetCyclesDoneOk() (*int32, bool)`

GetCyclesDoneOk returns a tuple with the CyclesDone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCyclesDone

`func (o *ProductivityReport) SetCyclesDone(v int32)`

SetCyclesDone sets CyclesDone field to given value.


### GetGeneratedAt

`func (o *ProductivityReport) GetGeneratedAt() string`

GetGeneratedAt returns the GeneratedAt field if non-nil, zero value otherwise.

### GetGeneratedAtOk

`func (o *ProductivityReport) GetGeneratedAtOk() (*string, bool)`

GetGeneratedAtOk returns a tuple with the GeneratedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneratedAt

`func (o *ProductivityReport) SetGeneratedAt(v string)`

SetGeneratedAt sets GeneratedAt field to given value.


### GetMedianCostMicros

`func (o *ProductivityReport) GetMedianCostMicros() int64`

GetMedianCostMicros returns the MedianCostMicros field if non-nil, zero value otherwise.

### GetMedianCostMicrosOk

`func (o *ProductivityReport) GetMedianCostMicrosOk() (*int64, bool)`

GetMedianCostMicrosOk returns a tuple with the MedianCostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedianCostMicros

`func (o *ProductivityReport) SetMedianCostMicros(v int64)`

SetMedianCostMicros sets MedianCostMicros field to given value.


### SetMedianCostMicrosNil

`func (o *ProductivityReport) SetMedianCostMicrosNil(b bool)`

 SetMedianCostMicrosNil sets the value for MedianCostMicros to be an explicit nil

### UnsetMedianCostMicros
`func (o *ProductivityReport) UnsetMedianCostMicros()`

UnsetMedianCostMicros ensures that no value is present for MedianCostMicros, not even an explicit nil
### GetMedianMsToDone

`func (o *ProductivityReport) GetMedianMsToDone() int32`

GetMedianMsToDone returns the MedianMsToDone field if non-nil, zero value otherwise.

### GetMedianMsToDoneOk

`func (o *ProductivityReport) GetMedianMsToDoneOk() (*int32, bool)`

GetMedianMsToDoneOk returns a tuple with the MedianMsToDone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMedianMsToDone

`func (o *ProductivityReport) SetMedianMsToDone(v int32)`

SetMedianMsToDone sets MedianMsToDone field to given value.


### SetMedianMsToDoneNil

`func (o *ProductivityReport) SetMedianMsToDoneNil(b bool)`

 SetMedianMsToDoneNil sets the value for MedianMsToDone to be an explicit nil

### UnsetMedianMsToDone
`func (o *ProductivityReport) UnsetMedianMsToDone()`

UnsetMedianMsToDone ensures that no value is present for MedianMsToDone, not even an explicit nil
### GetMediansSampled

`func (o *ProductivityReport) GetMediansSampled() bool`

GetMediansSampled returns the MediansSampled field if non-nil, zero value otherwise.

### GetMediansSampledOk

`func (o *ProductivityReport) GetMediansSampledOk() (*bool, bool)`

GetMediansSampledOk returns a tuple with the MediansSampled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediansSampled

`func (o *ProductivityReport) SetMediansSampled(v bool)`

SetMediansSampled sets MediansSampled field to given value.


### GetPeriod

`func (o *ProductivityReport) GetPeriod() AgencyBillingReportPeriod`

GetPeriod returns the Period field if non-nil, zero value otherwise.

### GetPeriodOk

`func (o *ProductivityReport) GetPeriodOk() (*AgencyBillingReportPeriod, bool)`

GetPeriodOk returns a tuple with the Period field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriod

`func (o *ProductivityReport) SetPeriod(v AgencyBillingReportPeriod)`

SetPeriod sets Period field to given value.


### GetProjectId

`func (o *ProductivityReport) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ProductivityReport) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ProductivityReport) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *ProductivityReport) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *ProductivityReport) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetTasksDone

`func (o *ProductivityReport) GetTasksDone() int32`

GetTasksDone returns the TasksDone field if non-nil, zero value otherwise.

### GetTasksDoneOk

`func (o *ProductivityReport) GetTasksDoneOk() (*int32, bool)`

GetTasksDoneOk returns a tuple with the TasksDone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasksDone

`func (o *ProductivityReport) SetTasksDone(v int32)`

SetTasksDone sets TasksDone field to given value.


### GetTasksPerDay

`func (o *ProductivityReport) GetTasksPerDay() []ProductivityReportTasksPerDayInner`

GetTasksPerDay returns the TasksPerDay field if non-nil, zero value otherwise.

### GetTasksPerDayOk

`func (o *ProductivityReport) GetTasksPerDayOk() (*[]ProductivityReportTasksPerDayInner, bool)`

GetTasksPerDayOk returns a tuple with the TasksPerDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasksPerDay

`func (o *ProductivityReport) SetTasksPerDay(v []ProductivityReportTasksPerDayInner)`

SetTasksPerDay sets TasksPerDay field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


