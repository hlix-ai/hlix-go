# SecretEntriesNoticesInner

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [SecretEntriesNoticesInnerOneOf](SecretEntriesNoticesInnerOneOf.md) | `code`, `configLabel`, `since` |
| [SecretEntriesNoticesInnerOneOf1](SecretEntriesNoticesInnerOneOf1.md) | `code`, `source` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `SecretEntriesNoticesInnerOneOf` | `*SecretEntriesNoticesInnerOneOf` |
| `SecretEntriesNoticesInnerOneOf1` | `*SecretEntriesNoticesInnerOneOf1` |

## Methods

### SecretEntriesNoticesInnerOneOfAsSecretEntriesNoticesInner

`func SecretEntriesNoticesInnerOneOfAsSecretEntriesNoticesInner(v *SecretEntriesNoticesInnerOneOf) SecretEntriesNoticesInner`

### SecretEntriesNoticesInnerOneOf1AsSecretEntriesNoticesInner

`func SecretEntriesNoticesInnerOneOf1AsSecretEntriesNoticesInner(v *SecretEntriesNoticesInnerOneOf1) SecretEntriesNoticesInner`

### UnmarshalJSON

`func (dst *SecretEntriesNoticesInner) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src SecretEntriesNoticesInner) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *SecretEntriesNoticesInner) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj SecretEntriesNoticesInner) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


