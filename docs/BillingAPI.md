# BillingAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AcceptEnterpriseAgreement**](BillingAPI.md#acceptenterpriseagreement) | **Post** /v1/api/billing/agreements/{id}/checkout | Accept the monthly agreement for this workspace
[**ChangeCycleSlots**](BillingAPI.md#changecycleslots) | **Post** /v1/api/billing/cycle-slots | Change the number of extra monthly Cloud cycle slots per project across this workspace
[**ClaimBonusCredit**](BillingAPI.md#claimbonuscredit) | **Post** /v1/api/bonus-credits/{action}/claim | Claim the bonus credit for one action
[**ClaimPromotionOffer**](BillingAPI.md#claimpromotionoffer) | **Post** /v1/api/promotions/claim | Claim an offer for the workspace
[**ClaimWalletCampaign**](BillingAPI.md#claimwalletcampaign) | **Post** /v1/api/billing/wallet-campaigns/{id}/claim | Claim time-limited prepaid credit for this workspace
[**CreateOrgBillingCheckout**](BillingAPI.md#createorgbillingcheckout) | **Post** /v1/api/billing/checkout | Open a hlix billing checkout billed to the workspace
[**CreateOrgBillingPortal**](BillingAPI.md#createorgbillingportal) | **Post** /v1/api/billing/portal | Open the billing portal for the workspace
[**CreateOrgBillingTopUp**](BillingAPI.md#createorgbillingtopup) | **Post** /v1/api/billing/top-up | Open a checkout that buys prepaid credit for the workspace
[**GetCurrentPromotion**](BillingAPI.md#getcurrentpromotion) | **Get** /v1/api/promotions/current | Read the workspace&#39;s current promotion
[**GetEnterpriseAgreement**](BillingAPI.md#getenterpriseagreement) | **Get** /v1/api/billing/agreements/{id} | Review the workspace&#39;s private monthly agreement
[**GetMonthlySpendLimits**](BillingAPI.md#getmonthlyspendlimits) | **Get** /v1/api/usage/monthly-limits | Read Growth and Delivery limits and spending this UTC month
[**GetOrgAutoRecharge**](BillingAPI.md#getorgautorecharge) | **Get** /v1/api/billing/auto-recharge | Read the workspace&#39;s auto recharge
[**GetOrgBilling**](BillingAPI.md#getorgbilling) | **Get** /v1/api/billing | Read the workspace&#39;s plan, credit, meters, orders and entitlement
[**GetOrgBillingTopUp**](BillingAPI.md#getorgbillingtopup) | **Get** /v1/api/billing/top-up | Read what a top-up may be
[**GetOrgBillingTypicalTask**](BillingAPI.md#getorgbillingtypicaltask) | **Get** /v1/api/billing/typical-task | Read the usual cost of one finished task
[**GetOwnPartnerPromotion**](BillingAPI.md#getownpartnerpromotion) | **Get** /v1/api/promotions/partner | Read this partner&#39;s referral counts and reward history
[**GetPartnerPromotionOffer**](BillingAPI.md#getpartnerpromotionoffer) | **Get** /v1/api/promotions/partners/{slug} | Preview a public partner offer
[**GetWalletCampaign**](BillingAPI.md#getwalletcampaign) | **Get** /v1/api/billing/wallet-campaigns/{id} | Review promotional wallet credit and this workspace&#39;s claim status
[**GetWorkspaceUsage**](BillingAPI.md#getworkspaceusage) | **Get** /v1/api/usage | Read workspace usage and entitlement
[**ListBonusCredits**](BillingAPI.md#listbonuscredits) | **Get** /v1/api/bonus-credits | List the bonus credit actions and which are claimed
[**RefreshOrgBilling**](BillingAPI.md#refreshorgbilling) | **Post** /v1/api/billing/refresh | Refresh the workspace billing state after checkout
[**RemoveWorkspaceUsageLimit**](BillingAPI.md#removeworkspaceusagelimit) | **Delete** /v1/api/usage/limit | Clear the workspace usage limit
[**ResolvePromotionOffer**](BillingAPI.md#resolvepromotionoffer) | **Post** /v1/api/promotions/resolve | Preview a private invitation or public partner offer
[**RevokePromotionAnalyticsConsent**](BillingAPI.md#revokepromotionanalyticsconsent) | **Post** /v1/api/promotions/analytics-consent | Withdraw promotion analytics or advertising permission
[**SetDeliveryMonthlyLimit**](BillingAPI.md#setdeliverymonthlylimit) | **Patch** /v1/api/usage/delivery-limit | Set or clear the monthly Delivery spending limit
[**SetOrgAutoRecharge**](BillingAPI.md#setorgautorecharge) | **Put** /v1/api/billing/auto-recharge | Turn auto recharge on or off and set its monthly limit
[**SetWorkspaceUsageLimit**](BillingAPI.md#setworkspaceusagelimit) | **Put** /v1/api/usage/limit | Set the workspace usage limit



## AcceptEnterpriseAgreement

> BillingPortalSession AcceptEnterpriseAgreement(ctx, id).XOrganizationId(xOrganizationId).Execute()

Accept the monthly agreement for this workspace

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	id := "id_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.AcceptEnterpriseAgreement(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.AcceptEnterpriseAgreement``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AcceptEnterpriseAgreement`: BillingPortalSession
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.AcceptEnterpriseAgreement`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiAcceptEnterpriseAgreementRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**BillingPortalSession**](BillingPortalSession.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ChangeCycleSlots

> CycleSlotChangeResult ChangeCycleSlots(ctx).CycleSlotChange(cycleSlotChange).XOrganizationId(xOrganizationId).Execute()

Change the number of extra monthly Cloud cycle slots per project across this workspace

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	var cycleSlotChange openapiclient.CycleSlotChange
	if err := json.Unmarshal([]byte("{\"currentQuantity\":1,\"monthlyUnitCents\":2,\"plan\":\"pro\",\"quantity\":1,\"renewalQuantity\":1}"), &cycleSlotChange); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.ChangeCycleSlots(ctx).CycleSlotChange(cycleSlotChange).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.ChangeCycleSlots``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ChangeCycleSlots`: CycleSlotChangeResult
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.ChangeCycleSlots`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiChangeCycleSlotsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cycleSlotChange** | [**CycleSlotChange**](CycleSlotChange.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**CycleSlotChangeResult**](CycleSlotChangeResult.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ClaimBonusCredit

> BonusClaim ClaimBonusCredit(ctx, action).XOrganizationId(xOrganizationId).Execute()

Claim the bonus credit for one action

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	action := "action_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.ClaimBonusCredit(ctx, action).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.ClaimBonusCredit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClaimBonusCredit`: BonusClaim
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.ClaimBonusCredit`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**action** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiClaimBonusCreditRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**BonusClaim**](BonusClaim.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ClaimPromotionOffer

> PromotionCurrent ClaimPromotionOffer(ctx).PromotionResolveInput(promotionResolveInput).XOrganizationId(xOrganizationId).Execute()

Claim an offer for the workspace

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	var promotionResolveInput openapiclient.PromotionResolveInput
	if err := json.Unmarshal([]byte("{}"), &promotionResolveInput); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.ClaimPromotionOffer(ctx).PromotionResolveInput(promotionResolveInput).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.ClaimPromotionOffer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClaimPromotionOffer`: PromotionCurrent
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.ClaimPromotionOffer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiClaimPromotionOfferRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **promotionResolveInput** | [**PromotionResolveInput**](PromotionResolveInput.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PromotionCurrent**](PromotionCurrent.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ClaimWalletCampaign

> WalletCampaignOffer ClaimWalletCampaign(ctx, id).XOrganizationId(xOrganizationId).Execute()

Claim time-limited prepaid credit for this workspace

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	id := "id_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.ClaimWalletCampaign(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.ClaimWalletCampaign``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClaimWalletCampaign`: WalletCampaignOffer
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.ClaimWalletCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiClaimWalletCampaignRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**WalletCampaignOffer**](WalletCampaignOffer.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateOrgBillingCheckout

> BillingCheckoutSession CreateOrgBillingCheckout(ctx).BillingCheckout(billingCheckout).XOrganizationId(xOrganizationId).Execute()

Open a hlix billing checkout billed to the workspace

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	var billingCheckout openapiclient.BillingCheckout
	if err := json.Unmarshal([]byte("{\"plan\":\"free\"}"), &billingCheckout); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.CreateOrgBillingCheckout(ctx).BillingCheckout(billingCheckout).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.CreateOrgBillingCheckout``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateOrgBillingCheckout`: BillingCheckoutSession
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.CreateOrgBillingCheckout`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateOrgBillingCheckoutRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **billingCheckout** | [**BillingCheckout**](BillingCheckout.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**BillingCheckoutSession**](BillingCheckoutSession.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateOrgBillingPortal

> BillingPortalSession CreateOrgBillingPortal(ctx).XOrganizationId(xOrganizationId).Execute()

Open the billing portal for the workspace

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.CreateOrgBillingPortal(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.CreateOrgBillingPortal``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateOrgBillingPortal`: BillingPortalSession
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.CreateOrgBillingPortal`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateOrgBillingPortalRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**BillingPortalSession**](BillingPortalSession.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateOrgBillingTopUp

> BillingCheckoutSession CreateOrgBillingTopUp(ctx).BillingTopUp(billingTopUp).XOrganizationId(xOrganizationId).Execute()

Open a checkout that buys prepaid credit for the workspace

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	var billingTopUp openapiclient.BillingTopUp
	if err := json.Unmarshal([]byte("{}"), &billingTopUp); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.CreateOrgBillingTopUp(ctx).BillingTopUp(billingTopUp).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.CreateOrgBillingTopUp``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateOrgBillingTopUp`: BillingCheckoutSession
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.CreateOrgBillingTopUp`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateOrgBillingTopUpRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **billingTopUp** | [**BillingTopUp**](BillingTopUp.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**BillingCheckoutSession**](BillingCheckoutSession.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCurrentPromotion

> PromotionCurrent GetCurrentPromotion(ctx).XOrganizationId(xOrganizationId).Execute()

Read the workspace's current promotion

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetCurrentPromotion(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetCurrentPromotion``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCurrentPromotion`: PromotionCurrent
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetCurrentPromotion`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetCurrentPromotionRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PromotionCurrent**](PromotionCurrent.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetEnterpriseAgreement

> EnterpriseAgreementTerms GetEnterpriseAgreement(ctx, id).XOrganizationId(xOrganizationId).Execute()

Review the workspace's private monthly agreement

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	id := "id_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetEnterpriseAgreement(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetEnterpriseAgreement``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetEnterpriseAgreement`: EnterpriseAgreementTerms
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetEnterpriseAgreement`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetEnterpriseAgreementRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**EnterpriseAgreementTerms**](EnterpriseAgreementTerms.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMonthlySpendLimits

> MonthlySpendLimits GetMonthlySpendLimits(ctx).XOrganizationId(xOrganizationId).Execute()

Read Growth and Delivery limits and spending this UTC month

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetMonthlySpendLimits(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetMonthlySpendLimits``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMonthlySpendLimits`: MonthlySpendLimits
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetMonthlySpendLimits`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetMonthlySpendLimitsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**MonthlySpendLimits**](MonthlySpendLimits.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetOrgAutoRecharge

> AutoRecharge GetOrgAutoRecharge(ctx).XOrganizationId(xOrganizationId).Execute()

Read the workspace's auto recharge

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetOrgAutoRecharge(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetOrgAutoRecharge``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetOrgAutoRecharge`: AutoRecharge
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetOrgAutoRecharge`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetOrgAutoRechargeRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutoRecharge**](AutoRecharge.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetOrgBilling

> OrgBillingState GetOrgBilling(ctx).XOrganizationId(xOrganizationId).Execute()

Read the workspace's plan, credit, meters, orders and entitlement

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetOrgBilling(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetOrgBilling``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetOrgBilling`: OrgBillingState
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetOrgBilling`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetOrgBillingRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**OrgBillingState**](OrgBillingState.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetOrgBillingTopUp

> TopUpOffer GetOrgBillingTopUp(ctx).XOrganizationId(xOrganizationId).Execute()

Read what a top-up may be

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetOrgBillingTopUp(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetOrgBillingTopUp``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetOrgBillingTopUp`: TopUpOffer
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetOrgBillingTopUp`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetOrgBillingTopUpRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TopUpOffer**](TopUpOffer.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetOrgBillingTypicalTask

> TypicalTask GetOrgBillingTypicalTask(ctx).XOrganizationId(xOrganizationId).Execute()

Read the usual cost of one finished task

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetOrgBillingTypicalTask(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetOrgBillingTypicalTask``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetOrgBillingTypicalTask`: TypicalTask
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetOrgBillingTypicalTask`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetOrgBillingTypicalTaskRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TypicalTask**](TypicalTask.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetOwnPartnerPromotion

> PromotionPartnerSummary GetOwnPartnerPromotion(ctx).XOrganizationId(xOrganizationId).Execute()

Read this partner's referral counts and reward history

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetOwnPartnerPromotion(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetOwnPartnerPromotion``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetOwnPartnerPromotion`: PromotionPartnerSummary
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetOwnPartnerPromotion`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetOwnPartnerPromotionRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PromotionPartnerSummary**](PromotionPartnerSummary.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerPromotionOffer

> PromotionOffer GetPartnerPromotionOffer(ctx, slug).Execute()

Preview a public partner offer

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	slug := "slug_example" // string |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetPartnerPromotionOffer(ctx, slug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetPartnerPromotionOffer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerPromotionOffer`: PromotionOffer
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetPartnerPromotionOffer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetPartnerPromotionOfferRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PromotionOffer**](PromotionOffer.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWalletCampaign

> WalletCampaignOffer GetWalletCampaign(ctx, id).XOrganizationId(xOrganizationId).Execute()

Review promotional wallet credit and this workspace's claim status

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	id := "id_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetWalletCampaign(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetWalletCampaign``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWalletCampaign`: WalletCampaignOffer
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetWalletCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetWalletCampaignRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**WalletCampaignOffer**](WalletCampaignOffer.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceUsage

> WorkspaceUsage GetWorkspaceUsage(ctx).SinceDays(sinceDays).Period(period).XOrganizationId(xOrganizationId).Execute()

Read workspace usage and entitlement

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	sinceDays := "sinceDays_example" // string | Usage window in days; defaults to 30. (optional)
	period := "period_example" // string | Use `billing` for the wallet’s opening date or the internal plan’s UTC month start. Falls back to the requested day range when credit is unavailable. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.GetWorkspaceUsage(ctx).SinceDays(sinceDays).Period(period).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.GetWorkspaceUsage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceUsage`: WorkspaceUsage
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.GetWorkspaceUsage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetWorkspaceUsageRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sinceDays** | **string** | Usage window in days; defaults to 30. |
 **period** | **string** | Use &#x60;billing&#x60; for the wallet’s opening date or the internal plan’s UTC month start. Falls back to the requested day range when credit is unavailable. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**WorkspaceUsage**](WorkspaceUsage.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListBonusCredits

> BonusActions ListBonusCredits(ctx).XOrganizationId(xOrganizationId).Execute()

List the bonus credit actions and which are claimed

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.ListBonusCredits(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.ListBonusCredits``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListBonusCredits`: BonusActions
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.ListBonusCredits`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListBonusCreditsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**BonusActions**](BonusActions.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RefreshOrgBilling

> BillingRefresh RefreshOrgBilling(ctx).XOrganizationId(xOrganizationId).Execute()

Refresh the workspace billing state after checkout

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.RefreshOrgBilling(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.RefreshOrgBilling``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RefreshOrgBilling`: BillingRefresh
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.RefreshOrgBilling`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiRefreshOrgBillingRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**BillingRefresh**](BillingRefresh.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemoveWorkspaceUsageLimit

> UsageLimitResponse RemoveWorkspaceUsageLimit(ctx).XOrganizationId(xOrganizationId).Execute()

Clear the workspace usage limit

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.RemoveWorkspaceUsageLimit(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.RemoveWorkspaceUsageLimit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemoveWorkspaceUsageLimit`: UsageLimitResponse
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.RemoveWorkspaceUsageLimit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiRemoveWorkspaceUsageLimitRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**UsageLimitResponse**](UsageLimitResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResolvePromotionOffer

> PromotionOffer ResolvePromotionOffer(ctx).PromotionResolveInput(promotionResolveInput).Execute()

Preview a private invitation or public partner offer

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	var promotionResolveInput openapiclient.PromotionResolveInput
	if err := json.Unmarshal([]byte("{}"), &promotionResolveInput); err != nil {
		panic(err)
	}

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.ResolvePromotionOffer(ctx).PromotionResolveInput(promotionResolveInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.ResolvePromotionOffer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ResolvePromotionOffer`: PromotionOffer
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.ResolvePromotionOffer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiResolvePromotionOfferRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **promotionResolveInput** | [**PromotionResolveInput**](PromotionResolveInput.md) |  |

### Return type

[**PromotionOffer**](PromotionOffer.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RevokePromotionAnalyticsConsent

> PromotionConsentRevoked RevokePromotionAnalyticsConsent(ctx).PromotionAnalyticsConsent(promotionAnalyticsConsent).XOrganizationId(xOrganizationId).Execute()

Withdraw promotion analytics or advertising permission

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.Background()
	var promotionAnalyticsConsent openapiclient.PromotionAnalyticsConsent
	if err := json.Unmarshal([]byte("{\"granted\":false}"), &promotionAnalyticsConsent); err != nil {
		panic(err)
	}

	configuration := openapiclient.NewConfiguration()
	configuration.AddDefaultHeader("Cookie", os.Getenv("HLIX_SESSION_COOKIE"))
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.RevokePromotionAnalyticsConsent(ctx).PromotionAnalyticsConsent(promotionAnalyticsConsent).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.RevokePromotionAnalyticsConsent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RevokePromotionAnalyticsConsent`: PromotionConsentRevoked
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.RevokePromotionAnalyticsConsent`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiRevokePromotionAnalyticsConsentRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **promotionAnalyticsConsent** | [**PromotionAnalyticsConsent**](PromotionAnalyticsConsent.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PromotionConsentRevoked**](PromotionConsentRevoked.md)

### Authorization

Signed-in user session; API keys are not accepted. Set `HLIX_SESSION_COOKIE` to the complete issued Cookie header.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetDeliveryMonthlyLimit

> DeliveryMonthlyLimit SetDeliveryMonthlyLimit(ctx).DeliveryMonthlyLimit(deliveryMonthlyLimit).XOrganizationId(xOrganizationId).Execute()

Set or clear the monthly Delivery spending limit

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	var deliveryMonthlyLimit openapiclient.DeliveryMonthlyLimit
	if err := json.Unmarshal([]byte("{\"deliveryMonthlyCapMicros\":1}"), &deliveryMonthlyLimit); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.SetDeliveryMonthlyLimit(ctx).DeliveryMonthlyLimit(deliveryMonthlyLimit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.SetDeliveryMonthlyLimit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetDeliveryMonthlyLimit`: DeliveryMonthlyLimit
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.SetDeliveryMonthlyLimit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSetDeliveryMonthlyLimitRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **deliveryMonthlyLimit** | [**DeliveryMonthlyLimit**](DeliveryMonthlyLimit.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**DeliveryMonthlyLimit**](DeliveryMonthlyLimit.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetOrgAutoRecharge

> AutoRecharge SetOrgAutoRecharge(ctx).SetAutoRecharge(setAutoRecharge).XOrganizationId(xOrganizationId).Execute()

Turn auto recharge on or off and set its monthly limit

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	var setAutoRecharge openapiclient.SetAutoRecharge
	if err := json.Unmarshal([]byte("{\"enabled\":true,\"monthlyLimitMicros\":1}"), &setAutoRecharge); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.SetOrgAutoRecharge(ctx).SetAutoRecharge(setAutoRecharge).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.SetOrgAutoRecharge``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetOrgAutoRecharge`: AutoRecharge
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.SetOrgAutoRecharge`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSetOrgAutoRechargeRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **setAutoRecharge** | [**SetAutoRecharge**](SetAutoRecharge.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutoRecharge**](AutoRecharge.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetWorkspaceUsageLimit

> UsageLimitResponse SetWorkspaceUsageLimit(ctx).UsageLimit(usageLimit).XOrganizationId(xOrganizationId).Execute()

Set the workspace usage limit

### Example

Replace example resource IDs and request values with your own before running.

```go
package main

import (
	"encoding/json"
	"context"
	"fmt"
	"os"
	openapiclient "github.com/hlix-ai/hlix-go"
)

func main() {
	ctx := context.WithValue(context.Background(), openapiclient.ContextAPIKeys, map[string]openapiclient.APIKey{
		"apiKey": {Key: os.Getenv("HLIX_API_KEY")},
	})
	var usageLimit openapiclient.UsageLimit
	if err := json.Unmarshal([]byte("{\"capMillicents\":2}"), &usageLimit); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BillingAPI.SetWorkspaceUsageLimit(ctx).UsageLimit(usageLimit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BillingAPI.SetWorkspaceUsageLimit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetWorkspaceUsageLimit`: UsageLimitResponse
	fmt.Fprintf(os.Stdout, "Response from `BillingAPI.SetWorkspaceUsageLimit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSetWorkspaceUsageLimitRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **usageLimit** | [**UsageLimit**](UsageLimit.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**UsageLimitResponse**](UsageLimitResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

