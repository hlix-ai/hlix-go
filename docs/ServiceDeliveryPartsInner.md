# ServiceDeliveryPartsInner

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [PartnerAppRequestProgressDeliveryPartsInnerOneOf](PartnerAppRequestProgressDeliveryPartsInnerOneOf.md) | `format`, `kind`, `text` |
| [PartnerAppRequestProgressDeliveryPartsInnerOneOf1](PartnerAppRequestProgressDeliveryPartsInnerOneOf1.md) | `kind`, `value` |
| [PartnerAppRequestProgressDeliveryPartsInnerOneOf2](PartnerAppRequestProgressDeliveryPartsInnerOneOf2.md) | `kind`, `url` |
| [ServiceDeliveryPartsInnerOneOf](ServiceDeliveryPartsInnerOneOf.md) | `fileId`, `kind` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `PartnerAppRequestProgressDeliveryPartsInnerOneOf` | `*PartnerAppRequestProgressDeliveryPartsInnerOneOf` |
| `PartnerAppRequestProgressDeliveryPartsInnerOneOf1` | `*PartnerAppRequestProgressDeliveryPartsInnerOneOf1` |
| `PartnerAppRequestProgressDeliveryPartsInnerOneOf2` | `*PartnerAppRequestProgressDeliveryPartsInnerOneOf2` |
| `ServiceDeliveryPartsInnerOneOf` | `*ServiceDeliveryPartsInnerOneOf` |

## Methods

### PartnerAppRequestProgressDeliveryPartsInnerOneOfAsServiceDeliveryPartsInner

`func PartnerAppRequestProgressDeliveryPartsInnerOneOfAsServiceDeliveryPartsInner(v *PartnerAppRequestProgressDeliveryPartsInnerOneOf) ServiceDeliveryPartsInner`

### PartnerAppRequestProgressDeliveryPartsInnerOneOf1AsServiceDeliveryPartsInner

`func PartnerAppRequestProgressDeliveryPartsInnerOneOf1AsServiceDeliveryPartsInner(v *PartnerAppRequestProgressDeliveryPartsInnerOneOf1) ServiceDeliveryPartsInner`

### PartnerAppRequestProgressDeliveryPartsInnerOneOf2AsServiceDeliveryPartsInner

`func PartnerAppRequestProgressDeliveryPartsInnerOneOf2AsServiceDeliveryPartsInner(v *PartnerAppRequestProgressDeliveryPartsInnerOneOf2) ServiceDeliveryPartsInner`

### ServiceDeliveryPartsInnerOneOfAsServiceDeliveryPartsInner

`func ServiceDeliveryPartsInnerOneOfAsServiceDeliveryPartsInner(v *ServiceDeliveryPartsInnerOneOf) ServiceDeliveryPartsInner`

### UnmarshalJSON

`func (dst *ServiceDeliveryPartsInner) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ServiceDeliveryPartsInner) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *ServiceDeliveryPartsInner) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj ServiceDeliveryPartsInner) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


