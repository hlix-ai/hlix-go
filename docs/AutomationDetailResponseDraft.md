# AutomationDetailResponseDraft

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **time.Time** |  |
**Definition** | [**AutomationDetailResponseDraftDefinition**](AutomationDetailResponseDraftDefinition.md) |  |
**Name** | **string** |  |
**Revision** | **int32** |  |

## Methods

### NewAutomationDetailResponseDraft

`func NewAutomationDetailResponseDraft(createdAt time.Time, definition AutomationDetailResponseDraftDefinition, name string, revision int32, ) *AutomationDetailResponseDraft`

NewAutomationDetailResponseDraft instantiates a new AutomationDetailResponseDraft object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDetailResponseDraftWithDefaults

`func NewAutomationDetailResponseDraftWithDefaults() *AutomationDetailResponseDraft`

NewAutomationDetailResponseDraftWithDefaults instantiates a new AutomationDetailResponseDraft object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCreatedAt

`func (o *AutomationDetailResponseDraft) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AutomationDetailResponseDraft) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AutomationDetailResponseDraft) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetDefinition

`func (o *AutomationDetailResponseDraft) GetDefinition() AutomationDetailResponseDraftDefinition`

GetDefinition returns the Definition field if non-nil, zero value otherwise.

### GetDefinitionOk

`func (o *AutomationDetailResponseDraft) GetDefinitionOk() (*AutomationDetailResponseDraftDefinition, bool)`

GetDefinitionOk returns a tuple with the Definition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinition

`func (o *AutomationDetailResponseDraft) SetDefinition(v AutomationDetailResponseDraftDefinition)`

SetDefinition sets Definition field to given value.


### GetName

`func (o *AutomationDetailResponseDraft) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AutomationDetailResponseDraft) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AutomationDetailResponseDraft) SetName(v string)`

SetName sets Name field to given value.


### GetRevision

`func (o *AutomationDetailResponseDraft) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *AutomationDetailResponseDraft) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *AutomationDetailResponseDraft) SetRevision(v int32)`

SetRevision sets Revision field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


