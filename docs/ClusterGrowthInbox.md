# ClusterGrowthInbox

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]ClusterGrowthInboxItemsInner**](ClusterGrowthInboxItemsInner.md) |  |
**Limit** | **int32** |  |
**NextCursor** | **NullableString** | Pass it as &#x60;cursor&#x60; for the next page; null on the last page. |

## Methods

### NewClusterGrowthInbox

`func NewClusterGrowthInbox(items []ClusterGrowthInboxItemsInner, limit int32, nextCursor NullableString, ) *ClusterGrowthInbox`

NewClusterGrowthInbox instantiates a new ClusterGrowthInbox object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterGrowthInboxWithDefaults

`func NewClusterGrowthInboxWithDefaults() *ClusterGrowthInbox`

NewClusterGrowthInboxWithDefaults instantiates a new ClusterGrowthInbox object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *ClusterGrowthInbox) GetItems() []ClusterGrowthInboxItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ClusterGrowthInbox) GetItemsOk() (*[]ClusterGrowthInboxItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ClusterGrowthInbox) SetItems(v []ClusterGrowthInboxItemsInner)`

SetItems sets Items field to given value.


### GetLimit

`func (o *ClusterGrowthInbox) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *ClusterGrowthInbox) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *ClusterGrowthInbox) SetLimit(v int32)`

SetLimit sets Limit field to given value.


### GetNextCursor

`func (o *ClusterGrowthInbox) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ClusterGrowthInbox) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ClusterGrowthInbox) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *ClusterGrowthInbox) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *ClusterGrowthInbox) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


