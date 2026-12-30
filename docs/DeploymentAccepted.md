# DeploymentAccepted

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Accepted** | **bool** |  | [default to true]
**Kind** | **string** |  |
**Repo** | [**AdhocPreviewAcceptedRepo**](AdhocPreviewAcceptedRepo.md) |  |
**SelectedBy** | **string** |  |

## Methods

### NewDeploymentAccepted

`func NewDeploymentAccepted(accepted bool, kind string, repo AdhocPreviewAcceptedRepo, selectedBy string, ) *DeploymentAccepted`

NewDeploymentAccepted instantiates a new DeploymentAccepted object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewDeploymentAcceptedWithDefaults

`func NewDeploymentAcceptedWithDefaults() *DeploymentAccepted`

NewDeploymentAcceptedWithDefaults instantiates a new DeploymentAccepted object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAccepted

`func (o *DeploymentAccepted) GetAccepted() bool`

GetAccepted returns the Accepted field if non-nil, zero value otherwise.

### GetAcceptedOk

`func (o *DeploymentAccepted) GetAcceptedOk() (*bool, bool)`

GetAcceptedOk returns a tuple with the Accepted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccepted

`func (o *DeploymentAccepted) SetAccepted(v bool)`

SetAccepted sets Accepted field to given value.


### GetKind

`func (o *DeploymentAccepted) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *DeploymentAccepted) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *DeploymentAccepted) SetKind(v string)`

SetKind sets Kind field to given value.


### GetRepo

`func (o *DeploymentAccepted) GetRepo() AdhocPreviewAcceptedRepo`

GetRepo returns the Repo field if non-nil, zero value otherwise.

### GetRepoOk

`func (o *DeploymentAccepted) GetRepoOk() (*AdhocPreviewAcceptedRepo, bool)`

GetRepoOk returns a tuple with the Repo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepo

`func (o *DeploymentAccepted) SetRepo(v AdhocPreviewAcceptedRepo)`

SetRepo sets Repo field to given value.


### GetSelectedBy

`func (o *DeploymentAccepted) GetSelectedBy() string`

GetSelectedBy returns the SelectedBy field if non-nil, zero value otherwise.

### GetSelectedByOk

`func (o *DeploymentAccepted) GetSelectedByOk() (*string, bool)`

GetSelectedByOk returns a tuple with the SelectedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedBy

`func (o *DeploymentAccepted) SetSelectedBy(v string)`

SetSelectedBy sets SelectedBy field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


