# PartnerAppRequestProgressDeliveryPartsInner

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [PartnerAppRequestProgressDeliveryPartsInnerOneOf](PartnerAppRequestProgressDeliveryPartsInnerOneOf.md) | `format`, `kind`, `text` |
| [PartnerAppRequestProgressDeliveryPartsInnerOneOf1](PartnerAppRequestProgressDeliveryPartsInnerOneOf1.md) | `kind`, `value` |
| [PartnerAppRequestProgressDeliveryPartsInnerOneOf2](PartnerAppRequestProgressDeliveryPartsInnerOneOf2.md) | `kind`, `url` |
| [PartnerAppRequestProgressDeliveryPartsInnerOneOf3](PartnerAppRequestProgressDeliveryPartsInnerOneOf3.md) | `bytes`, `fileId`, `kind`, `mediaType`, `name`, `sha256`, `url` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `PartnerAppRequestProgressDeliveryPartsInnerOneOf` | `*PartnerAppRequestProgressDeliveryPartsInnerOneOf` |
| `PartnerAppRequestProgressDeliveryPartsInnerOneOf1` | `*PartnerAppRequestProgressDeliveryPartsInnerOneOf1` |
| `PartnerAppRequestProgressDeliveryPartsInnerOneOf2` | `*PartnerAppRequestProgressDeliveryPartsInnerOneOf2` |
| `PartnerAppRequestProgressDeliveryPartsInnerOneOf3` | `*PartnerAppRequestProgressDeliveryPartsInnerOneOf3` |

## Methods

### PartnerAppRequestProgressDeliveryPartsInnerOneOfAsPartnerAppRequestProgressDeliveryPartsInner

`func PartnerAppRequestProgressDeliveryPartsInnerOneOfAsPartnerAppRequestProgressDeliveryPartsInner(v *PartnerAppRequestProgressDeliveryPartsInnerOneOf) PartnerAppRequestProgressDeliveryPartsInner`

### PartnerAppRequestProgressDeliveryPartsInnerOneOf1AsPartnerAppRequestProgressDeliveryPartsInner

`func PartnerAppRequestProgressDeliveryPartsInnerOneOf1AsPartnerAppRequestProgressDeliveryPartsInner(v *PartnerAppRequestProgressDeliveryPartsInnerOneOf1) PartnerAppRequestProgressDeliveryPartsInner`

### PartnerAppRequestProgressDeliveryPartsInnerOneOf2AsPartnerAppRequestProgressDeliveryPartsInner

`func PartnerAppRequestProgressDeliveryPartsInnerOneOf2AsPartnerAppRequestProgressDeliveryPartsInner(v *PartnerAppRequestProgressDeliveryPartsInnerOneOf2) PartnerAppRequestProgressDeliveryPartsInner`

### PartnerAppRequestProgressDeliveryPartsInnerOneOf3AsPartnerAppRequestProgressDeliveryPartsInner

`func PartnerAppRequestProgressDeliveryPartsInnerOneOf3AsPartnerAppRequestProgressDeliveryPartsInner(v *PartnerAppRequestProgressDeliveryPartsInnerOneOf3) PartnerAppRequestProgressDeliveryPartsInner`

### UnmarshalJSON

`func (dst *PartnerAppRequestProgressDeliveryPartsInner) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src PartnerAppRequestProgressDeliveryPartsInner) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *PartnerAppRequestProgressDeliveryPartsInner) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj PartnerAppRequestProgressDeliveryPartsInner) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


