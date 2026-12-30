# GrowthEmailScreen

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CampaignId** | **NullableString** |  |
**Campaigns** | [**[]GrowthEmailScreenCampaignsInner**](GrowthEmailScreenCampaignsInner.md) |  |
**Leads** | [**[]GrowthEmailScreenLeadsInner**](GrowthEmailScreenLeadsInner.md) |  |
**ProjectInstructions** | **NullableString** |  |
**Results** | [**[]GrowthEmailScreenResultsInner**](GrowthEmailScreenResultsInner.md) |  |
**Senders** | **[]string** |  |
**Waiting** | [**GrowthEmailScreenWaiting**](GrowthEmailScreenWaiting.md) |  |

## Methods

### NewGrowthEmailScreen

`func NewGrowthEmailScreen(campaignId NullableString, campaigns []GrowthEmailScreenCampaignsInner, leads []GrowthEmailScreenLeadsInner, projectInstructions NullableString, results []GrowthEmailScreenResultsInner, senders []string, waiting GrowthEmailScreenWaiting, ) *GrowthEmailScreen`

NewGrowthEmailScreen instantiates a new GrowthEmailScreen object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewGrowthEmailScreenWithDefaults

`func NewGrowthEmailScreenWithDefaults() *GrowthEmailScreen`

NewGrowthEmailScreenWithDefaults instantiates a new GrowthEmailScreen object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCampaignId

`func (o *GrowthEmailScreen) GetCampaignId() string`

GetCampaignId returns the CampaignId field if non-nil, zero value otherwise.

### GetCampaignIdOk

`func (o *GrowthEmailScreen) GetCampaignIdOk() (*string, bool)`

GetCampaignIdOk returns a tuple with the CampaignId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaignId

`func (o *GrowthEmailScreen) SetCampaignId(v string)`

SetCampaignId sets CampaignId field to given value.


### SetCampaignIdNil

`func (o *GrowthEmailScreen) SetCampaignIdNil(b bool)`

 SetCampaignIdNil sets the value for CampaignId to be an explicit nil

### UnsetCampaignId
`func (o *GrowthEmailScreen) UnsetCampaignId()`

UnsetCampaignId ensures that no value is present for CampaignId, not even an explicit nil
### GetCampaigns

`func (o *GrowthEmailScreen) GetCampaigns() []GrowthEmailScreenCampaignsInner`

GetCampaigns returns the Campaigns field if non-nil, zero value otherwise.

### GetCampaignsOk

`func (o *GrowthEmailScreen) GetCampaignsOk() (*[]GrowthEmailScreenCampaignsInner, bool)`

GetCampaignsOk returns a tuple with the Campaigns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaigns

`func (o *GrowthEmailScreen) SetCampaigns(v []GrowthEmailScreenCampaignsInner)`

SetCampaigns sets Campaigns field to given value.


### GetLeads

`func (o *GrowthEmailScreen) GetLeads() []GrowthEmailScreenLeadsInner`

GetLeads returns the Leads field if non-nil, zero value otherwise.

### GetLeadsOk

`func (o *GrowthEmailScreen) GetLeadsOk() (*[]GrowthEmailScreenLeadsInner, bool)`

GetLeadsOk returns a tuple with the Leads field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeads

`func (o *GrowthEmailScreen) SetLeads(v []GrowthEmailScreenLeadsInner)`

SetLeads sets Leads field to given value.


### GetProjectInstructions

`func (o *GrowthEmailScreen) GetProjectInstructions() string`

GetProjectInstructions returns the ProjectInstructions field if non-nil, zero value otherwise.

### GetProjectInstructionsOk

`func (o *GrowthEmailScreen) GetProjectInstructionsOk() (*string, bool)`

GetProjectInstructionsOk returns a tuple with the ProjectInstructions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectInstructions

`func (o *GrowthEmailScreen) SetProjectInstructions(v string)`

SetProjectInstructions sets ProjectInstructions field to given value.


### SetProjectInstructionsNil

`func (o *GrowthEmailScreen) SetProjectInstructionsNil(b bool)`

 SetProjectInstructionsNil sets the value for ProjectInstructions to be an explicit nil

### UnsetProjectInstructions
`func (o *GrowthEmailScreen) UnsetProjectInstructions()`

UnsetProjectInstructions ensures that no value is present for ProjectInstructions, not even an explicit nil
### GetResults

`func (o *GrowthEmailScreen) GetResults() []GrowthEmailScreenResultsInner`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *GrowthEmailScreen) GetResultsOk() (*[]GrowthEmailScreenResultsInner, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *GrowthEmailScreen) SetResults(v []GrowthEmailScreenResultsInner)`

SetResults sets Results field to given value.


### GetSenders

`func (o *GrowthEmailScreen) GetSenders() []string`

GetSenders returns the Senders field if non-nil, zero value otherwise.

### GetSendersOk

`func (o *GrowthEmailScreen) GetSendersOk() (*[]string, bool)`

GetSendersOk returns a tuple with the Senders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenders

`func (o *GrowthEmailScreen) SetSenders(v []string)`

SetSenders sets Senders field to given value.


### GetWaiting

`func (o *GrowthEmailScreen) GetWaiting() GrowthEmailScreenWaiting`

GetWaiting returns the Waiting field if non-nil, zero value otherwise.

### GetWaitingOk

`func (o *GrowthEmailScreen) GetWaitingOk() (*GrowthEmailScreenWaiting, bool)`

GetWaitingOk returns a tuple with the Waiting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaiting

`func (o *GrowthEmailScreen) SetWaiting(v GrowthEmailScreenWaiting)`

SetWaiting sets Waiting field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


