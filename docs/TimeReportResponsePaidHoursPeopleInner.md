# TimeReportResponsePaidHoursPeopleInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApprovedSec** | **int32** |  |
**Buckets** | Pointer to [**[]TimeReportResponsePaidHoursPeopleInnerBucketsInner**](TimeReportResponsePaidHoursPeopleInnerBucketsInner.md) |  | [optional]
**Days** | [**[]TimeReportResponsePaidHoursPeopleInnerDaysInner**](TimeReportResponsePaidHoursPeopleInnerDaysInner.md) |  |
**TotalSec** | **int32** |  |
**UserId** | **string** |  |
**WaitingSec** | **int32** |  |

## Methods

### NewTimeReportResponsePaidHoursPeopleInner

`func NewTimeReportResponsePaidHoursPeopleInner(approvedSec int32, days []TimeReportResponsePaidHoursPeopleInnerDaysInner, totalSec int32, userId string, waitingSec int32, ) *TimeReportResponsePaidHoursPeopleInner`

NewTimeReportResponsePaidHoursPeopleInner instantiates a new TimeReportResponsePaidHoursPeopleInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTimeReportResponsePaidHoursPeopleInnerWithDefaults

`func NewTimeReportResponsePaidHoursPeopleInnerWithDefaults() *TimeReportResponsePaidHoursPeopleInner`

NewTimeReportResponsePaidHoursPeopleInnerWithDefaults instantiates a new TimeReportResponsePaidHoursPeopleInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetApprovedSec

`func (o *TimeReportResponsePaidHoursPeopleInner) GetApprovedSec() int32`

GetApprovedSec returns the ApprovedSec field if non-nil, zero value otherwise.

### GetApprovedSecOk

`func (o *TimeReportResponsePaidHoursPeopleInner) GetApprovedSecOk() (*int32, bool)`

GetApprovedSecOk returns a tuple with the ApprovedSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovedSec

`func (o *TimeReportResponsePaidHoursPeopleInner) SetApprovedSec(v int32)`

SetApprovedSec sets ApprovedSec field to given value.


### GetBuckets

`func (o *TimeReportResponsePaidHoursPeopleInner) GetBuckets() []TimeReportResponsePaidHoursPeopleInnerBucketsInner`

GetBuckets returns the Buckets field if non-nil, zero value otherwise.

### GetBucketsOk

`func (o *TimeReportResponsePaidHoursPeopleInner) GetBucketsOk() (*[]TimeReportResponsePaidHoursPeopleInnerBucketsInner, bool)`

GetBucketsOk returns a tuple with the Buckets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuckets

`func (o *TimeReportResponsePaidHoursPeopleInner) SetBuckets(v []TimeReportResponsePaidHoursPeopleInnerBucketsInner)`

SetBuckets sets Buckets field to given value.

### HasBuckets

`func (o *TimeReportResponsePaidHoursPeopleInner) HasBuckets() bool`

HasBuckets returns a boolean if a field has been set.

### GetDays

`func (o *TimeReportResponsePaidHoursPeopleInner) GetDays() []TimeReportResponsePaidHoursPeopleInnerDaysInner`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *TimeReportResponsePaidHoursPeopleInner) GetDaysOk() (*[]TimeReportResponsePaidHoursPeopleInnerDaysInner, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *TimeReportResponsePaidHoursPeopleInner) SetDays(v []TimeReportResponsePaidHoursPeopleInnerDaysInner)`

SetDays sets Days field to given value.


### GetTotalSec

`func (o *TimeReportResponsePaidHoursPeopleInner) GetTotalSec() int32`

GetTotalSec returns the TotalSec field if non-nil, zero value otherwise.

### GetTotalSecOk

`func (o *TimeReportResponsePaidHoursPeopleInner) GetTotalSecOk() (*int32, bool)`

GetTotalSecOk returns a tuple with the TotalSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalSec

`func (o *TimeReportResponsePaidHoursPeopleInner) SetTotalSec(v int32)`

SetTotalSec sets TotalSec field to given value.


### GetUserId

`func (o *TimeReportResponsePaidHoursPeopleInner) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *TimeReportResponsePaidHoursPeopleInner) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *TimeReportResponsePaidHoursPeopleInner) SetUserId(v string)`

SetUserId sets UserId field to given value.


### GetWaitingSec

`func (o *TimeReportResponsePaidHoursPeopleInner) GetWaitingSec() int32`

GetWaitingSec returns the WaitingSec field if non-nil, zero value otherwise.

### GetWaitingSecOk

`func (o *TimeReportResponsePaidHoursPeopleInner) GetWaitingSecOk() (*int32, bool)`

GetWaitingSecOk returns a tuple with the WaitingSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaitingSec

`func (o *TimeReportResponsePaidHoursPeopleInner) SetWaitingSec(v int32)`

SetWaitingSec sets WaitingSec field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


