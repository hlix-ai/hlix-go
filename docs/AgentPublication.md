# AgentPublication

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Capability** | **string** |  |
**Payment** | Pointer to [**AgentPublicationPayment**](AgentPublicationPayment.md) |  | [optional]
**ProjectId** | **string** |  |
**Service** | **string** |  |

## Methods

### NewAgentPublication

`func NewAgentPublication(capability string, projectId string, service string, ) *AgentPublication`

NewAgentPublication instantiates a new AgentPublication object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAgentPublicationWithDefaults

`func NewAgentPublicationWithDefaults() *AgentPublication`

NewAgentPublicationWithDefaults instantiates a new AgentPublication object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCapability

`func (o *AgentPublication) GetCapability() string`

GetCapability returns the Capability field if non-nil, zero value otherwise.

### GetCapabilityOk

`func (o *AgentPublication) GetCapabilityOk() (*string, bool)`

GetCapabilityOk returns a tuple with the Capability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapability

`func (o *AgentPublication) SetCapability(v string)`

SetCapability sets Capability field to given value.


### GetPayment

`func (o *AgentPublication) GetPayment() AgentPublicationPayment`

GetPayment returns the Payment field if non-nil, zero value otherwise.

### GetPaymentOk

`func (o *AgentPublication) GetPaymentOk() (*AgentPublicationPayment, bool)`

GetPaymentOk returns a tuple with the Payment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayment

`func (o *AgentPublication) SetPayment(v AgentPublicationPayment)`

SetPayment sets Payment field to given value.

### HasPayment

`func (o *AgentPublication) HasPayment() bool`

HasPayment returns a boolean if a field has been set.

### GetProjectId

`func (o *AgentPublication) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *AgentPublication) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *AgentPublication) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetService

`func (o *AgentPublication) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *AgentPublication) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *AgentPublication) SetService(v string)`

SetService sets Service field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


