# AutomationCapabilityResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Agents** | Pointer to [**[]AutomationCapabilityResponseAgentsInner**](AutomationCapabilityResponseAgentsInner.md) |  | [optional]
**Availability** | [**AutomationCapabilitiesResponseCapabilitiesInnerAvailability**](AutomationCapabilitiesResponseCapabilitiesInnerAvailability.md) |  |
**Connections** | [**[]AutomationCapabilityResponseAgentsInner**](AutomationCapabilityResponseAgentsInner.md) |  |
**Connector** | **string** |  |
**Description** | **string** |  |
**Devices** | Pointer to [**[]AutomationCapabilityResponseDevicesInner**](AutomationCapabilityResponseDevicesInner.md) |  | [optional]
**Example** | Pointer to **interface{}** |  | [optional]
**Id** | **string** |  |
**InputSchema** | **map[string]interface{}** |  |
**Kind** | **string** |  |
**OutputSchema** | **map[string]interface{}** |  |
**RequiresConnection** | Pointer to **bool** |  | [optional]
**SchemaDigest** | Pointer to **string** |  | [optional]
**Targets** | **[]string** |  |
**Title** | **string** |  |
**Version** | **int32** |  |

## Methods

### NewAutomationCapabilityResponse

`func NewAutomationCapabilityResponse(availability AutomationCapabilitiesResponseCapabilitiesInnerAvailability, connections []AutomationCapabilityResponseAgentsInner, connector string, description string, id string, inputSchema map[string]interface{}, kind string, outputSchema map[string]interface{}, targets []string, title string, version int32, ) *AutomationCapabilityResponse`

NewAutomationCapabilityResponse instantiates a new AutomationCapabilityResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationCapabilityResponseWithDefaults

`func NewAutomationCapabilityResponseWithDefaults() *AutomationCapabilityResponse`

NewAutomationCapabilityResponseWithDefaults instantiates a new AutomationCapabilityResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgents

`func (o *AutomationCapabilityResponse) GetAgents() []AutomationCapabilityResponseAgentsInner`

GetAgents returns the Agents field if non-nil, zero value otherwise.

### GetAgentsOk

`func (o *AutomationCapabilityResponse) GetAgentsOk() (*[]AutomationCapabilityResponseAgentsInner, bool)`

GetAgentsOk returns a tuple with the Agents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgents

`func (o *AutomationCapabilityResponse) SetAgents(v []AutomationCapabilityResponseAgentsInner)`

SetAgents sets Agents field to given value.

### HasAgents

`func (o *AutomationCapabilityResponse) HasAgents() bool`

HasAgents returns a boolean if a field has been set.

### GetAvailability

`func (o *AutomationCapabilityResponse) GetAvailability() AutomationCapabilitiesResponseCapabilitiesInnerAvailability`

GetAvailability returns the Availability field if non-nil, zero value otherwise.

### GetAvailabilityOk

`func (o *AutomationCapabilityResponse) GetAvailabilityOk() (*AutomationCapabilitiesResponseCapabilitiesInnerAvailability, bool)`

GetAvailabilityOk returns a tuple with the Availability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailability

`func (o *AutomationCapabilityResponse) SetAvailability(v AutomationCapabilitiesResponseCapabilitiesInnerAvailability)`

SetAvailability sets Availability field to given value.


### GetConnections

`func (o *AutomationCapabilityResponse) GetConnections() []AutomationCapabilityResponseAgentsInner`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *AutomationCapabilityResponse) GetConnectionsOk() (*[]AutomationCapabilityResponseAgentsInner, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *AutomationCapabilityResponse) SetConnections(v []AutomationCapabilityResponseAgentsInner)`

SetConnections sets Connections field to given value.


### GetConnector

`func (o *AutomationCapabilityResponse) GetConnector() string`

GetConnector returns the Connector field if non-nil, zero value otherwise.

### GetConnectorOk

`func (o *AutomationCapabilityResponse) GetConnectorOk() (*string, bool)`

GetConnectorOk returns a tuple with the Connector field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnector

`func (o *AutomationCapabilityResponse) SetConnector(v string)`

SetConnector sets Connector field to given value.


### GetDescription

`func (o *AutomationCapabilityResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AutomationCapabilityResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AutomationCapabilityResponse) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDevices

`func (o *AutomationCapabilityResponse) GetDevices() []AutomationCapabilityResponseDevicesInner`

GetDevices returns the Devices field if non-nil, zero value otherwise.

### GetDevicesOk

`func (o *AutomationCapabilityResponse) GetDevicesOk() (*[]AutomationCapabilityResponseDevicesInner, bool)`

GetDevicesOk returns a tuple with the Devices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevices

`func (o *AutomationCapabilityResponse) SetDevices(v []AutomationCapabilityResponseDevicesInner)`

SetDevices sets Devices field to given value.

### HasDevices

`func (o *AutomationCapabilityResponse) HasDevices() bool`

