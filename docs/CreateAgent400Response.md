# CreateAgent400Response

This model accepts at least one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ValidationError](ValidationError.md) | `code`, `error`, `success` |
| [ApiError](ApiError.md) | `code`, `error` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ApiError` | `*ApiError` |
| `ValidationError` | `*ValidationError` |

## Methods

### UnmarshalJSON

`func (dst *CreateAgent400Response) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src CreateAgent400Response) MarshalJSON() ([]byte, error)`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


