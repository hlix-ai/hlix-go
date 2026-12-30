# AutomationDetailResponseAutomation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterId** | **NullableString** |  |
**CreatedAt** | **time.Time** |  |
**DraftRevision** | **int32** |  |
**Enabled** | **bool** |  |
**Id** | **string** |  |
**Name** | **string** |  |
**ProjectId** | **string** |  |
**PublishedRevision** | **NullableInt32** |  |
**Source** | **string** |  |
**TriggerKey** | **NullableString** |  |
**UpdatedAt** | **time.Time** |  |

## Methods

### NewAutomationDetailResponseAutomation

`func NewAutomationDetailResponseAutomation(clusterId NullableString, createdAt time.Time, draftRevision int32, enabled bool, id string, name string, projectId string, publishedRevision NullableInt32, source string, triggerKey NullableString, updatedAt time.Time, ) *AutomationDetailResponseAutomation`

NewAutomationDetailResponseAutomation instantiates a new AutomationDetailResponseAutomation object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDetailResponseAutomationWithDefaults

`func NewAutomationDetailResponseAutomationWithDefaults() *AutomationDetailResponseAutomation`

NewAutomationDetailResponseAutomationWithDefaults instantiates a new AutomationDetailResponseAutomation object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetClusterId

`func (o *AutomationDetailResponseAutomation) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *AutomationDetailResponseAutomation) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *AutomationDetailResponseAutomation) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### SetClusterIdNil

`func (o *AutomationDetailResponseAutomation) SetClusterIdNil(b bool)`

 SetClusterIdNil sets the value for ClusterId to be an explicit nil

### UnsetClusterId
`func (o *AutomationDetailResponseAutomation) UnsetClusterId()`

UnsetClusterId ensures that no value is present for ClusterId, not even an explicit nil
### GetCreatedAt

`func (o *AutomationDetailResponseAutomation) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AutomationDetailResponseAutomation) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AutomationDetailResponseAutomation) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetDraftRevision

`func (o *AutomationDetailResponseAutomation) GetDraftRevision() int32`

GetDraftRevision returns the DraftRevision field if non-nil, zero value otherwise.

### GetDraftRevisionOk

`func (o *AutomationDetailResponseAutomation) GetDraftRevisionOk() (*int32, bool)`

GetDraftRevisionOk returns a tuple with the DraftRevision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraftRevision

`func (o *AutomationDetailResponseAutomation) SetDraftRevision(v int32)`

SetDraftRevision sets DraftRevision field to given value.


### GetEnabled

`func (o *AutomationDetailResponseAutomation) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AutomationDetailResponseAutomation) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AutomationDetailResponseAutomation) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetId

`func (o *AutomationDetailResponseAutomation) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutomationDetailResponseAutomation) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutomationDetailResponseAutomation) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *AutomationDetailResponseAutomation) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AutomationDetailResponseAutomation) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AutomationDetailResponseAutomation) SetName(v string)`

SetName sets Name field to given value.


### GetProjectId

`func (o *AutomationDetailResponseAutomation) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *AutomationDetailResponseAutomation) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *AutomationDetailResponseAutomation) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetPublishedRevision

`func (o *AutomationDetailResponseAutomation) GetPublishedRevision() int32`

GetPublishedRevision returns the PublishedRevision field if non-nil, zero value otherwise.

### GetPublishedRevisionOk

`func (o *AutomationDetailResponseAutomation) GetPublishedRevisionOk() (*int32, bool)`

GetPublishedRevisionOk returns a tuple with the PublishedRevision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedRevision

`func (o *AutomationDetailResponseAutomation) SetPublishedRevision(v int32)`

SetPublishedRevision sets PublishedRevision field to given value.


### SetPublishedRevisionNil

`func (o *AutomationDetailResponseAutomation) SetPublishedRevisionNil(b bool)`

 SetPublishedRevisionNil sets the value for PublishedRevision to be an explicit nil

### UnsetPublishedRevision
`func (o *AutomationDetailResponseAutomation) UnsetPublishedRevision()`

UnsetPublishedRevision ensures that no value is present for PublishedRevision, not even an explicit nil
### GetSource

`func (o *AutomationDetailResponseAutomation) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *AutomationDetailResponseAutomation) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *AutomationDetailResponseAutomation) SetSource(v string)`

SetSource sets Source field to given value.


### GetTriggerKey

`func (o *AutomationDetailResponseAutomation) GetTriggerKey() string`

GetTriggerKey returns the TriggerKey field if non-nil, zero value otherwise.

### GetTriggerKeyOk

`func (o *AutomationDetailResponseAutomation) GetTriggerKeyOk() (*string, bool)`

GetTriggerKeyOk returns a tuple with the TriggerKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggerKey

`func (o *AutomationDetailResponseAutomation) SetTriggerKey(v string)`

SetTriggerKey sets TriggerKey field to given value.


### SetTriggerKeyNil

`func (o *AutomationDetailResponseAutomation) SetTriggerKeyNil(b bool)`

 SetTriggerKeyNil sets the value for TriggerKey to be an explicit nil

### UnsetTriggerKey
`func (o *AutomationDetailResponseAutomation) UnsetTriggerKey()`

UnsetTriggerKey ensures that no value is present for TriggerKey, not even an explicit nil
### GetUpdatedAt

`func (o *AutomationDetailResponseAutomation) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *AutomationDetailResponseAutomation) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *AutomationDetailResponseAutomation) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