HasDevices returns a boolean if a field has been set.

### GetExample

`func (o *AutomationCapabilityResponse) GetExample() interface{}`

GetExample returns the Example field if non-nil, zero value otherwise.

### GetExampleOk

`func (o *AutomationCapabilityResponse) GetExampleOk() (*interface{}, bool)`

GetExampleOk returns a tuple with the Example field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExample

`func (o *AutomationCapabilityResponse) SetExample(v interface{})`

SetExample sets Example field to given value.

### HasExample

`func (o *AutomationCapabilityResponse) HasExample() bool`

HasExample returns a boolean if a field has been set.

### SetExampleNil

`func (o *AutomationCapabilityResponse) SetExampleNil(b bool)`

 SetExampleNil sets the value for Example to be an explicit nil

### UnsetExample
`func (o *AutomationCapabilityResponse) UnsetExample()`

UnsetExample ensures that no value is present for Example, not even an explicit nil
### GetId

`func (o *AutomationCapabilityResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutomationCapabilityResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutomationCapabilityResponse) SetId(v string)`

SetId sets Id field to given value.


### GetInputSchema

`func (o *AutomationCapabilityResponse) GetInputSchema() map[string]interface{}`

GetInputSchema returns the InputSchema field if non-nil, zero value otherwise.

### GetInputSchemaOk

`func (o *AutomationCapabilityResponse) GetInputSchemaOk() (*map[string]interface{}, bool)`

GetInputSchemaOk returns a tuple with the InputSchema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputSchema

`func (o *AutomationCapabilityResponse) SetInputSchema(v map[string]interface{})`

SetInputSchema sets InputSchema field to given value.


### GetKind

`func (o *AutomationCapabilityResponse) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AutomationCapabilityResponse) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AutomationCapabilityResponse) SetKind(v string)`

SetKind sets Kind field to given value.


### GetOutputSchema

`func (o *AutomationCapabilityResponse) GetOutputSchema() map[string]interface{}`

GetOutputSchema returns the OutputSchema field if non-nil, zero value otherwise.

### GetOutputSchemaOk

`func (o *AutomationCapabilityResponse) GetOutputSchemaOk() (*map[string]interface{}, bool)`

GetOutputSchemaOk returns a tuple with the OutputSchema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutputSchema

`func (o *AutomationCapabilityResponse) SetOutputSchema(v map[string]interface{})`

SetOutputSchema sets OutputSchema field to given value.


### SetOutputSchemaNil

`func (o *AutomationCapabilityResponse) SetOutputSchemaNil(b bool)`

 SetOutputSchemaNil sets the value for OutputSchema to be an explicit nil

### UnsetOutputSchema
`func (o *AutomationCapabilityResponse) UnsetOutputSchema()`

UnsetOutputSchema ensures that no value is present for OutputSchema, not even an explicit nil
### GetRequiresConnection

`func (o *AutomationCapabilityResponse) GetRequiresConnection() bool`

GetRequiresConnection returns the RequiresConnection field if non-nil, zero value otherwise.

### GetRequiresConnectionOk

`func (o *AutomationCapabilityResponse) GetRequiresConnectionOk() (*bool, bool)`

GetRequiresConnectionOk returns a tuple with the RequiresConnection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequiresConnection

`func (o *AutomationCapabilityResponse) SetRequiresConnection(v bool)`

SetRequiresConnection sets RequiresConnection field to given value.

### HasRequiresConnection

`func (o *AutomationCapabilityResponse) HasRequiresConnection() bool`

HasRequiresConnection returns a boolean if a field has been set.

### GetSchemaDigest

`func (o *AutomationCapabilityResponse) GetSchemaDigest() string`

GetSchemaDigest returns the SchemaDigest field if non-nil, zero value otherwise.

### GetSchemaDigestOk

`func (o *AutomationCapabilityResponse) GetSchemaDigestOk() (*string, bool)`

GetSchemaDigestOk returns a tuple with the SchemaDigest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchemaDigest

`func (o *AutomationCapabilityResponse) SetSchemaDigest(v string)`

SetSchemaDigest sets SchemaDigest field to given value.

### HasSchemaDigest

`func (o *AutomationCapabilityResponse) HasSchemaDigest() bool`

HasSchemaDigest returns a boolean if a field has been set.

### GetTargets

`func (o *AutomationCapabilityResponse) GetTargets() []string`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *AutomationCapabilityResponse) GetTargetsOk() (*[]string, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *AutomationCapabilityResponse) SetTargets(v []string)`

SetTargets sets Targets field to given value.


### GetTitle

`func (o *AutomationCapabilityResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AutomationCapabilityResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AutomationCapabilityResponse) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetVersion

`func (o *AutomationCapabilityResponse) GetVersion() int32`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *AutomationCapabilityResponse) GetVersionOk() (*int32, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *AutomationCapabilityResponse) SetVersion(v int32)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


