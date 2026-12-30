# ClusterGrowthSent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]ClusterGrowthSentItemsInner**](ClusterGrowthSentItemsInner.md) |  |
**Limit** | **int32** |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewClusterGrowthSent

`func NewClusterGrowthSent(items []ClusterGrowthSentItemsInner, limit int32, nextCursor NullableString, ) *ClusterGrowthSent`

NewClusterGrowthSent instantiates a new ClusterGrowthSent object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterGrowthSentWithDefaults

`func NewClusterGrowthSentWithDefaults() *ClusterGrowthSent`

NewClusterGrowthSentWithDefaults instantiates a new ClusterGrowthSent object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *ClusterGrowthSent) GetItems() []ClusterGrowthSentItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ClusterGrowthSent) GetItemsOk() (*[]ClusterGrowthSentItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ClusterGrowthSent) SetItems(v []ClusterGrowthSentItemsInner)`

SetItems sets Items field to given value.


### GetLimit

`func (o *ClusterGrowthSent) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *ClusterGrowthSent) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *ClusterGrowthSent) SetLimit(v int32)`

SetLimit sets Limit field to given value.


### GetNextCursor

`func (o *ClusterGrowthSent) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ClusterGrowthSent) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ClusterGrowthSent) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *ClusterGrowthSent) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *ClusterGrowthSent) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


