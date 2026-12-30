# GrowthOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Autopilot** | [**GrowthOverviewAutopilot**](GrowthOverviewAutopilot.md) |  |
**Budget** | [**GrowthOverviewBudget**](GrowthOverviewBudget.md) |  |
**Campaigns** | [**[]GrowthOverviewCampaignsInner**](GrowthOverviewCampaignsInner.md) |  |
**CostPerEmailMicros** | **NullableInt64** |  |
**Days** | [**[]GrowthOverviewDaysInner**](GrowthOverviewDaysInner.md) |  |
**Failed** | **int32** |  |
**LastReplies** | [**[]GrowthOverviewLastRepliesInner**](GrowthOverviewLastRepliesInner.md) |  |
**ModelsMicros** | **int64** |  |
**Previous** | [**NullableGrowthOverviewPrevious**](GrowthOverviewPrevious.md) |  |
**Range** | [**GrowthOverviewRange**](GrowthOverviewRange.md) |  |
**Totals** | [**GrowthOverviewTotals**](GrowthOverviewTotals.md) |  |
**Waiting** | [**GrowthOverviewWaiting**](GrowthOverviewWaiting.md) |  |

## Methods

### NewGrowthOverview

`func NewGrowthOverview(autopilot GrowthOverviewAutopilot, budget GrowthOverviewBudget, campaigns []GrowthOverviewCampaignsInner, costPerEmailMicros NullableInt64, days []GrowthOverviewDaysInner, failed int32, lastReplies []GrowthOverviewLastRepliesInner, modelsMicros int64, previous NullableGrowthOverviewPrevious, range_ GrowthOverviewRange, totals GrowthOverviewTotals, waiting GrowthOverviewWaiting, ) *GrowthOverview`

NewGrowthOverview instantiates a new GrowthOverview object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewGrowthOverviewWithDefaults

`func NewGrowthOverviewWithDefaults() *GrowthOverview`

NewGrowthOverviewWithDefaults instantiates a new GrowthOverview object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutopilot

`func (o *GrowthOverview) GetAutopilot() GrowthOverviewAutopilot`

GetAutopilot returns the Autopilot field if non-nil, zero value otherwise.

### GetAutopilotOk

`func (o *GrowthOverview) GetAutopilotOk() (*GrowthOverviewAutopilot, bool)`

GetAutopilotOk returns a tuple with the Autopilot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutopilot

`func (o *GrowthOverview) SetAutopilot(v GrowthOverviewAutopilot)`

SetAutopilot sets Autopilot field to given value.


### GetBudget

`func (o *GrowthOverview) GetBudget() GrowthOverviewBudget`

GetBudget returns the Budget field if non-nil, zero value otherwise.

### GetBudgetOk

`func (o *GrowthOverview) GetBudgetOk() (*GrowthOverviewBudget, bool)`

GetBudgetOk returns a tuple with the Budget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBudget

`func (o *GrowthOverview) SetBudget(v GrowthOverviewBudget)`

SetBudget sets Budget field to given value.


### GetCampaigns

`func (o *GrowthOverview) GetCampaigns() []GrowthOverviewCampaignsInner`

GetCampaigns returns the Campaigns field if non-nil, zero value otherwise.

### GetCampaignsOk

`func (o *GrowthOverview) GetCampaignsOk() (*[]GrowthOverviewCampaignsInner, bool)`

GetCampaignsOk returns a tuple with the Campaigns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaigns

`func (o *GrowthOverview) SetCampaigns(v []GrowthOverviewCampaignsInner)`

SetCampaigns sets Campaigns field to given value.


### GetCostPerEmailMicros

`func (o *GrowthOverview) GetCostPerEmailMicros() int64`

GetCostPerEmailMicros returns the CostPerEmailMicros field if non-nil, zero value otherwise.

### GetCostPerEmailMicrosOk

`func (o *GrowthOverview) GetCostPerEmailMicrosOk() (*int64, bool)`

GetCostPerEmailMicrosOk returns a tuple with the CostPerEmailMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostPerEmailMicros

`func (o *GrowthOverview) SetCostPerEmailMicros(v int64)`

SetCostPerEmailMicros sets CostPerEmailMicros field to given value.


### SetCostPerEmailMicrosNil

`func (o *GrowthOverview) SetCostPerEmailMicrosNil(b bool)`

 SetCostPerEmailMicrosNil sets the value for CostPerEmailMicros to be an explicit nil

