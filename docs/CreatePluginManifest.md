# CreatePluginManifest

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [CreatePluginManifestOneOf](CreatePluginManifestOneOf.md) | `description`, `id`, `inputs`, `mcpServers`, `name`, `schemaVersion`, `skills`, `version` |
| [CreatePluginManifestOneOf1](CreatePluginManifestOneOf1.md) | `capabilities`, `description`, `executionTier`, `id`, `inputs`, `mcpServers`, `name`, `schemaVersion`, `skills`, `version` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `CreatePluginManifestOneOf` | `*CreatePluginManifestOneOf` |
| `CreatePluginManifestOneOf1` | `*CreatePluginManifestOneOf1` |

## Methods

### CreatePluginManifestOneOfAsCreatePluginManifest

`func CreatePluginManifestOneOfAsCreatePluginManifest(v *CreatePluginManifestOneOf) CreatePluginManifest`

### CreatePluginManifestOneOf1AsCreatePluginManifest

`func CreatePluginManifestOneOf1AsCreatePluginManifest(v *CreatePluginManifestOneOf1) CreatePluginManifest`

### UnmarshalJSON

`func (dst *CreatePluginManifest) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src CreatePluginManifest) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *CreatePluginManifest) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj CreatePluginManifest) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


