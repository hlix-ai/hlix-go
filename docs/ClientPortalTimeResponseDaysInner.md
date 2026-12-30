# ClientPortalTimeResponseDaysInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DateKey** | **string** |  |
**Groups** | [**[]ClientPortalTimeResponseDaysInnerGroupsInner**](ClientPortalTimeResponseDaysInnerGroupsInner.md) |  |
**TotalDurationSec** | **int32** |  |

## Methods

### NewClientPortalTimeResponseDaysInner

`func NewClientPortalTimeResponseDaysInner(dateKey string, groups []ClientPortalTimeResponseDaysInnerGroupsInner, totalDurationSec int32, ) *ClientPortalTimeResponseDaysInner`

NewClientPortalTimeResponseDaysInner instantiates a new ClientPortalTimeResponseDaysInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientPortalTimeResponseDaysInnerWithDefaults

`func NewClientPortalTimeResponseDaysInnerWithDefaults() *ClientPortalTimeResponseDaysInner`

NewClientPortalTimeResponseDaysInnerWithDefaults instantiates a new ClientPortalTimeResponseDaysInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDateKey

`func (o *ClientPortalTimeResponseDaysInner) GetDateKey() string`

GetDateKey returns the DateKey field if non-nil, zero value otherwise.

### GetDateKeyOk

`func (o *ClientPortalTimeResponseDaysInner) GetDateKeyOk() (*string, bool)`

GetDateKeyOk returns a tuple with the DateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateKey

`func (o *ClientPortalTimeResponseDaysInner) SetDateKey(v string)`

SetDateKey sets DateKey field to given value.


### GetGroups

`func (o *ClientPortalTimeResponseDaysInner) GetGroups() []ClientPortalTimeResponseDaysInnerGroupsInner`

GetGroups returns the Groups field if non-nil, zero value otherwise.

### GetGroupsOk

`func (o *ClientPortalTimeResponseDaysInner) GetGroupsOk() (*[]ClientPortalTimeResponseDaysInnerGroupsInner, bool)`

GetGroupsOk returns a tuple with the Groups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroups

`func (o *ClientPortalTimeResponseDaysInner) SetGroups(v []ClientPortalTimeResponseDaysInnerGroupsInner)`

SetGroups sets Groups field to given value.


### GetTotalDurationSec

`func (o *ClientPortalTimeResponseDaysInner) GetTotalDurationSec() int32`

GetTotalDurationSec returns the TotalDurationSec field if non-nil, zero value otherwise.

### GetTotalDurationSecOk

`func (o *ClientPortalTimeResponseDaysInner) GetTotalDurationSecOk() (*int32, bool)`

GetTotalDurationSecOk returns a tuple with the TotalDurationSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDurationSec

`func (o *ClientPortalTimeResponseDaysInner) SetTotalDurationSec(v int32)`

SetTotalDurationSec sets TotalDurationSec field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


