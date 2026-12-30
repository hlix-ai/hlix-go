# ResolveIdlePeriodResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Action** | **string** |  |
**DroppedEntryIds** | **[]string** |  |
**IdlePeriodId** | **string** |  |
**Resolutions** | [**[]ResolveIdlePeriodResponseResolutionsInner**](ResolveIdlePeriodResponseResolutionsInner.md) |  |
**Status** | **string** |  |
**TotalOverlapSec** | **int32** |  |
**UpdatedEntries** | [**[]ActiveTimersResponseTimersInner**](ActiveTimersResponseTimersInner.md) |  |
**WouldDropEntryIds** | **[]string** |  |

## Methods

### NewResolveIdlePeriodResponse

`func NewResolveIdlePeriodResponse(action string, droppedEntryIds []string, idlePeriodId string, resolutions []ResolveIdlePeriodResponseResolutionsInner, status string, totalOverlapSec int32, updatedEntries []ActiveTimersResponseTimersInner, wouldDropEntryIds []string, ) *ResolveIdlePeriodResponse`

NewResolveIdlePeriodResponse instantiates a new ResolveIdlePeriodResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewResolveIdlePeriodResponseWithDefaults

`func NewResolveIdlePeriodResponseWithDefaults() *ResolveIdlePeriodResponse`

NewResolveIdlePeriodResponseWithDefaults instantiates a new ResolveIdlePeriodResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAction

`func (o *ResolveIdlePeriodResponse) GetAction() string`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *ResolveIdlePeriodResponse) GetActionOk() (*string, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *ResolveIdlePeriodResponse) SetAction(v string)`

SetAction sets Action field to given value.


### GetDroppedEntryIds

`func (o *ResolveIdlePeriodResponse) GetDroppedEntryIds() []string`

GetDroppedEntryIds returns the DroppedEntryIds field if non-nil, zero value otherwise.

### GetDroppedEntryIdsOk

`func (o *ResolveIdlePeriodResponse) GetDroppedEntryIdsOk() (*[]string, bool)`

GetDroppedEntryIdsOk returns a tuple with the DroppedEntryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDroppedEntryIds

`func (o *ResolveIdlePeriodResponse) SetDroppedEntryIds(v []string)`

SetDroppedEntryIds sets DroppedEntryIds field to given value.


### GetIdlePeriodId

`func (o *ResolveIdlePeriodResponse) GetIdlePeriodId() string`

GetIdlePeriodId returns the IdlePeriodId field if non-nil, zero value otherwise.

### GetIdlePeriodIdOk

`func (o *ResolveIdlePeriodResponse) GetIdlePeriodIdOk() (*string, bool)`

GetIdlePeriodIdOk returns a tuple with the IdlePeriodId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdlePeriodId

`func (o *ResolveIdlePeriodResponse) SetIdlePeriodId(v string)`

SetIdlePeriodId sets IdlePeriodId field to given value.


### GetResolutions

`func (o *ResolveIdlePeriodResponse) GetResolutions() []ResolveIdlePeriodResponseResolutionsInner`

GetResolutions returns the Resolutions field if non-nil, zero value otherwise.

### GetResolutionsOk

`func (o *ResolveIdlePeriodResponse) GetResolutionsOk() (*[]ResolveIdlePeriodResponseResolutionsInner, bool)`

GetResolutionsOk returns a tuple with the Resolutions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolutions

`func (o *ResolveIdlePeriodResponse) SetResolutions(v []ResolveIdlePeriodResponseResolutionsInner)`

SetResolutions sets Resolutions field to given value.


### GetStatus

`func (o *ResolveIdlePeriodResponse) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ResolveIdlePeriodResponse) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ResolveIdlePeriodResponse) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTotalOverlapSec

`func (o *ResolveIdlePeriodResponse) GetTotalOverlapSec() int32`

GetTotalOverlapSec returns the TotalOverlapSec field if non-nil, zero value otherwise.

### GetTotalOverlapSecOk

`func (o *ResolveIdlePeriodResponse) GetTotalOverlapSecOk() (*int32, bool)`

GetTotalOverlapSecOk returns a tuple with the TotalOverlapSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalOverlapSec

`func (o *ResolveIdlePeriodResponse) SetTotalOverlapSec(v int32)`

SetTotalOverlapSec sets TotalOverlapSec field to given value.


### GetUpdatedEntries

`func (o *ResolveIdlePeriodResponse) GetUpdatedEntries() []ActiveTimersResponseTimersInner`

GetUpdatedEntries returns the UpdatedEntries field if non-nil, zero value otherwise.

### GetUpdatedEntriesOk

`func (o *ResolveIdlePeriodResponse) GetUpdatedEntriesOk() (*[]ActiveTimersResponseTimersInner, bool)`

GetUpdatedEntriesOk returns a tuple with the UpdatedEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedEntries

`func (o *ResolveIdlePeriodResponse) SetUpdatedEntries(v []ActiveTimersResponseTimersInner)`

SetUpdatedEntries sets UpdatedEntries field to given value.


### GetWouldDropEntryIds

`func (o *ResolveIdlePeriodResponse) GetWouldDropEntryIds() []string`

GetWouldDropEntryIds returns the WouldDropEntryIds field if non-nil, zero value otherwise.

### GetWouldDropEntryIdsOk

`func (o *ResolveIdlePeriodResponse) GetWouldDropEntryIdsOk() (*[]string, bool)`

GetWouldDropEntryIdsOk returns a tuple with the WouldDropEntryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWouldDropEntryIds

`func (o *ResolveIdlePeriodResponse) SetWouldDropEntryIds(v []string)`

SetWouldDropEntryIds sets WouldDropEntryIds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


