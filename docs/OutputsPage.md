# OutputsPage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Groups** | [**[]OutputsPageGroupsInner**](OutputsPageGroupsInner.md) |  |
**KindCounts** | **map[string]int32** | Requests per kind under every filter but the kind; first page only. |
**NextCursor** | **NullableString** |  |
**Running** | [**[]OutputsPageRunningInner**](OutputsPageRunningInner.md) | Videos still being made; only the first page names them. |
**Total** | **int32** | Requests matching the filters, not only this page. |

## Methods

### NewOutputsPage

`func NewOutputsPage(groups []OutputsPageGroupsInner, kindCounts map[string]int32, nextCursor NullableString, running []OutputsPageRunningInner, total int32, ) *OutputsPage`

NewOutputsPage instantiates a new OutputsPage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOutputsPageWithDefaults

`func NewOutputsPageWithDefaults() *OutputsPage`

NewOutputsPageWithDefaults instantiates a new OutputsPage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetGroups

`func (o *OutputsPage) GetGroups() []OutputsPageGroupsInner`

GetGroups returns the Groups field if non-nil, zero value otherwise.

### GetGroupsOk

`func (o *OutputsPage) GetGroupsOk() (*[]OutputsPageGroupsInner, bool)`

GetGroupsOk returns a tuple with the Groups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroups

`func (o *OutputsPage) SetGroups(v []OutputsPageGroupsInner)`

SetGroups sets Groups field to given value.


### GetKindCounts

`func (o *OutputsPage) GetKindCounts() map[string]int32`

GetKindCounts returns the KindCounts field if non-nil, zero value otherwise.

### GetKindCountsOk

`func (o *OutputsPage) GetKindCountsOk() (*map[string]int32, bool)`

GetKindCountsOk returns a tuple with the KindCounts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKindCounts

`func (o *OutputsPage) SetKindCounts(v map[string]int32)`

SetKindCounts sets KindCounts field to given value.


### GetNextCursor

`func (o *OutputsPage) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *OutputsPage) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *OutputsPage) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *OutputsPage) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *OutputsPage) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil
### GetRunning

`func (o *OutputsPage) GetRunning() []OutputsPageRunningInner`

GetRunning returns the Running field if non-nil, zero value otherwise.

### GetRunningOk

`func (o *OutputsPage) GetRunningOk() (*[]OutputsPageRunningInner, bool)`

GetRunningOk returns a tuple with the Running field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunning

`func (o *OutputsPage) SetRunning(v []OutputsPageRunningInner)`

SetRunning sets Running field to given value.


### GetTotal

`func (o *OutputsPage) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *OutputsPage) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *OutputsPage) SetTotal(v int32)`

SetTotal sets Total field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


