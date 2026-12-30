# AutomationsAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ClaimAutomationDeviceJob**](AutomationsAPI.md#claimautomationdevicejob) | **Post** /v1/api/automation-devices/claim | Lease a pending launch to the enrolled device
[**DescribeAutomationCapability**](AutomationsAPI.md#describeautomationcapability) | **Get** /v1/api/automations/capabilities/{id} | Read a capability&#39;s types, connections and availability
[**GetAutomation**](AutomationsAPI.md#getautomation) | **Get** /v1/api/automations/{id} | Read an automation&#39;s draft and published revision
[**GetAutomationRun**](AutomationsAPI.md#getautomationrun) | **Get** /v1/api/automations/{id}/runs/{runId} | Inspect one automation run and its steps
[**GetAutomationWebhook**](AutomationsAPI.md#getautomationwebhook) | **Get** /v1/api/automations/{id}/webhook | Read an automation&#39;s webhook endpoint, secret preview, and recent deliveries
[**GrantAutomationDevice**](AutomationsAPI.md#grantautomationdevice) | **Post** /v1/api/automation-devices/grant | Enroll this device and one installed agent for a linked project
[**ListAutomationCapabilities**](AutomationsAPI.md#listautomationcapabilities) | **Get** /v1/api/automations/capabilities | Find automation triggers and actions available to a project
[**ListAutomationRuns**](AutomationsAPI.md#listautomationruns) | **Get** /v1/api/automations/{id}/runs | List runs of one automation
[**ListAutomationWebhookDeliveries**](AutomationsAPI.md#listautomationwebhookdeliveries) | **Get** /v1/api/automations/{id}/webhook/deliveries | List recent inbound webhook deliveries for an automation
[**ListAutomations**](AutomationsAPI.md#listautomations) | **Get** /v1/api/automations | List workspace automations
[**PreviewAutomation**](AutomationsAPI.md#previewautomation) | **Post** /v1/api/automations/preview | Preview a definition using a sample event without starting work
[**PublishAutomation**](AutomationsAPI.md#publishautomation) | **Post** /v1/api/automations/{id}/publish | Enable an exact automation revision
[**RevokeAutomationDevice**](AutomationsAPI.md#revokeautomationdevice) | **Post** /v1/api/automation-devices/revoke | Revoke this device&#39;s project grant and refuse queued jobs
[**RotateAutomationWebhookSecret**](AutomationsAPI.md#rotateautomationwebhooksecret) | **Post** /v1/api/automations/{id}/webhook/rotate | Rotate an automation&#39;s webhook signing secret and return the new secret once
[**SaveAutomationDraft**](AutomationsAPI.md#saveautomationdraft) | **Post** /v1/api/automations/draft | Create or update an automation draft
[**SetAutomationEnabled**](AutomationsAPI.md#setautomationenabled) | **Post** /v1/api/automations/{id}/enabled | Enable or disable future runs of a published automation
[**SettleAutomationDeviceJob**](AutomationsAPI.md#settleautomationdevicejob) | **Post** /v1/api/automation-devices/settle | Record the native launcher receipt for a leased job
[**StartAutomation**](AutomationsAPI.md#startautomation) | **Post** /v1/api/automations/{id}/starts | Start a published manual automation



## ClaimAutomationDeviceJob

> AutomationDeviceClaim ClaimAutomationDeviceJob(ctx).AutomationDeviceProof(automationDeviceProof).XOrganizationId(xOrganizationId).Execute()

Lease a pending launch to the enrolled device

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
	var automationDeviceProof openapiclient.AutomationDeviceProof
	if err := json.Unmarshal([]byte("{\"deviceId\":\"123e4567-e89b-42d3-a456-426614174000\",\"projectId\":\"text\",\"proof\":\"MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY\"}"), &automationDeviceProof); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.ClaimAutomationDeviceJob(ctx).AutomationDeviceProof(automationDeviceProof).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.ClaimAutomationDeviceJob``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClaimAutomationDeviceJob`: AutomationDeviceClaim
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.ClaimAutomationDeviceJob`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiClaimAutomationDeviceJobRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **automationDeviceProof** | [**AutomationDeviceProof**](AutomationDeviceProof.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationDeviceClaim**](AutomationDeviceClaim.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DescribeAutomationCapability

> AutomationCapabilityResponse DescribeAutomationCapability(ctx, id).ProjectId(projectId).Version(version).XOrganizationId(xOrganizationId).Execute()

Read a capability's types, connections and availability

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
	projectId := "projectId_example" // string | The Hlix project in the selected workspace.
	version := "version_example" // string | Requested contract version. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.DescribeAutomationCapability(ctx, id).ProjectId(projectId).Version(version).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.DescribeAutomationCapability``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DescribeAutomationCapability`: AutomationCapabilityResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.DescribeAutomationCapability`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDescribeAutomationCapabilityRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectId** | **string** | The Hlix project in the selected workspace. |
 **version** | **string** | Requested contract version. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationCapabilityResponse**](AutomationCapabilityResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAutomation

> AutomationDetailResponse GetAutomation(ctx, id).XOrganizationId(xOrganizationId).Execute()

Read an automation's draft and published revision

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
	resp, r, err := apiClient.AutomationsAPI.GetAutomation(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.GetAutomation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAutomation`: AutomationDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.GetAutomation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetAutomationRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationDetailResponse**](AutomationDetailResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAutomationRun

> AutomationRunResponse GetAutomationRun(ctx, id, runId).XOrganizationId(xOrganizationId).Execute()

Inspect one automation run and its steps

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
	runId := "runId_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.GetAutomationRun(ctx, id, runId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.GetAutomationRun``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAutomationRun`: AutomationRunResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.GetAutomationRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**runId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetAutomationRunRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationRunResponse**](AutomationRunResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAutomationWebhook

> AutomationWebhookResponse GetAutomationWebhook(ctx, id).XOrganizationId(xOrganizationId).Execute()

Read an automation's webhook endpoint, secret preview, and recent deliveries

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
	resp, r, err := apiClient.AutomationsAPI.GetAutomationWebhook(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.GetAutomationWebhook``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAutomationWebhook`: AutomationWebhookResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.GetAutomationWebhook`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetAutomationWebhookRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationWebhookResponse**](AutomationWebhookResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GrantAutomationDevice

> GrantAutomationDevice(ctx).AutomationDeviceGrant(automationDeviceGrant).XOrganizationId(xOrganizationId).Execute()

Enroll this device and one installed agent for a linked project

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
	var automationDeviceGrant openapiclient.AutomationDeviceGrant
	if err := json.Unmarshal([]byte("{\"agentId\":\"text\",\"agentLabel\":\"text\",\"deviceId\":\"123e4567-e89b-42d3-a456-426614174000\",\"label\":\"text\",\"projectId\":\"text\",\"proof\":\"MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY\"}"), &automationDeviceGrant); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AutomationsAPI.GrantAutomationDevice(ctx).AutomationDeviceGrant(automationDeviceGrant).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.GrantAutomationDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGrantAutomationDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **automationDeviceGrant** | [**AutomationDeviceGrant**](AutomationDeviceGrant.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAutomationCapabilities

> AutomationCapabilitiesResponse ListAutomationCapabilities(ctx).ProjectId(projectId).Query(query).Connector(connector).Kind(kind).Target(target).IncludeSetup(includeSetup).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()

Find automation triggers and actions available to a project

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
	projectId := "projectId_example" // string | The Hlix project in the selected workspace.
	query := "query_example" // string | Search the catalog. (optional)
	connector := "connector_example" // string | Filter by connector ID. (optional)
	kind := "kind_example" // string | Filter by trigger or action. (optional)
	target := "target_example" // string | Filter by cloud or device. (optional)
	includeSetup := "includeSetup_example" // string | Include capabilities that need a connection. (optional)
	cursor := "cursor_example" // string | The next cursor from an earlier page. (optional)
	limit := "limit_example" // string | Page size, up to 100. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.ListAutomationCapabilities(ctx).ProjectId(projectId).Query(query).Connector(connector).Kind(kind).Target(target).IncludeSetup(includeSetup).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.ListAutomationCapabilities``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAutomationCapabilities`: AutomationCapabilitiesResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.ListAutomationCapabilities`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListAutomationCapabilitiesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | The Hlix project in the selected workspace. |
 **query** | **string** | Search the catalog. |
 **connector** | **string** | Filter by connector ID. |
 **kind** | **string** | Filter by trigger or action. |
 **target** | **string** | Filter by cloud or device. |
 **includeSetup** | **string** | Include capabilities that need a connection. |
 **cursor** | **string** | The next cursor from an earlier page. |
 **limit** | **string** | Page size, up to 100. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationCapabilitiesResponse**](AutomationCapabilitiesResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAutomationRuns

> AutomationRunsResponse ListAutomationRuns(ctx, id).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List runs of one automation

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
	cursor := "cursor_example" // string | The next cursor from an earlier page. (optional)
	limit := "limit_example" // string | Page size, up to 100. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.ListAutomationRuns(ctx, id).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.ListAutomationRuns``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAutomationRuns`: AutomationRunsResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.ListAutomationRuns`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListAutomationRunsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **cursor** | **string** | The next cursor from an earlier page. |
 **limit** | **string** | Page size, up to 100. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationRunsResponse**](AutomationRunsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAutomationWebhookDeliveries

> AutomationWebhookDeliveriesResponse ListAutomationWebhookDeliveries(ctx, id).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List recent inbound webhook deliveries for an automation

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
	cursor := "cursor_example" // string | The next cursor from an earlier page. (optional)
	limit := "limit_example" // string | Page size, up to 100. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.ListAutomationWebhookDeliveries(ctx, id).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.ListAutomationWebhookDeliveries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAutomationWebhookDeliveries`: AutomationWebhookDeliveriesResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.ListAutomationWebhookDeliveries`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListAutomationWebhookDeliveriesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **cursor** | **string** | The next cursor from an earlier page. |
 **limit** | **string** | Page size, up to 100. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationWebhookDeliveriesResponse**](AutomationWebhookDeliveriesResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAutomations

> AutomationsResponse ListAutomations(ctx).ProjectId(projectId).ClusterId(clusterId).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List workspace automations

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
	projectId := "projectId_example" // string | The Hlix project in the selected workspace. (optional)
	clusterId := "clusterId_example" // string | Only the automations the files of this cluster wrote (its triggers). (optional)
	cursor := "cursor_example" // string | The next cursor from an earlier page. (optional)
	limit := "limit_example" // string | Page size, up to 100. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.ListAutomations(ctx).ProjectId(projectId).ClusterId(clusterId).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.ListAutomations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAutomations`: AutomationsResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.ListAutomations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListAutomationsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | The Hlix project in the selected workspace. |
 **clusterId** | **string** | Only the automations the files of this cluster wrote (its triggers). |
 **cursor** | **string** | The next cursor from an earlier page. |
 **limit** | **string** | Page size, up to 100. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationsResponse**](AutomationsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreviewAutomation

> AutomationPreviewResponse PreviewAutomation(ctx).AutomationPreviewBody(automationPreviewBody).XOrganizationId(xOrganizationId).Execute()

Preview a definition using a sample event without starting work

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
	var automationPreviewBody openapiclient.AutomationPreviewBody
	if err := json.Unmarshal([]byte("{\"definition\":{\"projectId\":\"text\",\"steps\":[{\"bindings\":{\"key\":{\"value\":\"value\"}},\"capabilityId\":\"text\",\"id\":\"text\",\"version\":2}],\"trigger\":{\"capabilityId\":\"text\",\"config\":{\"key\":\"value\"},\"id\":\"text\",\"version\":2},\"version\":1},\"sample\":\"value\"}"), &automationPreviewBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.PreviewAutomation(ctx).AutomationPreviewBody(automationPreviewBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.PreviewAutomation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewAutomation`: AutomationPreviewResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.PreviewAutomation`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiPreviewAutomationRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **automationPreviewBody** | [**AutomationPreviewBody**](AutomationPreviewBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationPreviewResponse**](AutomationPreviewResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PublishAutomation

> AutomationPublicationResponse PublishAutomation(ctx, id).AutomationPublishBody(automationPublishBody).XOrganizationId(xOrganizationId).Execute()

Enable an exact automation revision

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
	var automationPublishBody openapiclient.AutomationPublishBody
	if err := json.Unmarshal([]byte("{\"revision\":2}"), &automationPublishBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.PublishAutomation(ctx, id).AutomationPublishBody(automationPublishBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.PublishAutomation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PublishAutomation`: AutomationPublicationResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.PublishAutomation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiPublishAutomationRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **automationPublishBody** | [**AutomationPublishBody**](AutomationPublishBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationPublicationResponse**](AutomationPublicationResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RevokeAutomationDevice

> RevokeAutomationDevice(ctx).AutomationDeviceProof(automationDeviceProof).XOrganizationId(xOrganizationId).Execute()

Revoke this device's project grant and refuse queued jobs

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
	var automationDeviceProof openapiclient.AutomationDeviceProof
	if err := json.Unmarshal([]byte("{\"deviceId\":\"123e4567-e89b-42d3-a456-426614174000\",\"projectId\":\"text\",\"proof\":\"MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY\"}"), &automationDeviceProof); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AutomationsAPI.RevokeAutomationDevice(ctx).AutomationDeviceProof(automationDeviceProof).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.RevokeAutomationDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiRevokeAutomationDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **automationDeviceProof** | [**AutomationDeviceProof**](AutomationDeviceProof.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RotateAutomationWebhookSecret

> AutomationWebhookRotateResponse RotateAutomationWebhookSecret(ctx, id).XOrganizationId(xOrganizationId).Execute()

Rotate an automation's webhook signing secret and return the new secret once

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
	resp, r, err := apiClient.AutomationsAPI.RotateAutomationWebhookSecret(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.RotateAutomationWebhookSecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RotateAutomationWebhookSecret`: AutomationWebhookRotateResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.RotateAutomationWebhookSecret`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRotateAutomationWebhookSecretRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationWebhookRotateResponse**](AutomationWebhookRotateResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SaveAutomationDraft

> AutomationDraftResponse SaveAutomationDraft(ctx).AutomationDraftBody(automationDraftBody).XOrganizationId(xOrganizationId).Execute()

Create or update an automation draft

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
	var automationDraftBody openapiclient.AutomationDraftBody
	if err := json.Unmarshal([]byte("{\"definition\":{\"projectId\":\"text\",\"steps\":[{\"bindings\":{\"key\":{\"value\":\"value\"}},\"capabilityId\":\"text\",\"id\":\"text\",\"version\":2}],\"trigger\":{\"capabilityId\":\"text\",\"config\":{\"key\":\"value\"},\"id\":\"text\",\"version\":2},\"version\":1},\"idempotencyKey\":\"text\",\"name\":\"text\"}"), &automationDraftBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.SaveAutomationDraft(ctx).AutomationDraftBody(automationDraftBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.SaveAutomationDraft``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SaveAutomationDraft`: AutomationDraftResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.SaveAutomationDraft`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSaveAutomationDraftRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **automationDraftBody** | [**AutomationDraftBody**](AutomationDraftBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationDraftResponse**](AutomationDraftResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetAutomationEnabled

> AutomationEnabledResponse SetAutomationEnabled(ctx, id).AutomationEnabledBody(automationEnabledBody).XOrganizationId(xOrganizationId).Execute()

Enable or disable future runs of a published automation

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
	var automationEnabledBody openapiclient.AutomationEnabledBody
	if err := json.Unmarshal([]byte("{\"enabled\":true}"), &automationEnabledBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.SetAutomationEnabled(ctx, id).AutomationEnabledBody(automationEnabledBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.SetAutomationEnabled``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetAutomationEnabled`: AutomationEnabledResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.SetAutomationEnabled`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSetAutomationEnabledRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **automationEnabledBody** | [**AutomationEnabledBody**](AutomationEnabledBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationEnabledResponse**](AutomationEnabledResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SettleAutomationDeviceJob

> SettleAutomationDeviceJob(ctx).AutomationDeviceReceipt(automationDeviceReceipt).XOrganizationId(xOrganizationId).Execute()

Record the native launcher receipt for a leased job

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
	automationDeviceReceipt := openapiclient.AutomationDeviceReceipt{AutomationDeviceReceiptOneOf: openapiclient.NewAutomationDeviceReceiptOneOf("DeviceId_example", "Handle_example", "Id_example", "Lease_example", "ProjectId_example", "Proof_example", "Status_example")} // AutomationDeviceReceipt |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AutomationsAPI.SettleAutomationDeviceJob(ctx).AutomationDeviceReceipt(automationDeviceReceipt).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.SettleAutomationDeviceJob``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSettleAutomationDeviceJobRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **automationDeviceReceipt** | [**AutomationDeviceReceipt**](AutomationDeviceReceipt.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StartAutomation

> AutomationRunResponse StartAutomation(ctx, id).AutomationStartBody(automationStartBody).XOrganizationId(xOrganizationId).Execute()

Start a published manual automation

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
	var automationStartBody openapiclient.AutomationStartBody
	if err := json.Unmarshal([]byte("{\"idempotencyKey\":\"text\"}"), &automationStartBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AutomationsAPI.StartAutomation(ctx, id).AutomationStartBody(automationStartBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AutomationsAPI.StartAutomation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StartAutomation`: AutomationRunResponse
	fmt.Fprintf(os.Stdout, "Response from `AutomationsAPI.StartAutomation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiStartAutomationRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **automationStartBody** | [**AutomationStartBody**](AutomationStartBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**AutomationRunResponse**](AutomationRunResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

