# ManifestV2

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

### NewManifestV2

`func NewManifestV2(capabilities []string, description string, executionTier string, id string, inputs []CreatePluginManifestOneOfInputsInner, mcpServers []CreatePluginManifestOneOfMcpServersInner, name string, schemaVersion float32, skills []CreatePluginManifestOneOfSkillsInner, version string, ) *ManifestV2`

NewManifestV2 instantiates a new ManifestV2 object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewManifestV2WithDefaults

`func NewManifestV2WithDefaults() *ManifestV2`

NewManifestV2WithDefaults instantiates a new ManifestV2 object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetSchema

`func (o *ManifestV2) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *ManifestV2) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *ManifestV2) SetSchema(v string)`

SetSchema sets Schema field to given value.

### HasSchema

`func (o *ManifestV2) HasSchema() bool`

HasSchema returns a boolean if a field has been set.

### GetActivationEvents

`func (o *ManifestV2) GetActivationEvents() []string`

GetActivationEvents returns the ActivationEvents field if non-nil, zero value otherwise.

### GetActivationEventsOk

`func (o *ManifestV2) GetActivationEventsOk() (*[]string, bool)`

GetActivationEventsOk returns a tuple with the ActivationEvents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActivationEvents

`func (o *ManifestV2) SetActivationEvents(v []string)`

SetActivationEvents sets ActivationEvents field to given value.

### HasActivationEvents

`func (o *ManifestV2) HasActivationEvents() bool`

HasActivationEvents returns a boolean if a field has been set.

### GetCapabilities

`func (o *ManifestV2) GetCapabilities() []string`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *ManifestV2) GetCapabilitiesOk() (*[]string, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *ManifestV2) SetCapabilities(v []string)`

SetCapabilities sets Capabilities field to given value.


### GetContributes

`func (o *ManifestV2) GetContributes() CreatePluginManifestOneOf1Contributes`

GetContributes returns the Contributes field if non-nil, zero value otherwise.

### GetContributesOk

`func (o *ManifestV2) GetContributesOk() (*CreatePluginManifestOneOf1Contributes, bool)`

GetContributesOk returns a tuple with the Contributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContributes

`func (o *ManifestV2) SetContributes(v CreatePluginManifestOneOf1Contributes)`

SetContributes sets Contributes field to given value.

### HasContributes

`func (o *ManifestV2) HasContributes() bool`

HasContributes returns a boolean if a field has been set.

### GetDescription

`func (o *ManifestV2) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ManifestV2) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ManifestV2) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetEngines

`func (o *ManifestV2) GetEngines() CreatePluginManifestOneOf1Engines`

GetEngines returns the Engines field if non-nil, zero value otherwise.

### GetEnginesOk

`func (o *ManifestV2) GetEnginesOk() (*CreatePluginManifestOneOf1Engines, bool)`

GetEnginesOk returns a tuple with the Engines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngines

`func (o *ManifestV2) SetEngines(v CreatePluginManifestOneOf1Engines)`

SetEngines sets Engines field to given value.

### HasEngines

`func (o *ManifestV2) HasEngines() bool`

HasEngines returns a boolean if a field has been set.

### GetEntrypoints

`func (o *ManifestV2) GetEntrypoints() CreatePluginManifestOneOf1Entrypoints`

GetEntrypoints returns the Entrypoints field if non-nil, zero value otherwise.

### GetEntrypointsOk

`func (o *ManifestV2) GetEntrypointsOk() (*CreatePluginManifestOneOf1Entrypoints, bool)`

GetEntrypointsOk returns a tuple with the Entrypoints field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntrypoints

`func (o *ManifestV2) SetEntrypoints(v CreatePluginManifestOneOf1Entrypoints)`

SetEntrypoints sets Entrypoints field to given value.

### HasEntrypoints

`func (o *ManifestV2) HasEntrypoints() bool`

HasEntrypoints returns a boolean if a field has been set.

### GetExecutionTier

`func (o *ManifestV2) GetExecutionTier() string`

GetExecutionTier returns the ExecutionTier field if non-nil, zero value otherwise.

### GetExecutionTierOk

`func (o *ManifestV2) GetExecutionTierOk() (*string, bool)`

GetExecutionTierOk returns a tuple with the ExecutionTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionTier

`func (o *ManifestV2) SetExecutionTier(v string)`

