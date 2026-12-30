# ClientPortalUsageReportActivityInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**At** | **string** |  |
**Billable** | **bool** |  |
**Cycle** | [**NullableClientPortalUsageReportActivityInnerCycle**](ClientPortalUsageReportActivityInnerCycle.md) |  |
**EndAt** | **string** |  |
**Id** | **string** |  |
**Micros** | **int32** |  |
**Minutes** | **int32** |  |
**ProjectId** | **string** |  |
**ProjectName** | **string** |  |
**Summary** | **string** |  |
**Title** | **string** |  |
**Who** | [**ClientPortalUsageReportActivityInnerWho**](ClientPortalUsageReportActivityInnerWho.md) |  |

## Methods

### NewClientPortalUsageReportActivityInner

`func NewClientPortalUsageReportActivityInner(at string, billable bool, cycle NullableClientPortalUsageReportActivityInnerCycle, endAt string, id string, micros int32, minutes int32, projectId string, projectName string, summary string, title string, who ClientPortalUsageReportActivityInnerWho, ) *ClientPortalUsageReportActivityInner`

NewClientPortalUsageReportActivityInner instantiates a new ClientPortalUsageReportActivityInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientPortalUsageReportActivityInnerWithDefaults

`func NewClientPortalUsageReportActivityInnerWithDefaults() *ClientPortalUsageReportActivityInner`

NewClientPortalUsageReportActivityInnerWithDefaults instantiates a new ClientPortalUsageReportActivityInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAt

`func (o *ClientPortalUsageReportActivityInner) GetAt() string`

GetAt returns the At field if non-nil, zero value otherwise.

### GetAtOk

`func (o *ClientPortalUsageReportActivityInner) GetAtOk() (*string, bool)`

GetAtOk returns a tuple with the At field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAt

`func (o *ClientPortalUsageReportActivityInner) SetAt(v string)`

SetAt sets At field to given value.


### GetBillable

`func (o *ClientPortalUsageReportActivityInner) GetBillable() bool`

GetBillable returns the Billable field if non-nil, zero value otherwise.

### GetBillableOk

`func (o *ClientPortalUsageReportActivityInner) GetBillableOk() (*bool, bool)`

GetBillableOk returns a tuple with the Billable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillable

`func (o *ClientPortalUsageReportActivityInner) SetBillable(v bool)`

SetBillable sets Billable field to given value.


### GetCycle

`func (o *ClientPortalUsageReportActivityInner) GetCycle() ClientPortalUsageReportActivityInnerCycle`

GetCycle returns the Cycle field if non-nil, zero value otherwise.

### GetCycleOk

`func (o *ClientPortalUsageReportActivityInner) GetCycleOk() (*ClientPortalUsageReportActivityInnerCycle, bool)`

GetCycleOk returns a tuple with the Cycle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycle

`func (o *ClientPortalUsageReportActivityInner) SetCycle(v ClientPortalUsageReportActivityInnerCycle)`

SetCycle sets Cycle field to given value.


### SetCycleNil

`func (o *ClientPortalUsageReportActivityInner) SetCycleNil(b bool)`

 SetCycleNil sets the value for Cycle to be an explicit nil

### UnsetCycle
`func (o *ClientPortalUsageReportActivityInner) UnsetCycle()`

UnsetCycle ensures that no value is present for Cycle, not even an explicit nil
### GetEndAt

`func (o *ClientPortalUsageReportActivityInner) GetEndAt() string`

GetEndAt returns the EndAt field if non-nil, zero value otherwise.

### GetEndAtOk

`func (o *ClientPortalUsageReportActivityInner) GetEndAtOk() (*string, bool)`

GetEndAtOk returns a tuple with the EndAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndAt

`func (o *ClientPortalUsageReportActivityInner) SetEndAt(v string)`

SetEndAt sets EndAt field to given value.


### GetId

`func (o *ClientPortalUsageReportActivityInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClientPortalUsageReportActivityInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClientPortalUsageReportActivityInner) SetId(v string)`

SetId sets Id field to given value.


### GetMicros

`func (o *ClientPortalUsageReportActivityInner) GetMicros() int32`

GetMicros returns the Micros field if non-nil, zero value otherwise.

### GetMicrosOk

`func (o *ClientPortalUsageReportActivityInner) GetMicrosOk() (*int32, bool)`

GetMicrosOk returns a tuple with the Micros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMicros

`func (o *ClientPortalUsageReportActivityInner) SetMicros(v int32)`

SetMicros sets Micros field to given value.


### GetMinutes

`func (o *ClientPortalUsageReportActivityInner) GetMinutes() int32`

GetMinutes returns the Minutes field if non-nil, zero value otherwise.

### GetMinutesOk

`func (o *ClientPortalUsageReportActivityInner) GetMinutesOk() (*int32, bool)`

GetMinutesOk returns a tuple with the Minutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinutes

`func (o *ClientPortalUsageReportActivityInner) SetMinutes(v int32)`

SetMinutes sets Minutes field to given value.


### GetProjectId

`func (o *ClientPortalUsageReportActivityInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClientPortalUsageReportActivityInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClientPortalUsageReportActivityInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *ClientPortalUsageReportActivityInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *ClientPortalUsageReportActivityInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *ClientPortalUsageReportActivityInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetSummary

`func (o *ClientPortalUsageReportActivityInner) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *ClientPortalUsageReportActivityInner) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *ClientPortalUsageReportActivityInner) SetSummary(v string)`

SetSummary sets Summary field to given value.


### GetTitle

`func (o *ClientPortalUsageReportActivityInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ClientPortalUsageReportActivityInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ClientPortalUsageReportActivityInner) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetWho

`func (o *ClientPortalUsageReportActivityInner) GetWho() ClientPortalUsageReportActivityInnerWho`

GetWho returns the Who field if non-nil, zero value otherwise.

### GetWhoOk

`func (o *ClientPortalUsageReportActivityInner) GetWhoOk() (*ClientPortalUsageReportActivityInnerWho, bool)`

GetWhoOk returns a tuple with the Who field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWho

`func (o *ClientPortalUsageReportActivityInner) SetWho(v ClientPortalUsageReportActivityInnerWho)`

SetWho sets Who field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


