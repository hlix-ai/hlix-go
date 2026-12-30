# ClientPortalAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApproveClientRequest**](ClientPortalAPI.md#approveclientrequest) | **Post** /v1/api/client-portal/requests/{id}/approve | Approve the exact saved plan once and enter operator sources
[**CreateClientRequest**](ClientPortalAPI.md#createclientrequest) | **Post** /v1/api/client-portal/requests | Start a personal request conversation visible to the agency
[**DownloadClientRequestAttachment**](ClientPortalAPI.md#downloadclientrequestattachment) | **Get** /v1/api/client-portal/requests/{id}/attachments/{attachmentId} | Read a request-owned attachment
[**GetClientPortalOverview**](ClientPortalAPI.md#getclientportaloverview) | **Get** /v1/api/client-portal/overview | Get the portal landing view
[**GetClientPortalTime**](ClientPortalAPI.md#getclientportaltime) | **Get** /v1/api/client-portal/time | Get client-visible time grouped by day
[**GetClientPortalUsage**](ClientPortalAPI.md#getclientportalusage) | **Get** /v1/api/client-portal/usage | Get what one project&#39;s work cost its client in a period
[**GetClientRequest**](ClientPortalAPI.md#getclientrequest) | **Get** /v1/api/client-portal/requests/{id} | Read an authorized request and its canonical conversation
[**ListClientPortalActions**](ClientPortalAPI.md#listclientportalactions) | **Get** /v1/api/client-portal/actions | List what the agency is waiting on the viewer for
[**ListClientPortalActivity**](ClientPortalAPI.md#listclientportalactivity) | **Get** /v1/api/client-portal/activity | List client-visible activity
[**ListClientPortalHistory**](ClientPortalAPI.md#listclientportalhistory) | **Get** /v1/api/client-portal/history | List the viewer&#39;s History: what happened and who did it
[**ListClientRequestPlans**](ClientPortalAPI.md#listclientrequestplans) | **Get** /v1/api/client-portal/requests/{id}/plans | List every saved plan revision of a request, newest first
[**ListClientRequests**](ClientPortalAPI.md#listclientrequests) | **Get** /v1/api/client-portal/requests | List your personal requests or the agency&#39;s client requests
[**MarkClientRequestSeen**](ClientPortalAPI.md#markclientrequestseen) | **Post** /v1/api/client-portal/requests/{id}/seen | Mark a request&#39;s latest reply as read by the caller
[**PostClientRequestMessage**](ClientPortalAPI.md#postclientrequestmessage) | **Post** /v1/api/client-portal/requests/{id}/messages | Post a message to the client in a request&#39;s conversation
[**SetClientRequestNote**](ClientPortalAPI.md#setclientrequestnote) | **Put** /v1/api/client-portal/requests/{id}/client-note | Set or clear the agency&#39;s note to the client on a request
[**UploadClientRequestAttachment**](ClientPortalAPI.md#uploadclientrequestattachment) | **Post** /v1/api/client-portal/requests/{id}/attachments | Upload a request-owned file or voice recording



## ApproveClientRequest

> ClientRequestDetail ApproveClientRequest(ctx, id).ApproveClientRequest(approveClientRequest).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Approve the exact saved plan once and enter operator sources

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
	id := "id_example" // string |
	var approveClientRequest openapiclient.ApproveClientRequest
	if err := json.Unmarshal([]byte("{\"hash\":\"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\",\"revision\":2}"), &approveClientRequest); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.ApproveClientRequest(ctx, id).ApproveClientRequest(approveClientRequest).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.ApproveClientRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApproveClientRequest`: ClientRequestDetail
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.ApproveClientRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiApproveClientRequestRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **approveClientRequest** | [**ApproveClientRequest**](ApproveClientRequest.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ClientRequestDetail**](ClientRequestDetail.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateClientRequest

> ClientRequestDetail CreateClientRequest(ctx).CreateClientRequest(createClientRequest).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Start a personal request conversation visible to the agency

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
	var createClientRequest openapiclient.CreateClientRequest
	if err := json.Unmarshal([]byte("{\"projectId\":\"text\"}"), &createClientRequest); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.CreateClientRequest(ctx).CreateClientRequest(createClientRequest).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.CreateClientRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateClientRequest`: ClientRequestDetail
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.CreateClientRequest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateClientRequestRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createClientRequest** | [**CreateClientRequest**](CreateClientRequest.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ClientRequestDetail**](ClientRequestDetail.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DownloadClientRequestAttachment

> *os.File DownloadClientRequestAttachment(ctx, id, attachmentId).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Read a request-owned attachment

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
	attachmentId := "attachmentId_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.DownloadClientRequestAttachment(ctx, id, attachmentId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.DownloadClientRequestAttachment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DownloadClientRequestAttachment`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.DownloadClientRequestAttachment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**attachmentId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDownloadClientRequestAttachmentRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

`*os.File`

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClientPortalOverview

> ClientPortalOverview GetClientPortalOverview(ctx).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Get the portal landing view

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
	resp, r, err := apiClient.ClientPortalAPI.GetClientPortalOverview(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.GetClientPortalOverview``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClientPortalOverview`: ClientPortalOverview
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.GetClientPortalOverview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetClientPortalOverviewRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ClientPortalOverview**](ClientPortalOverview.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClientPortalTime

> ClientPortalTimeResponse GetClientPortalTime(ctx).ProjectId(projectId).PeriodStartUtc(periodStartUtc).PeriodEndUtc(periodEndUtc).Timezone(timezone).Limit(limit).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Get client-visible time grouped by day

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
	projectId := "projectId_example" // string | Optional granted project filter. Returns 404 when not granted to a client viewer. (optional)
	periodStartUtc := "periodStartUtc_example" // string | Start UTC day (YYYY-MM-DD). Defaults to 30 days ending at periodEndUtc. (optional)
	periodEndUtc := "periodEndUtc_example" // string | End UTC day (YYYY-MM-DD). Defaults to today in UTC. (optional)
	timezone := "timezone_example" // string | IANA timezone used to bucket local calendar days (defaults to the project contract timezone or UTC). (optional)
	limit := "limit_example" // string | Maximum number of entries included in the projection (1-2000). (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.GetClientPortalTime(ctx).ProjectId(projectId).PeriodStartUtc(periodStartUtc).PeriodEndUtc(periodEndUtc).Timezone(timezone).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.GetClientPortalTime``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClientPortalTime`: ClientPortalTimeResponse
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.GetClientPortalTime`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetClientPortalTimeRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Optional granted project filter. Returns 404 when not granted to a client viewer. |
 **periodStartUtc** | **string** | Start UTC day (YYYY-MM-DD). Defaults to 30 days ending at periodEndUtc. |
 **periodEndUtc** | **string** | End UTC day (YYYY-MM-DD). Defaults to today in UTC. |
 **timezone** | **string** | IANA timezone used to bucket local calendar days (defaults to the project contract timezone or UTC). |
 **limit** | **string** | Maximum number of entries included in the projection (1-2000). |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ClientPortalTimeResponse**](ClientPortalTimeResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClientPortalUsage

> ClientPortalUsageReport GetClientPortalUsage(ctx).ProjectId(projectId).Period(period).From(from).To(to).CycleId(cycleId).XOrganizationId(xOrganizationId).Execute()

Get what one project's work cost its client in a period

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
	projectId := "projectId_example" // string | The project. Required. (optional)
	period := "period_example" // string | `billing` (this month in the agreement's time zone, UTC when it has none; the default), `lastBilling` or `contract` (the whole agreement: from the later of its own start and its first day of work, to today, at most the last 731 days; `period.from` says the day used). Not with `from`/`to`. (optional)
	from := "from_example" // string | First day (YYYY-MM-DD) of a range of at most 731 days, with `to`. (optional)
	to := "to_example" // string | Last day (YYYY-MM-DD) of the range, with `from`. (optional)
	cycleId := "cycleId_example" // string | With `from`/`to`: only that cycle's agent runs. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.GetClientPortalUsage(ctx).ProjectId(projectId).Period(period).From(from).To(to).CycleId(cycleId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.GetClientPortalUsage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClientPortalUsage`: ClientPortalUsageReport
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.GetClientPortalUsage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetClientPortalUsageRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | The project. Required. |
 **period** | **string** | &#x60;billing&#x60; (this month in the agreement&#39;s time zone, UTC when it has none; the default), &#x60;lastBilling&#x60; or &#x60;contract&#x60; (the whole agreement: from the later of its own start and its first day of work, to today, at most the last 731 days; &#x60;period.from&#x60; says the day used). Not with &#x60;from&#x60;/&#x60;to&#x60;. |
 **from** | **string** | First day (YYYY-MM-DD) of a range of at most 731 days, with &#x60;to&#x60;. |
 **to** | **string** | Last day (YYYY-MM-DD) of the range, with &#x60;from&#x60;. |
 **cycleId** | **string** | With &#x60;from&#x60;/&#x60;to&#x60;: only that cycle&#39;s agent runs. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClientPortalUsageReport**](ClientPortalUsageReport.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClientRequest

> ClientRequestDetail GetClientRequest(ctx, id).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Read an authorized request and its canonical conversation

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
	resp, r, err := apiClient.ClientPortalAPI.GetClientRequest(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.GetClientRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClientRequest`: ClientRequestDetail
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.GetClientRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetClientRequestRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ClientRequestDetail**](ClientRequestDetail.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClientPortalActions

> []ClientActionItem ListClientPortalActions(ctx).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

List what the agency is waiting on the viewer for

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
	resp, r, err := apiClient.ClientPortalAPI.ListClientPortalActions(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.ListClientPortalActions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClientPortalActions`: []ClientActionItem
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.ListClientPortalActions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListClientPortalActionsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**[]ClientActionItem**](ClientActionItem.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClientPortalActivity

> []ClientActivityItem ListClientPortalActivity(ctx).Type_(type_).Limit(limit).Offset(offset).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

List client-visible activity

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
	type_ := "type__example" // string | One `ClientActivityType`, applied on the server before the twenty-item overview limit. An unrecognized type returns an empty list. (optional)
	limit := "limit_example" // string | Page size, clamped to 1–500; 100 when omitted or not an integer. (optional)
	offset := "offset_example" // string | Items to skip, newest first. Ask for the next page with `offset` + `limit` until a page comes back shorter than `limit`. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.ListClientPortalActivity(ctx).Type_(type_).Limit(limit).Offset(offset).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.ListClientPortalActivity``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClientPortalActivity`: []ClientActivityItem
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.ListClientPortalActivity`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListClientPortalActivityRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type_** | **string** | One &#x60;ClientActivityType&#x60;, applied on the server before the twenty-item overview limit. An unrecognized type returns an empty list. |
 **limit** | **string** | Page size, clamped to 1–500; 100 when omitted or not an integer. |
 **offset** | **string** | Items to skip, newest first. Ask for the next page with &#x60;offset&#x60; + &#x60;limit&#x60; until a page comes back shorter than &#x60;limit&#x60;. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**[]ClientActivityItem**](ClientActivityItem.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClientPortalHistory

> ClientHistoryPage ListClientPortalHistory(ctx).Type_(type_).ProjectId(projectId).By(by).Since(since).Q(q).Limit(limit).Offset(offset).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

List the viewer's History: what happened and who did it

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
	type_ := "type__example" // string | One `ClientActivityType`, or several separated by commas; an entry matches any of them. An unrecognized type returns an empty page. (optional)
	projectId := "projectId_example" // string | One project's entries, or several projects separated by commas; `none` for entries that belong to no project (invoices). (optional)
	by := "by_example" // string | `you`, `agency`, or `company` (a colleague or the company itself), or several separated by commas. An unrecognized value returns an empty page. (optional)
	since := "since_example" // string | Only entries at or after this ISO 8601 instant. (optional)
	q := "q_example" // string | Words to find in an entry's title, project or person. (optional)
	limit := "limit_example" // string | Page size, clamped to 1–100; 20 when omitted or not an integer. (optional)
	offset := "offset_example" // string | Entries to skip, newest first. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.ListClientPortalHistory(ctx).Type_(type_).ProjectId(projectId).By(by).Since(since).Q(q).Limit(limit).Offset(offset).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.ListClientPortalHistory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClientPortalHistory`: ClientHistoryPage
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.ListClientPortalHistory`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListClientPortalHistoryRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type_** | **string** | One &#x60;ClientActivityType&#x60;, or several separated by commas; an entry matches any of them. An unrecognized type returns an empty page. |
 **projectId** | **string** | One project&#39;s entries, or several projects separated by commas; &#x60;none&#x60; for entries that belong to no project (invoices). |
 **by** | **string** | &#x60;you&#x60;, &#x60;agency&#x60;, or &#x60;company&#x60; (a colleague or the company itself), or several separated by commas. An unrecognized value returns an empty page. |
 **since** | **string** | Only entries at or after this ISO 8601 instant. |
 **q** | **string** | Words to find in an entry&#39;s title, project or person. |
 **limit** | **string** | Page size, clamped to 1–100; 20 when omitted or not an integer. |
 **offset** | **string** | Entries to skip, newest first. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ClientHistoryPage**](ClientHistoryPage.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClientRequestPlans

> []ClientRequestPlanRevision ListClientRequestPlans(ctx, id).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

List every saved plan revision of a request, newest first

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
	resp, r, err := apiClient.ClientPortalAPI.ListClientRequestPlans(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.ListClientRequestPlans``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClientRequestPlans`: []ClientRequestPlanRevision
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.ListClientRequestPlans`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClientRequestPlansRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**[]ClientRequestPlanRevision**](ClientRequestPlanRevision.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClientRequests

> ClientRequestList ListClientRequests(ctx).ProjectId(projectId).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

List your personal requests or the agency's client requests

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
	projectId := "projectId_example" // string | Limit to this accessible project (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.ListClientRequests(ctx).ProjectId(projectId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.ListClientRequests``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClientRequests`: ClientRequestList
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.ListClientRequests`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListClientRequestsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Limit to this accessible project |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ClientRequestList**](ClientRequestList.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## MarkClientRequestSeen

> MarkClientRequestSeen(ctx, id).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Mark a request's latest reply as read by the caller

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
	r, err := apiClient.ClientPortalAPI.MarkClientRequestSeen(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.MarkClientRequestSeen``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiMarkClientRequestSeenRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostClientRequestMessage

> ClientRequestAgencyMessageResult PostClientRequestMessage(ctx, id).ClientRequestAgencyMessage(clientRequestAgencyMessage).XOrganizationId(xOrganizationId).Execute()

Post a message to the client in a request's conversation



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
	id := "id_example" // string |
	var clientRequestAgencyMessage openapiclient.ClientRequestAgencyMessage
	if err := json.Unmarshal([]byte("{\"message\":\"text\",\"messageId\":\"123e4567-e89b-42d3-a456-426614174000\"}"), &clientRequestAgencyMessage); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.PostClientRequestMessage(ctx, id).ClientRequestAgencyMessage(clientRequestAgencyMessage).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.PostClientRequestMessage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostClientRequestMessage`: ClientRequestAgencyMessageResult
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.PostClientRequestMessage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiPostClientRequestMessageRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **clientRequestAgencyMessage** | [**ClientRequestAgencyMessage**](ClientRequestAgencyMessage.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClientRequestAgencyMessageResult**](ClientRequestAgencyMessageResult.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetClientRequestNote

> ClientRequestNoteResult SetClientRequestNote(ctx, id).ClientRequestNote(clientRequestNote).XOrganizationId(xOrganizationId).Execute()

Set or clear the agency's note to the client on a request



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
	id := "id_example" // string |
	var clientRequestNote openapiclient.ClientRequestNote
	if err := json.Unmarshal([]byte("{\"note\":\"text\"}"), &clientRequestNote); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.SetClientRequestNote(ctx, id).ClientRequestNote(clientRequestNote).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.SetClientRequestNote``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetClientRequestNote`: ClientRequestNoteResult
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.SetClientRequestNote`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSetClientRequestNoteRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **clientRequestNote** | [**ClientRequestNote**](ClientRequestNote.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClientRequestNoteResult**](ClientRequestNoteResult.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UploadClientRequestAttachment

> ChatAttachment UploadClientRequestAttachment(ctx, id).File(file).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Upload a request-owned file or voice recording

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
	file := os.NewFile(1234, "some_file") // *os.File |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClientPortalAPI.UploadClientRequestAttachment(ctx, id).File(file).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClientPortalAPI.UploadClientRequestAttachment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UploadClientRequestAttachment`: ChatAttachment
	fmt.Fprintf(os.Stdout, "Response from `ClientPortalAPI.UploadClientRequestAttachment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiUploadClientRequestAttachmentRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **file** | ***os.File** |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ChatAttachment**](ChatAttachment.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

