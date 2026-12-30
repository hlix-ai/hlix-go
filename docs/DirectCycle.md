# DirectCycle

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterId** | Pointer to **string** | The cluster this work runs under: a &#x60;clusterId&#x60; of the project&#39;s clusters that delivers cycles. Without it hlix picks one. | [optional]
**Description** | **string** |  |
**ProjectId** | **string** |  |
**Title** | **string** |  |

## Methods

### NewDirectCycle

`func NewDirectCycle(description string, projectId string, title string, ) *DirectCycle`

NewDirectCycle instantiates a new DirectCycle object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewDirectCycleWithDefaults

`func NewDirectCycleWithDefaults() *DirectCycle`

NewDirectCycleWithDefaults instantiates a new DirectCycle object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetClusterId

`func (o *DirectCycle) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *DirectCycle) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *DirectCycle) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.

### HasClusterId

`func (o *DirectCycle) HasClusterId() bool`

HasClusterId returns a boolean if a field has been set.

### GetDescription

`func (o *DirectCycle) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *DirectCycle) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *DirectCycle) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetProjectId

`func (o *DirectCycle) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *DirectCycle) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *DirectCycle) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetTitle

`func (o *DirectCycle) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *DirectCycle) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *DirectCycle) SetTitle(v string)`

SetTitle sets Title field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


