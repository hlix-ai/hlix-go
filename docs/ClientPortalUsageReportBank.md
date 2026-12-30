# ClientPortalUsageReportBank

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BoughtOn** | **string** |  |
**LastsUntil** | **NullableString** |  |
**LeftMinutes** | **int32** |  |
**Months** | [**[]ClientPortalUsageReportBankMonthsInner**](ClientPortalUsageReportBankMonthsInner.md) |  |
**TotalMinutes** | **int32** |  |

## Methods

### NewClientPortalUsageReportBank

`func NewClientPortalUsageReportBank(boughtOn string, lastsUntil NullableString, leftMinutes int32, months []ClientPortalUsageReportBankMonthsInner, totalMinutes int32, ) *ClientPortalUsageReportBank`

NewClientPortalUsageReportBank instantiates a new ClientPortalUsageReportBank object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientPortalUsageReportBankWithDefaults

`func NewClientPortalUsageReportBankWithDefaults() *ClientPortalUsageReportBank`

NewClientPortalUsageReportBankWithDefaults instantiates a new ClientPortalUsageReportBank object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBoughtOn

`func (o *ClientPortalUsageReportBank) GetBoughtOn() string`

GetBoughtOn returns the BoughtOn field if non-nil, zero value otherwise.

### GetBoughtOnOk

`func (o *ClientPortalUsageReportBank) GetBoughtOnOk() (*string, bool)`

GetBoughtOnOk returns a tuple with the BoughtOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBoughtOn

`func (o *ClientPortalUsageReportBank) SetBoughtOn(v string)`

SetBoughtOn sets BoughtOn field to given value.


### GetLastsUntil

`func (o *ClientPortalUsageReportBank) GetLastsUntil() string`

GetLastsUntil returns the LastsUntil field if non-nil, zero value otherwise.

### GetLastsUntilOk

`func (o *ClientPortalUsageReportBank) GetLastsUntilOk() (*string, bool)`

GetLastsUntilOk returns a tuple with the LastsUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastsUntil

`func (o *ClientPortalUsageReportBank) SetLastsUntil(v string)`

SetLastsUntil sets LastsUntil field to given value.


### SetLastsUntilNil

`func (o *ClientPortalUsageReportBank) SetLastsUntilNil(b bool)`

 SetLastsUntilNil sets the value for LastsUntil to be an explicit nil

### UnsetLastsUntil
`func (o *ClientPortalUsageReportBank) UnsetLastsUntil()`

UnsetLastsUntil ensures that no value is present for LastsUntil, not even an explicit nil
### GetLeftMinutes

`func (o *ClientPortalUsageReportBank) GetLeftMinutes() int32`

GetLeftMinutes returns the LeftMinutes field if non-nil, zero value otherwise.

### GetLeftMinutesOk

`func (o *ClientPortalUsageReportBank) GetLeftMinutesOk() (*int32, bool)`

GetLeftMinutesOk returns a tuple with the LeftMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeftMinutes

`func (o *ClientPortalUsageReportBank) SetLeftMinutes(v int32)`

SetLeftMinutes sets LeftMinutes field to given value.


### GetMonths

`func (o *ClientPortalUsageReportBank) GetMonths() []ClientPortalUsageReportBankMonthsInner`

GetMonths returns the Months field if non-nil, zero value otherwise.

### GetMonthsOk

`func (o *ClientPortalUsageReportBank) GetMonthsOk() (*[]ClientPortalUsageReportBankMonthsInner, bool)`

GetMonthsOk returns a tuple with the Months field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonths

`func (o *ClientPortalUsageReportBank) SetMonths(v []ClientPortalUsageReportBankMonthsInner)`

SetMonths sets Months field to given value.


### GetTotalMinutes

`func (o *ClientPortalUsageReportBank) GetTotalMinutes() int32`

GetTotalMinutes returns the TotalMinutes field if non-nil, zero value otherwise.

### GetTotalMinutesOk

`func (o *ClientPortalUsageReportBank) GetTotalMinutesOk() (*int32, bool)`

GetTotalMinutesOk returns a tuple with the TotalMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalMinutes

`func (o *ClientPortalUsageReportBank) SetTotalMinutes(v int32)`

SetTotalMinutes sets TotalMinutes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


