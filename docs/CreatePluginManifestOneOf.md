# CreatePluginManifestOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** |  |
**Id** | **string** |  |
**Inputs** | [**[]CreatePluginManifestOneOfInputsInner**](CreatePluginManifestOneOfInputsInner.md) |  |
**McpServers** | [**[]CreatePluginManifestOneOfMcpServersInner**](CreatePluginManifestOneOfMcpServersInner.md) |  |
**Name** | **string** |  |
**SchemaVersion** | **float32** |  |
**Setup** | Pointer to **string** |  | [optional]
**Skills** | [**[]CreatePluginManifestOneOfSkillsInner**](CreatePluginManifestOneOfSkillsInner.md) |  |
**Source** | Pointer to [**CreatePluginManifestOneOfSource**](CreatePluginManifestOneOfSource.md) |  | [optional]
**Version** | **string** |  |

## Methods

### NewCreatePluginManifestOneOf

`func NewCreatePluginManifestOneOf(description string, id string, inputs []CreatePluginManifestOneOfInputsInner, mcpServers []CreatePluginManifestOneOfMcpServersInner, name string, schemaVersion float32, skills []CreatePluginManifestOneOfSkillsInner, version string, ) *CreatePluginManifestOneOf`

NewCreatePluginManifestOneOf instantiates a new CreatePluginManifestOneOf object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCreatePluginManifestOneOfWithDefaults

`func NewCreatePluginManifestOneOfWithDefaults() *CreatePluginManifestOneOf`

NewCreatePluginManifestOneOfWithDefaults instantiates a new CreatePluginManifestOneOf object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDescription

`func (o *CreatePluginManifestOneOf) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreatePluginManifestOneOf) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreatePluginManifestOneOf) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetId

`func (o *CreatePluginManifestOneOf) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreatePluginManifestOneOf) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreatePluginManifestOneOf) SetId(v string)`

SetId sets Id field to given value.


### GetInputs

`func (o *CreatePluginManifestOneOf) GetInputs() []CreatePluginManifestOneOfInputsInner`

GetInputs returns the Inputs field if non-nil, zero value otherwise.

### GetInputsOk

`func (o *CreatePluginManifestOneOf) GetInputsOk() (*[]CreatePluginManifestOneOfInputsInner, bool)`

GetInputsOk returns a tuple with the Inputs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputs

`func (o *CreatePluginManifestOneOf) SetInputs(v []CreatePluginManifestOneOfInputsInner)`

SetInputs sets Inputs field to given value.


### GetMcpServers

`func (o *CreatePluginManifestOneOf) GetMcpServers() []CreatePluginManifestOneOfMcpServersInner`

GetMcpServers returns the McpServers field if non-nil, zero value otherwise.

### GetMcpServersOk

`func (o *CreatePluginManifestOneOf) GetMcpServersOk() (*[]CreatePluginManifestOneOfMcpServersInner, bool)`

GetMcpServersOk returns a tuple with the McpServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMcpServers

`func (o *CreatePluginManifestOneOf) SetMcpServers(v []CreatePluginManifestOneOfMcpServersInner)`

SetMcpServers sets McpServers field to given value.


### GetName

`func (o *CreatePluginManifestOneOf) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreatePluginManifestOneOf) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreatePluginManifestOneOf) SetName(v string)`

SetName sets Name field to given value.


### GetSchemaVersion

`func (o *CreatePluginManifestOneOf) GetSchemaVersion() float32`

GetSchemaVersion returns the SchemaVersion field if non-nil, zero value otherwise.

### GetSchemaVersionOk

`func (o *CreatePluginManifestOneOf) GetSchemaVersionOk() (*float32, bool)`

GetSchemaVersionOk returns a tuple with the SchemaVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchemaVersion

`func (o *CreatePluginManifestOneOf) SetSchemaVersion(v float32)`

SetSchemaVersion sets SchemaVersion field to given value.


### GetSetup

`func (o *CreatePluginManifestOneOf) GetSetup() string`

GetSetup returns the Setup field if non-nil, zero value otherwise.

### GetSetupOk

`func (o *CreatePluginManifestOneOf) GetSetupOk() (*string, bool)`

GetSetupOk returns a tuple with the Setup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetup

`func (o *CreatePluginManifestOneOf) SetSetup(v string)`

SetSetup sets Setup field to given value.

### HasSetup

`func (o *CreatePluginManifestOneOf) HasSetup() bool`

HasSetup returns a boolean if a field has been set.

### GetSkills

`func (o *CreatePluginManifestOneOf) GetSkills() []CreatePluginManifestOneOfSkillsInner`

GetSkills returns the Skills field if non-nil, zero value otherwise.

### GetSkillsOk

`func (o *CreatePluginManifestOneOf) GetSkillsOk() (*[]CreatePluginManifestOneOfSkillsInner, bool)`

GetSkillsOk returns a tuple with the Skills field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkills

`func (o *CreatePluginManifestOneOf) SetSkills(v []CreatePluginManifestOneOfSkillsInner)`

SetSkills sets Skills field to given value.


### GetSource

`func (o *CreatePluginManifestOneOf) GetSource() CreatePluginManifestOneOfSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *CreatePluginManifestOneOf) GetSourceOk() (*CreatePluginManifestOneOfSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *CreatePluginManifestOneOf) SetSource(v CreatePluginManifestOneOfSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *CreatePluginManifestOneOf) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetVersion

`func (o *CreatePluginManifestOneOf) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *CreatePluginManifestOneOf) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *CreatePluginManifestOneOf) SetVersion(v string)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


