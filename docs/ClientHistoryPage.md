# ClientHistoryPage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]ClientHistoryPageItemsInner**](ClientHistoryPageItemsInner.md) |  |
**Total** | **int32** |  |

## Methods

### NewClientHistoryPage

`func NewClientHistoryPage(items []ClientHistoryPageItemsInner, total int32, ) *ClientHistoryPage`

NewClientHistoryPage instantiates a new ClientHistoryPage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientHistoryPageWithDefaults

`func NewClientHistoryPageWithDefaults() *ClientHistoryPage`

NewClientHistoryPageWithDefaults instantiates a new ClientHistoryPage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *ClientHistoryPage) GetItems() []ClientHistoryPageItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ClientHistoryPage) GetItemsOk() (*[]ClientHistoryPageItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ClientHistoryPage) SetItems(v []ClientHistoryPageItemsInner)`

SetItems sets Items field to given value.


### GetTotal

`func (o *ClientHistoryPage) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *ClientHistoryPage) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *ClientHistoryPage) SetTotal(v int32)`

SetTotal sets Total field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


