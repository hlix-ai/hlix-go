# ListIdlePeriodsResponseIdlePeriodsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AffectedEntries** | [**[]ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner**](ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner.md) |  |
**DurationSec** | **int32** |  |
**EndedAtMs** | **int32** |  |
**Id** | **string** |  |
**StartedAtMs** | **int32** |  |
**TotalOverlapSec** | **int32** |  |

## Methods

### NewListIdlePeriodsResponseIdlePeriodsInner

`func NewListIdlePeriodsResponseIdlePeriodsInner(affectedEntries []ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner, durationSec int32, endedAtMs int32, id string, startedAtMs int32, totalOverlapSec int32, ) *ListIdlePeriodsResponseIdlePeriodsInner`

NewListIdlePeriodsResponseIdlePeriodsInner instantiates a new ListIdlePeriodsResponseIdlePeriodsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewListIdlePeriodsResponseIdlePeriodsInnerWithDefaults

`func NewListIdlePeriodsResponseIdlePeriodsInnerWithDefaults() *ListIdlePeriodsResponseIdlePeriodsInner`

NewListIdlePeriodsResponseIdlePeriodsInnerWithDefaults instantiates a new ListIdlePeriodsResponseIdlePeriodsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAffectedEntries

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetAffectedEntries() []ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner`

GetAffectedEntries returns the AffectedEntries field if non-nil, zero value otherwise.

### GetAffectedEntriesOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetAffectedEntriesOk() (*[]ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner, bool)`

GetAffectedEntriesOk returns a tuple with the AffectedEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAffectedEntries

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) SetAffectedEntries(v []ListIdlePeriodsResponseIdlePeriodsInnerAffectedEntriesInner)`

SetAffectedEntries sets AffectedEntries field to given value.


### GetDurationSec

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetDurationSec() int32`

GetDurationSec returns the DurationSec field if non-nil, zero value otherwise.

### GetDurationSecOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetDurationSecOk() (*int32, bool)`

GetDurationSecOk returns a tuple with the DurationSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSec

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) SetDurationSec(v int32)`

SetDurationSec sets DurationSec field to given value.


### GetEndedAtMs

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetEndedAtMs() int32`

GetEndedAtMs returns the EndedAtMs field if non-nil, zero value otherwise.

### GetEndedAtMsOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetEndedAtMsOk() (*int32, bool)`

GetEndedAtMsOk returns a tuple with the EndedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAtMs

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) SetEndedAtMs(v int32)`

SetEndedAtMs sets EndedAtMs field to given value.


### GetId

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) SetId(v string)`

SetId sets Id field to given value.


### GetStartedAtMs

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetStartedAtMs() int32`

GetStartedAtMs returns the StartedAtMs field if non-nil, zero value otherwise.

### GetStartedAtMsOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetStartedAtMsOk() (*int32, bool)`

GetStartedAtMsOk returns a tuple with the StartedAtMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAtMs

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) SetStartedAtMs(v int32)`

SetStartedAtMs sets StartedAtMs field to given value.


### GetTotalOverlapSec

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetTotalOverlapSec() int32`

GetTotalOverlapSec returns the TotalOverlapSec field if non-nil, zero value otherwise.

### GetTotalOverlapSecOk

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) GetTotalOverlapSecOk() (*int32, bool)`

GetTotalOverlapSecOk returns a tuple with the TotalOverlapSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalOverlapSec

`func (o *ListIdlePeriodsResponseIdlePeriodsInner) SetTotalOverlapSec(v int32)`

SetTotalOverlapSec sets TotalOverlapSec field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


