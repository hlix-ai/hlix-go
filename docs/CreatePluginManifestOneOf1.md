# CreatePluginManifestOneOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Schema** | Pointer to **string** |  | [optional]
**ActivationEvents** | Pointer to **[]string** |  | [optional]
**Capabilities** | **[]string** |  |
**Contributes** | Pointer to [**CreatePluginManifestOneOf1Contributes**](CreatePluginManifestOneOf1Contributes.md) |  | [optional]
**Description** | **string** |  |
**Engines** | Pointer to [**CreatePluginManifestOneOf1Engines**](CreatePluginManifestOneOf1Engines.md) |  | [optional]
**Entrypoints** | Pointer to [**CreatePluginManifestOneOf1Entrypoints**](CreatePluginManifestOneOf1Entrypoints.md) |  | [optional]
**ExecutionTier** | **string** |  |
**Files** | Pointer to [**[]CreatePluginManifestOneOf1FilesInner**](CreatePluginManifestOneOf1FilesInner.md) |  | [optional]
**Id** | **string** |  |
**Inputs** | [**[]CreatePluginManifestOneOfInputsInner**](CreatePluginManifestOneOfInputsInner.md) |  |
**McpServers** | [**[]CreatePluginManifestOneOfMcpServersInner**](CreatePluginManifestOneOfMcpServersInner.md) |  |
**Name** | **string** |  |
**SchemaVersion** | **float32** |  |
**Setup** | Pointer to **string** |  | [optional]
**Skills** | [**[]CreatePluginManifestOneOfSkillsInner**](CreatePluginManifestOneOfSkillsInner.md) |  |
**Source** | Pointer to [**CreatePluginManifestOneOfSource**](CreatePluginManifestOneOfSource.md) |  | [optional]
**TrustTier** | Pointer to **string** |  | [optional]
**Version** | **string** |  |

## Methods

### NewCreatePluginManifestOneOf1

`func NewCreatePluginManifestOneOf1(capabilities []string, description string, executionTier string, id string, inputs []CreatePluginManifestOneOfInputsInner, mcpServers []CreatePluginManifestOneOfMcpServersInner, name string, schemaVersion float32, skills []CreatePluginManifestOneOfSkillsInner, version string, ) *CreatePluginManifestOneOf1`

NewCreatePluginManifestOneOf1 instantiates a new CreatePluginManifestOneOf1 object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCreatePluginManifestOneOf1WithDefaults

`func NewCreatePluginManifestOneOf1WithDefaults() *CreatePluginManifestOneOf1`

NewCreatePluginManifestOneOf1WithDefaults instantiates a new CreatePluginManifestOneOf1 object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetSchema

`func (o *CreatePluginManifestOneOf1) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *CreatePluginManifestOneOf1) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *CreatePluginManifestOneOf1) SetSchema(v string)`

SetSchema sets Schema field to given value.

### HasSchema

`func (o *CreatePluginManifestOneOf1) HasSchema() bool`

HasSchema returns a boolean if a field has been set.

### GetActivationEvents

`func (o *CreatePluginManifestOneOf1) GetActivationEvents() []string`

GetActivationEvents returns the ActivationEvents field if non-nil, zero value otherwise.

### GetActivationEventsOk

`func (o *CreatePluginManifestOneOf1) GetActivationEventsOk() (*[]string, bool)`

GetActivationEventsOk returns a tuple with the ActivationEvents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActivationEvents

`func (o *CreatePluginManifestOneOf1) SetActivationEvents(v []string)`

SetActivationEvents sets ActivationEvents field to given value.

### HasActivationEvents

`func (o *CreatePluginManifestOneOf1) HasActivationEvents() bool`

HasActivationEvents returns a boolean if a field has been set.

### GetCapabilities

