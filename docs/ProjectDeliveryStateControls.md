# ProjectDeliveryStateControls

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Archived** | **bool** |  |
**Cycles** | [**[]ProjectDeliveryStateControlsCyclesInner**](ProjectDeliveryStateControlsCyclesInner.md) |  |
**Name** | **string** |  |

## Methods

### NewProjectDeliveryStateControls

`func NewProjectDeliveryStateControls(archived bool, cycles []ProjectDeliveryStateControlsCyclesInner, name string, ) *ProjectDeliveryStateControls`

NewProjectDeliveryStateControls instantiates a new ProjectDeliveryStateControls object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectDeliveryStateControlsWithDefaults

`func NewProjectDeliveryStateControlsWithDefaults() *ProjectDeliveryStateControls`

NewProjectDeliveryStateControlsWithDefaults instantiates a new ProjectDeliveryStateControls object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetArchived

`func (o *ProjectDeliveryStateControls) GetArchived() bool`

GetArchived returns the Archived field if non-nil, zero value otherwise.

### GetArchivedOk

`func (o *ProjectDeliveryStateControls) GetArchivedOk() (*bool, bool)`

GetArchivedOk returns a tuple with the Archived field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchived

`func (o *ProjectDeliveryStateControls) SetArchived(v bool)`

SetArchived sets Archived field to given value.


### GetCycles

`func (o *ProjectDeliveryStateControls) GetCycles() []ProjectDeliveryStateControlsCyclesInner`

GetCycles returns the Cycles field if non-nil, zero value otherwise.

### GetCyclesOk

`func (o *ProjectDeliveryStateControls) GetCyclesOk() (*[]ProjectDeliveryStateControlsCyclesInner, bool)`

GetCyclesOk returns a tuple with the Cycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycles

`func (o *ProjectDeliveryStateControls) SetCycles(v []ProjectDeliveryStateControlsCyclesInner)`

SetCycles sets Cycles field to given value.


### GetName

`func (o *ProjectDeliveryStateControls) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ProjectDeliveryStateControls) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ProjectDeliveryStateControls) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


