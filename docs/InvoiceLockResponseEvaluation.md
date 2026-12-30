# InvoiceLockResponseEvaluation

This model accepts exactly one of the alternatives below. Required JSON properties apply to the selected alternative.

## Alternatives

| Alternative | Required JSON properties |
| --- | --- |
| [ClientPortalTimeResponseBillingSummaryOneOf](ClientPortalTimeResponseBillingSummaryOneOf.md) | `currency`, `invoiceAmountMicros`, `mode`, `roundedBillableSec` |
| [ClientPortalTimeResponseBillingSummaryOneOf1](ClientPortalTimeResponseBillingSummaryOneOf1.md) | `bankConsumedSec`, `bankRemainingSec`, `bankTotalSec`, `currency`, `mode`, `monthlyCapSec`, `overageAmountMicros`, `overageSec`, `projectedDepletionDays`, `roundedBillableSec` |
| [ClientPortalTimeResponseBillingSummaryOneOf2](ClientPortalTimeResponseBillingSummaryOneOf2.md) | `carryoverAvailableSec`, `currency`, `includedSec`, `mode`, `nextRolloverSec`, `overageAmountMicros`, `overageSec`, `remainingIncludedSec`, `roundedBillableSec` |
| [InvoiceLockResponseEvaluationOneOf](InvoiceLockResponseEvaluationOneOf.md) | `currency`, `effectiveHourlyMicros`, `fixedFeeMicros`, `internalCostMicros`, `internalTrackedSec`, `marginMicros`, `mode` |
| [InvoiceLockResponseEvaluationOneOf1](InvoiceLockResponseEvaluationOneOf1.md) | `currency`, `internalCostMicros`, `mode`, `trackedSec` |

Construct a branch model and assign its pointer field below, or use a wrapping function when one is listed. Use `encoding/json` for JSON serialization.

## Go representation

| Field | Go type |
| --- | --- |
| `ClientPortalTimeResponseBillingSummaryOneOf` | `*ClientPortalTimeResponseBillingSummaryOneOf` |
| `ClientPortalTimeResponseBillingSummaryOneOf1` | `*ClientPortalTimeResponseBillingSummaryOneOf1` |
| `ClientPortalTimeResponseBillingSummaryOneOf2` | `*ClientPortalTimeResponseBillingSummaryOneOf2` |
| `InvoiceLockResponseEvaluationOneOf` | `*InvoiceLockResponseEvaluationOneOf` |
| `InvoiceLockResponseEvaluationOneOf1` | `*InvoiceLockResponseEvaluationOneOf1` |

## Methods

### ClientPortalTimeResponseBillingSummaryOneOfAsInvoiceLockResponseEvaluation

`func ClientPortalTimeResponseBillingSummaryOneOfAsInvoiceLockResponseEvaluation(v *ClientPortalTimeResponseBillingSummaryOneOf) InvoiceLockResponseEvaluation`

### ClientPortalTimeResponseBillingSummaryOneOf1AsInvoiceLockResponseEvaluation

`func ClientPortalTimeResponseBillingSummaryOneOf1AsInvoiceLockResponseEvaluation(v *ClientPortalTimeResponseBillingSummaryOneOf1) InvoiceLockResponseEvaluation`

### ClientPortalTimeResponseBillingSummaryOneOf2AsInvoiceLockResponseEvaluation

`func ClientPortalTimeResponseBillingSummaryOneOf2AsInvoiceLockResponseEvaluation(v *ClientPortalTimeResponseBillingSummaryOneOf2) InvoiceLockResponseEvaluation`

### InvoiceLockResponseEvaluationOneOfAsInvoiceLockResponseEvaluation

`func InvoiceLockResponseEvaluationOneOfAsInvoiceLockResponseEvaluation(v *InvoiceLockResponseEvaluationOneOf) InvoiceLockResponseEvaluation`

### InvoiceLockResponseEvaluationOneOf1AsInvoiceLockResponseEvaluation

`func InvoiceLockResponseEvaluationOneOf1AsInvoiceLockResponseEvaluation(v *InvoiceLockResponseEvaluationOneOf1) InvoiceLockResponseEvaluation`

### UnmarshalJSON

`func (dst *InvoiceLockResponseEvaluation) UnmarshalJSON(data []byte) error`

### MarshalJSON

`func (src InvoiceLockResponseEvaluation) MarshalJSON() ([]byte, error)`

### GetActualInstance

`func (obj *InvoiceLockResponseEvaluation) GetActualInstance() (interface{})`

### GetActualInstanceValue

`func (obj InvoiceLockResponseEvaluation) GetActualInstanceValue() (interface{})`

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