### UnsetCostPerEmailMicros
`func (o *GrowthOverview) UnsetCostPerEmailMicros()`

UnsetCostPerEmailMicros ensures that no value is present for CostPerEmailMicros, not even an explicit nil
### GetDays

`func (o *GrowthOverview) GetDays() []GrowthOverviewDaysInner`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *GrowthOverview) GetDaysOk() (*[]GrowthOverviewDaysInner, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *GrowthOverview) SetDays(v []GrowthOverviewDaysInner)`

SetDays sets Days field to given value.


### GetFailed

`func (o *GrowthOverview) GetFailed() int32`

GetFailed returns the Failed field if non-nil, zero value otherwise.

### GetFailedOk

`func (o *GrowthOverview) GetFailedOk() (*int32, bool)`

GetFailedOk returns a tuple with the Failed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailed

`func (o *GrowthOverview) SetFailed(v int32)`

SetFailed sets Failed field to given value.


### GetLastReplies

`func (o *GrowthOverview) GetLastReplies() []GrowthOverviewLastRepliesInner`

GetLastReplies returns the LastReplies field if non-nil, zero value otherwise.

### GetLastRepliesOk

`func (o *GrowthOverview) GetLastRepliesOk() (*[]GrowthOverviewLastRepliesInner, bool)`

GetLastRepliesOk returns a tuple with the LastReplies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReplies

`func (o *GrowthOverview) SetLastReplies(v []GrowthOverviewLastRepliesInner)`

SetLastReplies sets LastReplies field to given value.


### GetModelsMicros

`func (o *GrowthOverview) GetModelsMicros() int64`

GetModelsMicros returns the ModelsMicros field if non-nil, zero value otherwise.

### GetModelsMicrosOk

`func (o *GrowthOverview) GetModelsMicrosOk() (*int64, bool)`

GetModelsMicrosOk returns a tuple with the ModelsMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelsMicros

`func (o *GrowthOverview) SetModelsMicros(v int64)`

SetModelsMicros sets ModelsMicros field to given value.


### GetPrevious

`func (o *GrowthOverview) GetPrevious() GrowthOverviewPrevious`

GetPrevious returns the Previous field if non-nil, zero value otherwise.

### GetPreviousOk

`func (o *GrowthOverview) GetPreviousOk() (*GrowthOverviewPrevious, bool)`

GetPreviousOk returns a tuple with the Previous field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrevious

`func (o *GrowthOverview) SetPrevious(v GrowthOverviewPrevious)`

SetPrevious sets Previous field to given value.


### SetPreviousNil

`func (o *GrowthOverview) SetPreviousNil(b bool)`

 SetPreviousNil sets the value for Previous to be an explicit nil

### UnsetPrevious
`func (o *GrowthOverview) UnsetPrevious()`

UnsetPrevious ensures that no value is present for Previous, not even an explicit nil
### GetRange

`func (o *GrowthOverview) GetRange() GrowthOverviewRange`

GetRange returns the Range field if non-nil, zero value otherwise.

### GetRangeOk

`func (o *GrowthOverview) GetRangeOk() (*GrowthOverviewRange, bool)`

GetRangeOk returns a tuple with the Range field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRange

`func (o *GrowthOverview) SetRange(v GrowthOverviewRange)`

SetRange sets Range field to given value.


### GetTotals

`func (o *GrowthOverview) GetTotals() GrowthOverviewTotals`

GetTotals returns the Totals field if non-nil, zero value otherwise.

### GetTotalsOk

`func (o *GrowthOverview) GetTotalsOk() (*GrowthOverviewTotals, bool)`

GetTotalsOk returns a tuple with the Totals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotals

`func (o *GrowthOverview) SetTotals(v GrowthOverviewTotals)`

SetTotals sets Totals field to given value.


### GetWaiting

`func (o *GrowthOverview) GetWaiting() GrowthOverviewWaiting`

GetWaiting returns the Waiting field if non-nil, zero value otherwise.

### GetWaitingOk

`func (o *GrowthOverview) GetWaitingOk() (*GrowthOverviewWaiting, bool)`

GetWaitingOk returns a tuple with the Waiting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaiting

`func (o *GrowthOverview) SetWaiting(v GrowthOverviewWaiting)`

SetWaiting sets Waiting field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


