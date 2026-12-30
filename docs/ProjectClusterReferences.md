# ProjectClusterReferences

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Owned** | **bool** |  |
**Shared** | [**[]ProjectClusterReferencesSharedInner**](ProjectClusterReferencesSharedInner.md) |  |

## Methods

### NewProjectClusterReferences

`func NewProjectClusterReferences(owned bool, shared []ProjectClusterReferencesSharedInner, ) *ProjectClusterReferences`

NewProjectClusterReferences instantiates a new ProjectClusterReferences object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewProjectClusterReferencesWithDefaults

`func NewProjectClusterReferencesWithDefaults() *ProjectClusterReferences`

NewProjectClusterReferencesWithDefaults instantiates a new ProjectClusterReferences object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetOwned

`func (o *ProjectClusterReferences) GetOwned() bool`

GetOwned returns the Owned field if non-nil, zero value otherwise.

### GetOwnedOk

`func (o *ProjectClusterReferences) GetOwnedOk() (*bool, bool)`

GetOwnedOk returns a tuple with the Owned field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwned

`func (o *ProjectClusterReferences) SetOwned(v bool)`

SetOwned sets Owned field to given value.


### GetShared

`func (o *ProjectClusterReferences) GetShared() []ProjectClusterReferencesSharedInner`

GetShared returns the Shared field if non-nil, zero value otherwise.

### GetSharedOk

`func (o *ProjectClusterReferences) GetSharedOk() (*[]ProjectClusterReferencesSharedInner, bool)`

GetSharedOk returns a tuple with the Shared field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShared

`func (o *ProjectClusterReferences) SetShared(v []ProjectClusterReferencesSharedInner)`

SetShared sets Shared field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