`func (o *CreatePluginManifestOneOf1) GetCapabilities() []string`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *CreatePluginManifestOneOf1) GetCapabilitiesOk() (*[]string, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *CreatePluginManifestOneOf1) SetCapabilities(v []string)`

SetCapabilities sets Capabilities field to given value.


### GetContributes

`func (o *CreatePluginManifestOneOf1) GetContributes() CreatePluginManifestOneOf1Contributes`

GetContributes returns the Contributes field if non-nil, zero value otherwise.

### GetContributesOk

`func (o *CreatePluginManifestOneOf1) GetContributesOk() (*CreatePluginManifestOneOf1Contributes, bool)`

GetContributesOk returns a tuple with the Contributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContributes

`func (o *CreatePluginManifestOneOf1) SetContributes(v CreatePluginManifestOneOf1Contributes)`

SetContributes sets Contributes field to given value.

### HasContributes

`func (o *CreatePluginManifestOneOf1) HasContributes() bool`

HasContributes returns a boolean if a field has been set.

### GetDescription

`func (o *CreatePluginManifestOneOf1) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreatePluginManifestOneOf1) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreatePluginManifestOneOf1) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetEngines

`func (o *CreatePluginManifestOneOf1) GetEngines() CreatePluginManifestOneOf1Engines`

GetEngines returns the Engines field if non-nil, zero value otherwise.

### GetEnginesOk

`func (o *CreatePluginManifestOneOf1) GetEnginesOk() (*CreatePluginManifestOneOf1Engines, bool)`

GetEnginesOk returns a tuple with the Engines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngines

`func (o *CreatePluginManifestOneOf1) SetEngines(v CreatePluginManifestOneOf1Engines)`

SetEngines sets Engines field to given value.

### HasEngines

`func (o *CreatePluginManifestOneOf1) HasEngines() bool`

HasEngines returns a boolean if a field has been set.

### GetEntrypoints

`func (o *CreatePluginManifestOneOf1) GetEntrypoints() CreatePluginManifestOneOf1Entrypoints`

GetEntrypoints returns the Entrypoints field if non-nil, zero value otherwise.

### GetEntrypointsOk

`func (o *CreatePluginManifestOneOf1) GetEntrypointsOk() (*CreatePluginManifestOneOf1Entrypoints, bool)`

GetEntrypointsOk returns a tuple with the Entrypoints field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntrypoints

`func (o *CreatePluginManifestOneOf1) SetEntrypoints(v CreatePluginManifestOneOf1Entrypoints)`

SetEntrypoints sets Entrypoints field to given value.

### HasEntrypoints

`func (o *CreatePluginManifestOneOf1) HasEntrypoints() bool`

HasEntrypoints returns a boolean if a field has been set.

### GetExecutionTier

`func (o *CreatePluginManifestOneOf1) GetExecutionTier() string`

GetExecutionTier returns the ExecutionTier field if non-nil, zero value otherwise.

### GetExecutionTierOk

`func (o *CreatePluginManifestOneOf1) GetExecutionTierOk() (*string, bool)`

GetExecutionTierOk returns a tuple with the ExecutionTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionTier

`func (o *CreatePluginManifestOneOf1) SetExecutionTier(v string)`

SetExecutionTier sets ExecutionTier field to given value.


### GetFiles

