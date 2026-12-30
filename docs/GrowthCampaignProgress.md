# GrowthCampaignProgress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Contacted** | [**GrowthCampaignProgressContacted**](GrowthCampaignProgressContacted.md) |  |
**Emails** | [**GrowthCampaignProgressEmails**](GrowthCampaignProgressEmails.md) |  |
**Found** | [**GrowthCampaignProgressFound**](GrowthCampaignProgressFound.md) |  |
**Next** | [**GrowthCampaignProgressNext**](GrowthCampaignProgressNext.md) |  |
**Stage** | **NullableString** |  |
**Targets** | [**[]GrowthCampaignProgressTargetsInner**](GrowthCampaignProgressTargetsInner.md) |  |
**UsedTodayMicros** | **int64** |  |
**WhoReplies** | [**GrowthCampaignProgressWhoReplies**](GrowthCampaignProgressWhoReplies.md) |  |

## Methods

### NewGrowthCampaignProgress

`func NewGrowthCampaignProgress(contacted GrowthCampaignProgressContacted, emails GrowthCampaignProgressEmails, found GrowthCampaignProgressFound, next GrowthCampaignProgressNext, stage NullableString, targets []GrowthCampaignProgressTargetsInner, usedTodayMicros int64, whoReplies GrowthCampaignProgressWhoReplies, ) *GrowthCampaignProgress`

NewGrowthCampaignProgress instantiates a new GrowthCampaignProgress object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewGrowthCampaignProgressWithDefaults

`func NewGrowthCampaignProgressWithDefaults() *GrowthCampaignProgress`

NewGrowthCampaignProgressWithDefaults instantiates a new GrowthCampaignProgress object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetContacted

`func (o *GrowthCampaignProgress) GetContacted() GrowthCampaignProgressContacted`

GetContacted returns the Contacted field if non-nil, zero value otherwise.

### GetContactedOk

`func (o *GrowthCampaignProgress) GetContactedOk() (*GrowthCampaignProgressContacted, bool)`

GetContactedOk returns a tuple with the Contacted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContacted

`func (o *GrowthCampaignProgress) SetContacted(v GrowthCampaignProgressContacted)`

SetContacted sets Contacted field to given value.


### GetEmails

`func (o *GrowthCampaignProgress) GetEmails() GrowthCampaignProgressEmails`

GetEmails returns the Emails field if non-nil, zero value otherwise.

### GetEmailsOk

`func (o *GrowthCampaignProgress) GetEmailsOk() (*GrowthCampaignProgressEmails, bool)`

GetEmailsOk returns a tuple with the Emails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmails

`func (o *GrowthCampaignProgress) SetEmails(v GrowthCampaignProgressEmails)`

SetEmails sets Emails field to given value.


### GetFound

`func (o *GrowthCampaignProgress) GetFound() GrowthCampaignProgressFound`

GetFound returns the Found field if non-nil, zero value otherwise.

### GetFoundOk

`func (o *GrowthCampaignProgress) GetFoundOk() (*GrowthCampaignProgressFound, bool)`

GetFoundOk returns a tuple with the Found field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFound

`func (o *GrowthCampaignProgress) SetFound(v GrowthCampaignProgressFound)`

SetFound sets Found field to given value.


### GetNext

`func (o *GrowthCampaignProgress) GetNext() GrowthCampaignProgressNext`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *GrowthCampaignProgress) GetNextOk() (*GrowthCampaignProgressNext, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *GrowthCampaignProgress) SetNext(v GrowthCampaignProgressNext)`

SetNext sets Next field to given value.


### GetStage

`func (o *GrowthCampaignProgress) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *GrowthCampaignProgress) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *GrowthCampaignProgress) SetStage(v string)`

SetStage sets Stage field to given value.


### SetStageNil

`func (o *GrowthCampaignProgress) SetStageNil(b bool)`

 SetStageNil sets the value for Stage to be an explicit nil

### UnsetStage
`func (o *GrowthCampaignProgress) UnsetStage()`

UnsetStage ensures that no value is present for Stage, not even an explicit nil
### GetTargets

`func (o *GrowthCampaignProgress) GetTargets() []GrowthCampaignProgressTargetsInner`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *GrowthCampaignProgress) GetTargetsOk() (*[]GrowthCampaignProgressTargetsInner, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *GrowthCampaignProgress) SetTargets(v []GrowthCampaignProgressTargetsInner)`

SetTargets sets Targets field to given value.


### GetUsedTodayMicros

`func (o *GrowthCampaignProgress) GetUsedTodayMicros() int64`

GetUsedTodayMicros returns the UsedTodayMicros field if non-nil, zero value otherwise.

### GetUsedTodayMicrosOk

`func (o *GrowthCampaignProgress) GetUsedTodayMicrosOk() (*int64, bool)`

GetUsedTodayMicrosOk returns a tuple with the UsedTodayMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedTodayMicros

`func (o *GrowthCampaignProgress) SetUsedTodayMicros(v int64)`

SetUsedTodayMicros sets UsedTodayMicros field to given value.


### GetWhoReplies

`func (o *GrowthCampaignProgress) GetWhoReplies() GrowthCampaignProgressWhoReplies`

GetWhoReplies returns the WhoReplies field if non-nil, zero value otherwise.

### GetWhoRepliesOk

`func (o *GrowthCampaignProgress) GetWhoRepliesOk() (*GrowthCampaignProgressWhoReplies, bool)`

GetWhoRepliesOk returns a tuple with the WhoReplies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhoReplies

`func (o *GrowthCampaignProgress) SetWhoReplies(v GrowthCampaignProgressWhoReplies)`

SetWhoReplies sets WhoReplies field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


