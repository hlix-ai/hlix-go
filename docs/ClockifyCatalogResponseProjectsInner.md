# ClockifyCatalogResponseProjectsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Archived** | **bool** |  |
**Billable** | **bool** |  |
**ClientId** | Pointer to **string** |  | [optional]
**ClientName** | Pointer to **string** |  | [optional]
**Id** | **string** |  |
**Name** | **string** |  |
**Tasks** | [**[]ClockifyCatalogResponseProjectsInnerTasksInner**](ClockifyCatalogResponseProjectsInnerTasksInner.md) |  |

## Methods

### NewClockifyCatalogResponseProjectsInner

`func NewClockifyCatalogResponseProjectsInner(archived bool, billable bool, id string, name string, tasks []ClockifyCatalogResponseProjectsInnerTasksInner, ) *ClockifyCatalogResponseProjectsInner`

NewClockifyCatalogResponseProjectsInner instantiates a new ClockifyCatalogResponseProjectsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClockifyCatalogResponseProjectsInnerWithDefaults

`func NewClockifyCatalogResponseProjectsInnerWithDefaults() *ClockifyCatalogResponseProjectsInner`

NewClockifyCatalogResponseProjectsInnerWithDefaults instantiates a new ClockifyCatalogResponseProjectsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetArchived

`func (o *ClockifyCatalogResponseProjectsInner) GetArchived() bool`

GetArchived returns the Archived field if non-nil, zero value otherwise.

### GetArchivedOk

`func (o *ClockifyCatalogResponseProjectsInner) GetArchivedOk() (*bool, bool)`

GetArchivedOk returns a tuple with the Archived field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchived

`func (o *ClockifyCatalogResponseProjectsInner) SetArchived(v bool)`

SetArchived sets Archived field to given value.


### GetBillable

`func (o *ClockifyCatalogResponseProjectsInner) GetBillable() bool`

GetBillable returns the Billable field if non-nil, zero value otherwise.

### GetBillableOk

`func (o *ClockifyCatalogResponseProjectsInner) GetBillableOk() (*bool, bool)`

GetBillableOk returns a tuple with the Billable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillable

`func (o *ClockifyCatalogResponseProjectsInner) SetBillable(v bool)`

SetBillable sets Billable field to given value.


### GetClientId

`func (o *ClockifyCatalogResponseProjectsInner) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *ClockifyCatalogResponseProjectsInner) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *ClockifyCatalogResponseProjectsInner) SetClientId(v string)`

SetClientId sets ClientId field to given value.

### HasClientId

`func (o *ClockifyCatalogResponseProjectsInner) HasClientId() bool`

HasClientId returns a boolean if a field has been set.

### GetClientName

`func (o *ClockifyCatalogResponseProjectsInner) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *ClockifyCatalogResponseProjectsInner) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *ClockifyCatalogResponseProjectsInner) SetClientName(v string)`

SetClientName sets ClientName field to given value.

### HasClientName

`func (o *ClockifyCatalogResponseProjectsInner) HasClientName() bool`

HasClientName returns a boolean if a field has been set.

### GetId

`func (o *ClockifyCatalogResponseProjectsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClockifyCatalogResponseProjectsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClockifyCatalogResponseProjectsInner) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *ClockifyCatalogResponseProjectsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClockifyCatalogResponseProjectsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClockifyCatalogResponseProjectsInner) SetName(v string)`

SetName sets Name field to given value.


### GetTasks

`func (o *ClockifyCatalogResponseProjectsInner) GetTasks() []ClockifyCatalogResponseProjectsInnerTasksInner`

GetTasks returns the Tasks field if non-nil, zero value otherwise.

### GetTasksOk

`func (o *ClockifyCatalogResponseProjectsInner) GetTasksOk() (*[]ClockifyCatalogResponseProjectsInnerTasksInner, bool)`

GetTasksOk returns a tuple with the Tasks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasks

`func (o *ClockifyCatalogResponseProjectsInner) SetTasks(v []ClockifyCatalogResponseProjectsInnerTasksInner)`

SetTasks sets Tasks field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


