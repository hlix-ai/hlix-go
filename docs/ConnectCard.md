# ConnectCard

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ConnectCardOneOf](ConnectCardOneOf.md) | `action`, `chatId`, `serverId` |
| [ConnectCardOneOf1](ConnectCardOneOf1.md) | `action`, `chatId`, `serverId` |
| [ConnectCardOneOf2](ConnectCardOneOf2.md) | `action`, `chatId`, `name` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ConnectCardOneOf` | `*ConnectCardOneOf` |
| `ConnectCardOneOf1` | `*ConnectCardOneOf1` |
| `ConnectCardOneOf2` | `*ConnectCardOneOf2` |

## Methods

### ConnectCardOneOfAsConnectCard

`func ConnectCardOneOfAsConnectCard(v *ConnectCardOneOf) ConnectCard`

### ConnectCardOneOf1AsConnectCard

`func ConnectCardOneOf1AsConnectCard(v *ConnectCardOneOf1) ConnectCard`

### ConnectCardOneOf2AsConnectCard

`func ConnectCardOneOf2AsConnectCard(v *ConnectCardOneOf2) ConnectCard`

### UnmarshalJSON

`func (dst *ConnectCard) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ConnectCard) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *ConnectCard) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj ConnectCard) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


