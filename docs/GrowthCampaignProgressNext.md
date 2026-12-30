# GrowthCampaignProgressNext

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Checking** | **int32** |  |
**FinishDate** | **NullableString** |  |
**FirstPlanned** | **int32** |  |
**FirstWaitingForOk** | **int32** |  |
**FollowUps** | [**[]GrowthCampaignProgressNextFollowUpsInner**](GrowthCampaignProgressNextFollowUpsInner.md) |  |
**Holds** | **[]string** |  |
**NextSendAt** | **NullableString** |  |
**PerDay** | **int32** |  |
**ToContact** | **int32** |  |
**WaitingForOk** | **int32** |  |

## Methods

### NewGrowthCampaignProgressNext

`func NewGrowthCampaignProgressNext(checking int32, finishDate NullableString, firstPlanned int32, firstWaitingForOk int32, followUps []GrowthCampaignProgressNextFollowUpsInner, holds []string, nextSendAt NullableString, perDay int32, toContact int32, waitingForOk int32, ) *GrowthCampaignProgressNext`

NewGrowthCampaignProgressNext instantiates a new GrowthCampaignProgressNext object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewGrowthCampaignProgressNextWithDefaults

`func NewGrowthCampaignProgressNextWithDefaults() *GrowthCampaignProgressNext`

NewGrowthCampaignProgressNextWithDefaults instantiates a new GrowthCampaignProgressNext object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetChecking

`func (o *GrowthCampaignProgressNext) GetChecking() int32`

GetChecking returns the Checking field if non-nil, zero value otherwise.

### GetCheckingOk

`func (o *GrowthCampaignProgressNext) GetCheckingOk() (*int32, bool)`

GetCheckingOk returns a tuple with the Checking field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecking

`func (o *GrowthCampaignProgressNext) SetChecking(v int32)`

SetChecking sets Checking field to given value.


### GetFinishDate

`func (o *GrowthCampaignProgressNext) GetFinishDate() string`

GetFinishDate returns the FinishDate field if non-nil, zero value otherwise.

### GetFinishDateOk

`func (o *GrowthCampaignProgressNext) GetFinishDateOk() (*string, bool)`

GetFinishDateOk returns a tuple with the FinishDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishDate

`func (o *GrowthCampaignProgressNext) SetFinishDate(v string)`

SetFinishDate sets FinishDate field to given value.


### SetFinishDateNil

`func (o *GrowthCampaignProgressNext) SetFinishDateNil(b bool)`

 SetFinishDateNil sets the value for FinishDate to be an explicit nil

### UnsetFinishDate
`func (o *GrowthCampaignProgressNext) UnsetFinishDate()`

UnsetFinishDate ensures that no value is present for FinishDate, not even an explicit nil
### GetFirstPlanned

`func (o *GrowthCampaignProgressNext) GetFirstPlanned() int32`

GetFirstPlanned returns the FirstPlanned field if non-nil, zero value otherwise.

### GetFirstPlannedOk

`func (o *GrowthCampaignProgressNext) GetFirstPlannedOk() (*int32, bool)`

GetFirstPlannedOk returns a tuple with the FirstPlanned field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstPlanned

`func (o *GrowthCampaignProgressNext) SetFirstPlanned(v int32)`

SetFirstPlanned sets FirstPlanned field to given value.


### GetFirstWaitingForOk

`func (o *GrowthCampaignProgressNext) GetFirstWaitingForOk() int32`

GetFirstWaitingForOk returns the FirstWaitingForOk field if non-nil, zero value otherwise.

### GetFirstWaitingForOkOk

`func (o *GrowthCampaignProgressNext) GetFirstWaitingForOkOk() (*int32, bool)`

GetFirstWaitingForOkOk returns a tuple with the FirstWaitingForOk field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstWaitingForOk

`func (o *GrowthCampaignProgressNext) SetFirstWaitingForOk(v int32)`

SetFirstWaitingForOk sets FirstWaitingForOk field to given value.


### GetFollowUps

`func (o *GrowthCampaignProgressNext) GetFollowUps() []GrowthCampaignProgressNextFollowUpsInner`

GetFollowUps returns the FollowUps field if non-nil, zero value otherwise.

### GetFollowUpsOk

`func (o *GrowthCampaignProgressNext) GetFollowUpsOk() (*[]GrowthCampaignProgressNextFollowUpsInner, bool)`

GetFollowUpsOk returns a tuple with the FollowUps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFollowUps

`func (o *GrowthCampaignProgressNext) SetFollowUps(v []GrowthCampaignProgressNextFollowUpsInner)`

SetFollowUps sets FollowUps field to given value.


### GetHolds

`func (o *GrowthCampaignProgressNext) GetHolds() []string`

GetHolds returns the Holds field if non-nil, zero value otherwise.

### GetHoldsOk

`func (o *GrowthCampaignProgressNext) GetHoldsOk() (*[]string, bool)`

GetHoldsOk returns a tuple with the Holds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHolds

`func (o *GrowthCampaignProgressNext) SetHolds(v []string)`

SetHolds sets Holds field to given value.


### GetNextSendAt

`func (o *GrowthCampaignProgressNext) GetNextSendAt() string`

GetNextSendAt returns the NextSendAt field if non-nil, zero value otherwise.

### GetNextSendAtOk

`func (o *GrowthCampaignProgressNext) GetNextSendAtOk() (*string, bool)`

GetNextSendAtOk returns a tuple with the NextSendAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextSendAt

`func (o *GrowthCampaignProgressNext) SetNextSendAt(v string)`

SetNextSendAt sets NextSendAt field to given value.


### SetNextSendAtNil

`func (o *GrowthCampaignProgressNext) SetNextSendAtNil(b bool)`

 SetNextSendAtNil sets the value for NextSendAt to be an explicit nil

### UnsetNextSendAt
`func (o *GrowthCampaignProgressNext) UnsetNextSendAt()`

UnsetNextSendAt ensures that no value is present for NextSendAt, not even an explicit nil
### GetPerDay

`func (o *GrowthCampaignProgressNext) GetPerDay() int32`

GetPerDay returns the PerDay field if non-nil, zero value otherwise.

### GetPerDayOk

`func (o *GrowthCampaignProgressNext) GetPerDayOk() (*int32, bool)`

GetPerDayOk returns a tuple with the PerDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPerDay

`func (o *GrowthCampaignProgressNext) SetPerDay(v int32)`

SetPerDay sets PerDay field to given value.


### GetToContact

`func (o *GrowthCampaignProgressNext) GetToContact() int32`

GetToContact returns the ToContact field if non-nil, zero value otherwise.

### GetToContactOk

`func (o *GrowthCampaignProgressNext) GetToContactOk() (*int32, bool)`

GetToContactOk returns a tuple with the ToContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToContact

`func (o *GrowthCampaignProgressNext) SetToContact(v int32)`

SetToContact sets ToContact field to given value.


### GetWaitingForOk

`func (o *GrowthCampaignProgressNext) GetWaitingForOk() int32`

GetWaitingForOk returns the WaitingForOk field if non-nil, zero value otherwise.

### GetWaitingForOkOk

`func (o *GrowthCampaignProgressNext) GetWaitingForOkOk() (*int32, bool)`

GetWaitingForOkOk returns a tuple with the WaitingForOk field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaitingForOk

`func (o *GrowthCampaignProgressNext) SetWaitingForOk(v int32)`

SetWaitingForOk sets WaitingForOk field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


