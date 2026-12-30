# ClientActionItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AskedAt** | **string** |  |
**DueAt** | **NullableString** |  |
**Id** | **string** |  |
**Invoice** | Pointer to [**ClientActionItemInvoice**](ClientActionItemInvoice.md) |  | [optional]
**Kind** | **string** |  |
**Plan** | Pointer to [**ClientActionItemPlan**](ClientActionItemPlan.md) |  | [optional]
**ProjectId** | **NullableString** |  |
**ProjectName** | **NullableString** |  |
**Source** | [**ClientActionItemSource**](ClientActionItemSource.md) |  |
**Title** | **string** |  |

## Methods

### NewClientActionItem

`func NewClientActionItem(askedAt string, dueAt NullableString, id string, kind string, projectId NullableString, projectName NullableString, source ClientActionItemSource, title string, ) *ClientActionItem`

NewClientActionItem instantiates a new ClientActionItem object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientActionItemWithDefaults

`func NewClientActionItemWithDefaults() *ClientActionItem`

NewClientActionItemWithDefaults instantiates a new ClientActionItem object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAskedAt

`func (o *ClientActionItem) GetAskedAt() string`

GetAskedAt returns the AskedAt field if non-nil, zero value otherwise.

### GetAskedAtOk

`func (o *ClientActionItem) GetAskedAtOk() (*string, bool)`

GetAskedAtOk returns a tuple with the AskedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAskedAt

`func (o *ClientActionItem) SetAskedAt(v string)`

SetAskedAt sets AskedAt field to given value.


### GetDueAt

`func (o *ClientActionItem) GetDueAt() string`

GetDueAt returns the DueAt field if non-nil, zero value otherwise.

### GetDueAtOk

`func (o *ClientActionItem) GetDueAtOk() (*string, bool)`

GetDueAtOk returns a tuple with the DueAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDueAt

`func (o *ClientActionItem) SetDueAt(v string)`

SetDueAt sets DueAt field to given value.


### SetDueAtNil

`func (o *ClientActionItem) SetDueAtNil(b bool)`

 SetDueAtNil sets the value for DueAt to be an explicit nil

### UnsetDueAt
`func (o *ClientActionItem) UnsetDueAt()`

UnsetDueAt ensures that no value is present for DueAt, not even an explicit nil
### GetId

`func (o *ClientActionItem) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClientActionItem) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClientActionItem) SetId(v string)`

SetId sets Id field to given value.


### GetInvoice

`func (o *ClientActionItem) GetInvoice() ClientActionItemInvoice`

GetInvoice returns the Invoice field if non-nil, zero value otherwise.

### GetInvoiceOk

`func (o *ClientActionItem) GetInvoiceOk() (*ClientActionItemInvoice, bool)`

GetInvoiceOk returns a tuple with the Invoice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvoice

`func (o *ClientActionItem) SetInvoice(v ClientActionItemInvoice)`

SetInvoice sets Invoice field to given value.

### HasInvoice

`func (o *ClientActionItem) HasInvoice() bool`

HasInvoice returns a boolean if a field has been set.

### GetKind

`func (o *ClientActionItem) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ClientActionItem) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ClientActionItem) SetKind(v string)`

SetKind sets Kind field to given value.


### GetPlan

`func (o *ClientActionItem) GetPlan() ClientActionItemPlan`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *ClientActionItem) GetPlanOk() (*ClientActionItemPlan, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *ClientActionItem) SetPlan(v ClientActionItemPlan)`

SetPlan sets Plan field to given value.

### HasPlan

`func (o *ClientActionItem) HasPlan() bool`

HasPlan returns a boolean if a field has been set.

### GetProjectId

`func (o *ClientActionItem) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClientActionItem) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClientActionItem) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *ClientActionItem) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *ClientActionItem) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetProjectName

`func (o *ClientActionItem) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *ClientActionItem) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *ClientActionItem) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### SetProjectNameNil

`func (o *ClientActionItem) SetProjectNameNil(b bool)`

 SetProjectNameNil sets the value for ProjectName to be an explicit nil

### UnsetProjectName
`func (o *ClientActionItem) UnsetProjectName()`

UnsetProjectName ensures that no value is present for ProjectName, not even an explicit nil
### GetSource

`func (o *ClientActionItem) GetSource() ClientActionItemSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ClientActionItem) GetSourceOk() (*ClientActionItemSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ClientActionItem) SetSource(v ClientActionItemSource)`

SetSource sets Source field to given value.


### GetTitle

`func (o *ClientActionItem) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ClientActionItem) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ClientActionItem) SetTitle(v string)`

SetTitle sets Title field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


