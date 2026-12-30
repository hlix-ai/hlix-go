# ClusterStageItems

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]ClusterStageItemsItemsInner**](ClusterStageItemsItemsInner.md) |  |
**NextCursor** | **NullableString** | Pass it as &#x60;cursor&#x60; for the next page; null on the last page. |

## Methods

### NewClusterStageItems

`func NewClusterStageItems(items []ClusterStageItemsItemsInner, nextCursor NullableString, ) *ClusterStageItems`

NewClusterStageItems instantiates a new ClusterStageItems object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterStageItemsWithDefaults

`func NewClusterStageItemsWithDefaults() *ClusterStageItems`

NewClusterStageItemsWithDefaults instantiates a new ClusterStageItems object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *ClusterStageItems) GetItems() []ClusterStageItemsItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ClusterStageItems) GetItemsOk() (*[]ClusterStageItemsItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ClusterStageItems) SetItems(v []ClusterStageItemsItemsInner)`

SetItems sets Items field to given value.


### GetNextCursor

`func (o *ClusterStageItems) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ClusterStageItems) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ClusterStageItems) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *ClusterStageItems) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *ClusterStageItems) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


