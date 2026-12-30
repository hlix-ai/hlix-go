# ClusterGrowthLeads

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]ClusterGrowthLeadsItemsInner**](ClusterGrowthLeadsItemsInner.md) |  |
**Limit** | **int32** |  |
**NextCursor** | **NullableString** | Pass it as &#x60;cursor&#x60; for the next page; null on the last page. |

## Methods

### NewClusterGrowthLeads

`func NewClusterGrowthLeads(items []ClusterGrowthLeadsItemsInner, limit int32, nextCursor NullableString, ) *ClusterGrowthLeads`

NewClusterGrowthLeads instantiates a new ClusterGrowthLeads object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterGrowthLeadsWithDefaults

`func NewClusterGrowthLeadsWithDefaults() *ClusterGrowthLeads`

NewClusterGrowthLeadsWithDefaults instantiates a new ClusterGrowthLeads object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *ClusterGrowthLeads) GetItems() []ClusterGrowthLeadsItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ClusterGrowthLeads) GetItemsOk() (*[]ClusterGrowthLeadsItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ClusterGrowthLeads) SetItems(v []ClusterGrowthLeadsItemsInner)`

SetItems sets Items field to given value.


### GetLimit

`func (o *ClusterGrowthLeads) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *ClusterGrowthLeads) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *ClusterGrowthLeads) SetLimit(v int32)`

SetLimit sets Limit field to given value.


### GetNextCursor

`func (o *ClusterGrowthLeads) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ClusterGrowthLeads) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ClusterGrowthLeads) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *ClusterGrowthLeads) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *ClusterGrowthLeads) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