`func (o *CreatePluginManifestOneOf1) GetFiles() []CreatePluginManifestOneOf1FilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *CreatePluginManifestOneOf1) GetFilesOk() (*[]CreatePluginManifestOneOf1FilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *CreatePluginManifestOneOf1) SetFiles(v []CreatePluginManifestOneOf1FilesInner)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *CreatePluginManifestOneOf1) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetId

`func (o *CreatePluginManifestOneOf1) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreatePluginManifestOneOf1) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreatePluginManifestOneOf1) SetId(v string)`

SetId sets Id field to given value.


### GetInputs

`func (o *CreatePluginManifestOneOf1) GetInputs() []CreatePluginManifestOneOfInputsInner`

GetInputs returns the Inputs field if non-nil, zero value otherwise.

### GetInputsOk

`func (o *CreatePluginManifestOneOf1) GetInputsOk() (*[]CreatePluginManifestOneOfInputsInner, bool)`

GetInputsOk returns a tuple with the Inputs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputs

`func (o *CreatePluginManifestOneOf1) SetInputs(v []CreatePluginManifestOneOfInputsInner)`

SetInputs sets Inputs field to given value.


### GetMcpServers

`func (o *CreatePluginManifestOneOf1) GetMcpServers() []CreatePluginManifestOneOfMcpServersInner`

GetMcpServers returns the McpServers field if non-nil, zero value otherwise.

### GetMcpServersOk

`func (o *CreatePluginManifestOneOf1) GetMcpServersOk() (*[]CreatePluginManifestOneOfMcpServersInner, bool)`

GetMcpServersOk returns a tuple with the McpServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMcpServers

`func (o *CreatePluginManifestOneOf1) SetMcpServers(v []CreatePluginManifestOneOfMcpServersInner)`

SetMcpServers sets McpServers field to given value.


### GetName

`func (o *CreatePluginManifestOneOf1) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreatePluginManifestOneOf1) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreatePluginManifestOneOf1) SetName(v string)`

SetName sets Name field to given value.


### GetSchemaVersion

`func (o *CreatePluginManifestOneOf1) GetSchemaVersion() float32`

GetSchemaVersion returns the SchemaVersion field if non-nil, zero value otherwise.

### GetSchemaVersionOk

`func (o *CreatePluginManifestOneOf1) GetSchemaVersionOk() (*float32, bool)`

GetSchemaVersionOk returns a tuple with the SchemaVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchemaVersion

`func (o *CreatePluginManifestOneOf1) SetSchemaVersion(v float32)`

SetSchemaVersion sets SchemaVersion field to given value.


### GetSetup

`func (o *CreatePluginManifestOneOf1) GetSetup() string`

GetSetup returns the Setup field if non-nil, zero value otherwise.

### GetSetupOk

`func (o *CreatePluginManifestOneOf1) GetSetupOk() (*string, bool)`

GetSetupOk returns a tuple with the Setup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetup

`func (o *CreatePluginManifestOneOf1) SetSetup(v string)`

SetSetup sets Setup field to given value.

### HasSetup

`func (o *CreatePluginManifestOneOf1) HasSetup() bool`

HasSetup returns a boolean if a field has been set.

### GetSkills

`func (o *CreatePluginManifestOneOf1) GetSkills() []CreatePluginManifestOneOfSkillsInner`

GetSkills returns the Skills field if non-nil, zero value otherwise.

### GetSkillsOk

`func (o *CreatePluginManifestOneOf1) GetSkillsOk() (*[]CreatePluginManifestOneOfSkillsInner, bool)`

GetSkillsOk returns a tuple with the Skills field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkills

`func (o *CreatePluginManifestOneOf1) SetSkills(v []CreatePluginManifestOneOfSkillsInner)`

SetSkills sets Skills field to given value.


### GetSource

`func (o *CreatePluginManifestOneOf1) GetSource() CreatePluginManifestOneOfSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *CreatePluginManifestOneOf1) GetSourceOk() (*CreatePluginManifestOneOfSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *CreatePluginManifestOneOf1) SetSource(v CreatePluginManifestOneOfSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *CreatePluginManifestOneOf1) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetTrustTier

`func (o *CreatePluginManifestOneOf1) GetTrustTier() string`

GetTrustTier returns the TrustTier field if non-nil, zero value otherwise.

### GetTrustTierOk

`func (o *CreatePluginManifestOneOf1) GetTrustTierOk() (*string, bool)`

GetTrustTierOk returns a tuple with the TrustTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustTier

`func (o *CreatePluginManifestOneOf1) SetTrustTier(v string)`

SetTrustTier sets TrustTier field to given value.

### HasTrustTier

`func (o *CreatePluginManifestOneOf1) HasTrustTier() bool`

HasTrustTier returns a boolean if a field has been set.

### GetVersion

`func (o *CreatePluginManifestOneOf1) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *CreatePluginManifestOneOf1) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *CreatePluginManifestOneOf1) SetVersion(v string)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


