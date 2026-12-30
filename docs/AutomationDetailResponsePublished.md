# AutomationDetailResponsePublished

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **time.Time** |  |
**Definition** | [**AutomationDetailResponseDraftDefinition**](AutomationDetailResponseDraftDefinition.md) |  |
**Name** | **string** |  |
**Revision** | **int32** |  |

## Methods

### NewAutomationDetailResponsePublished

`func NewAutomationDetailResponsePublished(createdAt time.Time, definition AutomationDetailResponseDraftDefinition, name string, revision int32, ) *AutomationDetailResponsePublished`

NewAutomationDetailResponsePublished instantiates a new AutomationDetailResponsePublished object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDetailResponsePublishedWithDefaults

`func NewAutomationDetailResponsePublishedWithDefaults() *AutomationDetailResponsePublished`

NewAutomationDetailResponsePublishedWithDefaults instantiates a new AutomationDetailResponsePublished object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCreatedAt

`func (o *AutomationDetailResponsePublished) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AutomationDetailResponsePublished) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AutomationDetailResponsePublished) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetDefinition

`func (o *AutomationDetailResponsePublished) GetDefinition() AutomationDetailResponseDraftDefinition`

GetDefinition returns the Definition field if non-nil, zero value otherwise.

### GetDefinitionOk

`func (o *AutomationDetailResponsePublished) GetDefinitionOk() (*AutomationDetailResponseDraftDefinition, bool)`

GetDefinitionOk returns a tuple with the Definition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinition

`func (o *AutomationDetailResponsePublished) SetDefinition(v AutomationDetailResponseDraftDefinition)`

SetDefinition sets Definition field to given value.


### GetName

`func (o *AutomationDetailResponsePublished) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AutomationDetailResponsePublished) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AutomationDetailResponsePublished) SetName(v string)`

SetName sets Name field to given value.


### GetRevision

`func (o *AutomationDetailResponsePublished) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *AutomationDetailResponsePublished) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *AutomationDetailResponsePublished) SetRevision(v int32)`

SetRevision sets Revision field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


