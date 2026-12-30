# ClockifyConnectionResponseSettingsSendTiming

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ClockifyConnectionResponseSettingsSendTimingOneOf](ClockifyConnectionResponseSettingsSendTimingOneOf.md) | `mode` |
| [ClockifyConnectionResponseSettingsSendTimingOneOf1](ClockifyConnectionResponseSettingsSendTimingOneOf1.md) | `mode` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ClockifyConnectionResponseSettingsSendTimingOneOf` | `*ClockifyConnectionResponseSettingsSendTimingOneOf` |
| `ClockifyConnectionResponseSettingsSendTimingOneOf1` | `*ClockifyConnectionResponseSettingsSendTimingOneOf1` |

## Methods

### ClockifyConnectionResponseSettingsSendTimingOneOfAsClockifyConnectionResponseSettingsSendTiming

`func ClockifyConnectionResponseSettingsSendTimingOneOfAsClockifyConnectionResponseSettingsSendTiming(v *ClockifyConnectionResponseSettingsSendTimingOneOf) ClockifyConnectionResponseSettingsSendTiming`

### ClockifyConnectionResponseSettingsSendTimingOneOf1AsClockifyConnectionResponseSettingsSendTiming

`func ClockifyConnectionResponseSettingsSendTimingOneOf1AsClockifyConnectionResponseSettingsSendTiming(v *ClockifyConnectionResponseSettingsSendTimingOneOf1) ClockifyConnectionResponseSettingsSendTiming`

### UnmarshalJSON

`func (dst *ClockifyConnectionResponseSettingsSendTiming) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ClockifyConnectionResponseSettingsSendTiming) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *ClockifyConnectionResponseSettingsSendTiming) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj ClockifyConnectionResponseSettingsSendTiming) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


