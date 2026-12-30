# ClientTimeSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Buckets** | [**[]ClientTimeSummaryResponseBucketsInner**](ClientTimeSummaryResponseBucketsInner.md) |  |
**Granularity** | **string** |  |
**OrganizationId** | **string** |  |
**PeriodEndUtc** | **string** |  |
**PeriodStartUtc** | **string** |  |
**Projects** | [**[]ClientTimeSummaryResponseProjectsInner**](ClientTimeSummaryResponseProjectsInner.md) |  |
**TotalBillableSec** | **int32** |  |
**TotalEntries** | **int32** |  |
**TotalNonBillableSec** | **int32** |  |

## Methods

### NewClientTimeSummaryResponse

`func NewClientTimeSummaryResponse(buckets []ClientTimeSummaryResponseBucketsInner, granularity string, organizationId string, periodEndUtc string, periodStartUtc string, projects []ClientTimeSummaryResponseProjectsInner, totalBillableSec int32, totalEntries int32, totalNonBillableSec int32, ) *ClientTimeSummaryResponse`

NewClientTimeSummaryResponse instantiates a new ClientTimeSummaryResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientTimeSummaryResponseWithDefaults

`func NewClientTimeSummaryResponseWithDefaults() *ClientTimeSummaryResponse`

NewClientTimeSummaryResponseWithDefaults instantiates a new ClientTimeSummaryResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBuckets

`func (o *ClientTimeSummaryResponse) GetBuckets() []ClientTimeSummaryResponseBucketsInner`

GetBuckets returns the Buckets field if non-nil, zero value otherwise.

### GetBucketsOk

`func (o *ClientTimeSummaryResponse) GetBucketsOk() (*[]ClientTimeSummaryResponseBucketsInner, bool)`

GetBucketsOk returns a tuple with the Buckets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuckets

`func (o *ClientTimeSummaryResponse) SetBuckets(v []ClientTimeSummaryResponseBucketsInner)`

SetBuckets sets Buckets field to given value.


### GetGranularity

`func (o *ClientTimeSummaryResponse) GetGranularity() string`

GetGranularity returns the Granularity field if non-nil, zero value otherwise.

### GetGranularityOk

`func (o *ClientTimeSummaryResponse) GetGranularityOk() (*string, bool)`

GetGranularityOk returns a tuple with the Granularity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularity

`func (o *ClientTimeSummaryResponse) SetGranularity(v string)`

SetGranularity sets Granularity field to given value.


### GetOrganizationId

`func (o *ClientTimeSummaryResponse) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ClientTimeSummaryResponse) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ClientTimeSummaryResponse) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetPeriodEndUtc

`func (o *ClientTimeSummaryResponse) GetPeriodEndUtc() string`

GetPeriodEndUtc returns the PeriodEndUtc field if non-nil, zero value otherwise.

### GetPeriodEndUtcOk

`func (o *ClientTimeSummaryResponse) GetPeriodEndUtcOk() (*string, bool)`

GetPeriodEndUtcOk returns a tuple with the PeriodEndUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriodEndUtc

`func (o *ClientTimeSummaryResponse) SetPeriodEndUtc(v string)`

SetPeriodEndUtc sets PeriodEndUtc field to given value.


### GetPeriodStartUtc

`func (o *ClientTimeSummaryResponse) GetPeriodStartUtc() string`

GetPeriodStartUtc returns the PeriodStartUtc field if non-nil, zero value otherwise.

### GetPeriodStartUtcOk

`func (o *ClientTimeSummaryResponse) GetPeriodStartUtcOk() (*string, bool)`

GetPeriodStartUtcOk returns a tuple with the PeriodStartUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriodStartUtc

`func (o *ClientTimeSummaryResponse) SetPeriodStartUtc(v string)`

SetPeriodStartUtc sets PeriodStartUtc field to given value.


### GetProjects

`func (o *ClientTimeSummaryResponse) GetProjects() []ClientTimeSummaryResponseProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ClientTimeSummaryResponse) GetProjectsOk() (*[]ClientTimeSummaryResponseProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ClientTimeSummaryResponse) SetProjects(v []ClientTimeSummaryResponseProjectsInner)`

SetProjects sets Projects field to given value.


### GetTotalBillableSec

`func (o *ClientTimeSummaryResponse) GetTotalBillableSec() int32`

GetTotalBillableSec returns the TotalBillableSec field if non-nil, zero value otherwise.

### GetTotalBillableSecOk

`func (o *ClientTimeSummaryResponse) GetTotalBillableSecOk() (*int32, bool)`

GetTotalBillableSecOk returns a tuple with the TotalBillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalBillableSec

`func (o *ClientTimeSummaryResponse) SetTotalBillableSec(v int32)`

SetTotalBillableSec sets TotalBillableSec field to given value.


### GetTotalEntries

`func (o *ClientTimeSummaryResponse) GetTotalEntries() int32`

GetTotalEntries returns the TotalEntries field if non-nil, zero value otherwise.

### GetTotalEntriesOk

`func (o *ClientTimeSummaryResponse) GetTotalEntriesOk() (*int32, bool)`

GetTotalEntriesOk returns a tuple with the TotalEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalEntries

`func (o *ClientTimeSummaryResponse) SetTotalEntries(v int32)`

SetTotalEntries sets TotalEntries field to given value.


### GetTotalNonBillableSec

`func (o *ClientTimeSummaryResponse) GetTotalNonBillableSec() int32`

GetTotalNonBillableSec returns the TotalNonBillableSec field if non-nil, zero value otherwise.

### GetTotalNonBillableSecOk

`func (o *ClientTimeSummaryResponse) GetTotalNonBillableSecOk() (*int32, bool)`

GetTotalNonBillableSecOk returns a tuple with the TotalNonBillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalNonBillableSec

`func (o *ClientTimeSummaryResponse) SetTotalNonBillableSec(v int32)`

SetTotalNonBillableSec sets TotalNonBillableSec field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


