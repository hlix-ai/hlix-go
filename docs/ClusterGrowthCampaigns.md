# ClusterGrowthCampaigns

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Campaigns** | [**[]ClusterGrowthCampaignsCampaignsInner**](ClusterGrowthCampaignsCampaignsInner.md) |  |
**More** | **bool** | True when the workspace has more campaigns than one answer holds. |

## Methods

### NewClusterGrowthCampaigns

`func NewClusterGrowthCampaigns(campaigns []ClusterGrowthCampaignsCampaignsInner, more bool, ) *ClusterGrowthCampaigns`

NewClusterGrowthCampaigns instantiates a new ClusterGrowthCampaigns object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterGrowthCampaignsWithDefaults

`func NewClusterGrowthCampaignsWithDefaults() *ClusterGrowthCampaigns`

NewClusterGrowthCampaignsWithDefaults instantiates a new ClusterGrowthCampaigns object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCampaigns

`func (o *ClusterGrowthCampaigns) GetCampaigns() []ClusterGrowthCampaignsCampaignsInner`

GetCampaigns returns the Campaigns field if non-nil, zero value otherwise.

### GetCampaignsOk

`func (o *ClusterGrowthCampaigns) GetCampaignsOk() (*[]ClusterGrowthCampaignsCampaignsInner, bool)`

GetCampaignsOk returns a tuple with the Campaigns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaigns

`func (o *ClusterGrowthCampaigns) SetCampaigns(v []ClusterGrowthCampaignsCampaignsInner)`

SetCampaigns sets Campaigns field to given value.


### GetMore

`func (o *ClusterGrowthCampaigns) GetMore() bool`

GetMore returns the More field if non-nil, zero value otherwise.

### GetMoreOk

`func (o *ClusterGrowthCampaigns) GetMoreOk() (*bool, bool)`

GetMoreOk returns a tuple with the More field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMore

`func (o *ClusterGrowthCampaigns) SetMore(v bool)`

SetMore sets More field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


