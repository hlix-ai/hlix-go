# ProjectConnectorProjectList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]ProjectConnectorProjectListItemsInner**](ProjectConnectorProjectListItemsInner.md) |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewProjectConnectorProjectList

`func NewProjectConnectorProjectList(items []ProjectConnectorProjectListItemsInner, nextCursor NullableString, ) *ProjectConnectorProjectList`

NewProjectConnectorProjectList instantiates a new ProjectConnectorProjectList object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectConnectorProjectListWithDefaults

`func NewProjectConnectorProjectListWithDefaults() *ProjectConnectorProjectList`

NewProjectConnectorProjectListWithDefaults instantiates a new ProjectConnectorProjectList object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetItems

`func (o *ProjectConnectorProjectList) GetItems() []ProjectConnectorProjectListItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ProjectConnectorProjectList) GetItemsOk() (*[]ProjectConnectorProjectListItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ProjectConnectorProjectList) SetItems(v []ProjectConnectorProjectListItemsInner)`

SetItems sets Items field to given value.


### GetNextCursor

`func (o *ProjectConnectorProjectList) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ProjectConnectorProjectList) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ProjectConnectorProjectList) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *ProjectConnectorProjectList) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *ProjectConnectorProjectList) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