SetExecutionTier sets ExecutionTier field to given value.


### GetFiles

`func (o *ManifestV2) GetFiles() []CreatePluginManifestOneOf1FilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *ManifestV2) GetFilesOk() (*[]CreatePluginManifestOneOf1FilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *ManifestV2) SetFiles(v []CreatePluginManifestOneOf1FilesInner)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *ManifestV2) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetId

`func (o *ManifestV2) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ManifestV2) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ManifestV2) SetId(v string)`

SetId sets Id field to given value.


### GetInputs

`func (o *ManifestV2) GetInputs() []CreatePluginManifestOneOfInputsInner`

GetInputs returns the Inputs field if non-nil, zero value otherwise.

### GetInputsOk

`func (o *ManifestV2) GetInputsOk() (*[]CreatePluginManifestOneOfInputsInner, bool)`

GetInputsOk returns a tuple with the Inputs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputs

`func (o *ManifestV2) SetInputs(v []CreatePluginManifestOneOfInputsInner)`

SetInputs sets Inputs field to given value.


### GetMcpServers

`func (o *ManifestV2) GetMcpServers() []CreatePluginManifestOneOfMcpServersInner`

GetMcpServers returns the McpServers field if non-nil, zero value otherwise.

### GetMcpServersOk

`func (o *ManifestV2) GetMcpServersOk() (*[]CreatePluginManifestOneOfMcpServersInner, bool)`

GetMcpServersOk returns a tuple with the McpServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMcpServers

`func (o *ManifestV2) SetMcpServers(v []CreatePluginManifestOneOfMcpServersInner)`

SetMcpServers sets McpServers field to given value.


### GetName

`func (o *ManifestV2) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ManifestV2) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ManifestV2) SetName(v string)`

SetName sets Name field to given value.


### GetSchemaVersion

`func (o *ManifestV2) GetSchemaVersion() float32`

GetSchemaVersion returns the SchemaVersion field if non-nil, zero value otherwise.

### GetSchemaVersionOk

`func (o *ManifestV2) GetSchemaVersionOk() (*float32, bool)`

GetSchemaVersionOk returns a tuple with the SchemaVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchemaVersion

`func (o *ManifestV2) SetSchemaVersion(v float32)`

SetSchemaVersion sets SchemaVersion field to given value.


### GetSetup

`func (o *ManifestV2) GetSetup() string`

GetSetup returns the Setup field if non-nil, zero value otherwise.

### GetSetupOk

`func (o *ManifestV2) GetSetupOk() (*string, bool)`

GetSetupOk returns a tuple with the Setup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetup

`func (o *ManifestV2) SetSetup(v string)`

SetSetup sets Setup field to given value.

### HasSetup

`func (o *ManifestV2) HasSetup() bool`

HasSetup returns a boolean if a field has been set.

### GetSkills

`func (o *ManifestV2) GetSkills() []CreatePluginManifestOneOfSkillsInner`

GetSkills returns the Skills field if non-nil, zero value otherwise.

### GetSkillsOk

`func (o *ManifestV2) GetSkillsOk() (*[]CreatePluginManifestOneOfSkillsInner, bool)`

GetSkillsOk returns a tuple with the Skills field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkills

`func (o *ManifestV2) SetSkills(v []CreatePluginManifestOneOfSkillsInner)`

SetSkills sets Skills field to given value.


### GetSource

`func (o *ManifestV2) GetSource() CreatePluginManifestOneOfSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ManifestV2) GetSourceOk() (*CreatePluginManifestOneOfSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ManifestV2) SetSource(v CreatePluginManifestOneOfSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *ManifestV2) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetTrustTier

`func (o *ManifestV2) GetTrustTier() string`

GetTrustTier returns the TrustTier field if non-nil, zero value otherwise.

### GetTrustTierOk

`func (o *ManifestV2) GetTrustTierOk() (*string, bool)`

GetTrustTierOk returns a tuple with the TrustTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustTier

`func (o *ManifestV2) SetTrustTier(v string)`

SetTrustTier sets TrustTier field to given value.

### HasTrustTier

`func (o *ManifestV2) HasTrustTier() bool`

HasTrustTier returns a boolean if a field has been set.

### GetVersion

`func (o *ManifestV2) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ManifestV2) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ManifestV2) SetVersion(v string)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


