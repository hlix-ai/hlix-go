# QualityReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FailedRunShare** | **NullableFloat32** |  |
**FailedRuns** | **int32** |  |
**FirstPassRate** | **NullableFloat32** |  |
**GeneratedAt** | **string** |  |
**Period** | [**AgencyBillingReportPeriod**](AgencyBillingReportPeriod.md) |  |
**ProjectId** | **NullableString** |  |
**RetriesPerTask** | **NullableFloat32** |  |
**ReviewReopenRate** | **NullableFloat32** |  |
**Runs** | **int32** |  |
**TasksDone** | **int32** |  |

## Methods

### NewQualityReport

`func NewQualityReport(failedRunShare NullableFloat32, failedRuns int32, firstPassRate NullableFloat32, generatedAt string, period AgencyBillingReportPeriod, projectId NullableString, retriesPerTask NullableFloat32, reviewReopenRate NullableFloat32, runs int32, tasksDone int32, ) *QualityReport`

NewQualityReport instantiates a new QualityReport object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewQualityReportWithDefaults

`func NewQualityReportWithDefaults() *QualityReport`

NewQualityReportWithDefaults instantiates a new QualityReport object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetFailedRunShare

`func (o *QualityReport) GetFailedRunShare() float32`

GetFailedRunShare returns the FailedRunShare field if non-nil, zero value otherwise.

### GetFailedRunShareOk

`func (o *QualityReport) GetFailedRunShareOk() (*float32, bool)`

GetFailedRunShareOk returns a tuple with the FailedRunShare field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedRunShare

`func (o *QualityReport) SetFailedRunShare(v float32)`

SetFailedRunShare sets FailedRunShare field to given value.


### SetFailedRunShareNil

`func (o *QualityReport) SetFailedRunShareNil(b bool)`

 SetFailedRunShareNil sets the value for FailedRunShare to be an explicit nil

### UnsetFailedRunShare
`func (o *QualityReport) UnsetFailedRunShare()`

UnsetFailedRunShare ensures that no value is present for FailedRunShare, not even an explicit nil
### GetFailedRuns

`func (o *QualityReport) GetFailedRuns() int32`

GetFailedRuns returns the FailedRuns field if non-nil, zero value otherwise.

### GetFailedRunsOk

`func (o *QualityReport) GetFailedRunsOk() (*int32, bool)`

GetFailedRunsOk returns a tuple with the FailedRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedRuns

`func (o *QualityReport) SetFailedRuns(v int32)`

SetFailedRuns sets FailedRuns field to given value.


### GetFirstPassRate

`func (o *QualityReport) GetFirstPassRate() float32`

GetFirstPassRate returns the FirstPassRate field if non-nil, zero value otherwise.

### GetFirstPassRateOk

`func (o *QualityReport) GetFirstPassRateOk() (*float32, bool)`

GetFirstPassRateOk returns a tuple with the FirstPassRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstPassRate

`func (o *QualityReport) SetFirstPassRate(v float32)`

SetFirstPassRate sets FirstPassRate field to given value.


### SetFirstPassRateNil

`func (o *QualityReport) SetFirstPassRateNil(b bool)`

 SetFirstPassRateNil sets the value for FirstPassRate to be an explicit nil

### UnsetFirstPassRate
`func (o *QualityReport) UnsetFirstPassRate()`

UnsetFirstPassRate ensures that no value is present for FirstPassRate, not even an explicit nil
### GetGeneratedAt

`func (o *QualityReport) GetGeneratedAt() string`

GetGeneratedAt returns the GeneratedAt field if non-nil, zero value otherwise.

### GetGeneratedAtOk

`func (o *QualityReport) GetGeneratedAtOk() (*string, bool)`

GetGeneratedAtOk returns a tuple with the GeneratedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneratedAt

`func (o *QualityReport) SetGeneratedAt(v string)`

SetGeneratedAt sets GeneratedAt field to given value.


### GetPeriod

`func (o *QualityReport) GetPeriod() AgencyBillingReportPeriod`

GetPeriod returns the Period field if non-nil, zero value otherwise.

### GetPeriodOk

`func (o *QualityReport) GetPeriodOk() (*AgencyBillingReportPeriod, bool)`

GetPeriodOk returns a tuple with the Period field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriod

`func (o *QualityReport) SetPeriod(v AgencyBillingReportPeriod)`

SetPeriod sets Period field to given value.


### GetProjectId

`func (o *QualityReport) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *QualityReport) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *QualityReport) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *QualityReport) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *QualityReport) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetRetriesPerTask

`func (o *QualityReport) GetRetriesPerTask() float32`

GetRetriesPerTask returns the RetriesPerTask field if non-nil, zero value otherwise.

### GetRetriesPerTaskOk

`func (o *QualityReport) GetRetriesPerTaskOk() (*float32, bool)`

GetRetriesPerTaskOk returns a tuple with the RetriesPerTask field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetriesPerTask

`func (o *QualityReport) SetRetriesPerTask(v float32)`

SetRetriesPerTask sets RetriesPerTask field to given value.


### SetRetriesPerTaskNil

`func (o *QualityReport) SetRetriesPerTaskNil(b bool)`

 SetRetriesPerTaskNil sets the value for RetriesPerTask to be an explicit nil

### UnsetRetriesPerTask
`func (o *QualityReport) UnsetRetriesPerTask()`

UnsetRetriesPerTask ensures that no value is present for RetriesPerTask, not even an explicit nil
### GetReviewReopenRate

`func (o *QualityReport) GetReviewReopenRate() float32`

GetReviewReopenRate returns the ReviewReopenRate field if non-nil, zero value otherwise.

### GetReviewReopenRateOk

`func (o *QualityReport) GetReviewReopenRateOk() (*float32, bool)`

GetReviewReopenRateOk returns a tuple with the ReviewReopenRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewReopenRate

`func (o *QualityReport) SetReviewReopenRate(v float32)`

SetReviewReopenRate sets ReviewReopenRate field to given value.


### SetReviewReopenRateNil

`func (o *QualityReport) SetReviewReopenRateNil(b bool)`

 SetReviewReopenRateNil sets the value for ReviewReopenRate to be an explicit nil

### UnsetReviewReopenRate
`func (o *QualityReport) UnsetReviewReopenRate()`

UnsetReviewReopenRate ensures that no value is present for ReviewReopenRate, not even an explicit nil
### GetRuns

`func (o *QualityReport) GetRuns() int32`

GetRuns returns the Runs field if non-nil, zero value otherwise.

### GetRunsOk

`func (o *QualityReport) GetRunsOk() (*int32, bool)`

GetRunsOk returns a tuple with the Runs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuns

`func (o *QualityReport) SetRuns(v int32)`

SetRuns sets Runs field to given value.


### GetTasksDone

`func (o *QualityReport) GetTasksDone() int32`

GetTasksDone returns the TasksDone field if non-nil, zero value otherwise.

### GetTasksDoneOk

`func (o *QualityReport) GetTasksDoneOk() (*int32, bool)`

GetTasksDoneOk returns a tuple with the TasksDone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasksDone

`func (o *QualityReport) SetTasksDone(v int32)`

SetTasksDone sets TasksDone field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


