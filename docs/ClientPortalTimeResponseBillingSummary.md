# ClientPortalTimeResponseBillingSummary

This model accepts exactly one of the alternatives below. JSON null is also accepted. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ClientPortalTimeResponseBillingSummaryOneOf](ClientPortalTimeResponseBillingSummaryOneOf.md) | `currency`, `invoiceAmountMicros`, `mode`, `roundedBillableSec` |
| [ClientPortalTimeResponseBillingSummaryOneOf1](ClientPortalTimeResponseBillingSummaryOneOf1.md) | `bankConsumedSec`, `bankRemainingSec`, `bankTotalSec`, `currency`, `mode`, `monthlyCapSec`, `overageAmountMicros`, `overageSec`, `projectedDepletionDays`, `roundedBillableSec` |
| [ClientPortalTimeResponseBillingSummaryOneOf2](ClientPortalTimeResponseBillingSummaryOneOf2.md) | `carryoverAvailableSec`, `currency`, `includedSec`, `mode`, `nextRolloverSec`, `overageAmountMicros`, `overageSec`, `remainingIncludedSec`, `roundedBillableSec` |
| [ClientPortalTimeResponseBillingSummaryOneOf3](ClientPortalTimeResponseBillingSummaryOneOf3.md) | `currency`, `fixedFeeMicros`, `mode` |
| [ClientPortalTimeResponseBillingSummaryOneOf4](ClientPortalTimeResponseBillingSummaryOneOf4.md) | `currency`, `mode` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ClientPortalTimeResponseBillingSummaryOneOf` | `*ClientPortalTimeResponseBillingSummaryOneOf` |
| `ClientPortalTimeResponseBillingSummaryOneOf1` | `*ClientPortalTimeResponseBillingSummaryOneOf1` |
| `ClientPortalTimeResponseBillingSummaryOneOf2` | `*ClientPortalTimeResponseBillingSummaryOneOf2` |
| `ClientPortalTimeResponseBillingSummaryOneOf3` | `*ClientPortalTimeResponseBillingSummaryOneOf3` |
| `ClientPortalTimeResponseBillingSummaryOneOf4` | `*ClientPortalTimeResponseBillingSummaryOneOf4` |

## Methods

### ClientPortalTimeResponseBillingSummaryOneOfAsClientPortalTimeResponseBillingSummary

`func ClientPortalTimeResponseBillingSummaryOneOfAsClientPortalTimeResponseBillingSummary(v *ClientPortalTimeResponseBillingSummaryOneOf) ClientPortalTimeResponseBillingSummary`

### ClientPortalTimeResponseBillingSummaryOneOf1AsClientPortalTimeResponseBillingSummary

`func ClientPortalTimeResponseBillingSummaryOneOf1AsClientPortalTimeResponseBillingSummary(v *ClientPortalTimeResponseBillingSummaryOneOf1) ClientPortalTimeResponseBillingSummary`

### ClientPortalTimeResponseBillingSummaryOneOf2AsClientPortalTimeResponseBillingSummary

`func ClientPortalTimeResponseBillingSummaryOneOf2AsClientPortalTimeResponseBillingSummary(v *ClientPortalTimeResponseBillingSummaryOneOf2) ClientPortalTimeResponseBillingSummary`

### ClientPortalTimeResponseBillingSummaryOneOf3AsClientPortalTimeResponseBillingSummary

`func ClientPortalTimeResponseBillingSummaryOneOf3AsClientPortalTimeResponseBillingSummary(v *ClientPortalTimeResponseBillingSummaryOneOf3) ClientPortalTimeResponseBillingSummary`

### ClientPortalTimeResponseBillingSummaryOneOf4AsClientPortalTimeResponseBillingSummary

`func ClientPortalTimeResponseBillingSummaryOneOf4AsClientPortalTimeResponseBillingSummary(v *ClientPortalTimeResponseBillingSummaryOneOf4) ClientPortalTimeResponseBillingSummary`

### UnmarshalJSON

`func (dst *ClientPortalTimeResponseBillingSummary) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src ClientPortalTimeResponseBillingSummary) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *ClientPortalTimeResponseBillingSummary) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj ClientPortalTimeResponseBillingSummary) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


