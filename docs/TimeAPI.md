# TimeAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ConnectClockify**](TimeAPI.md#connectclockify) | **Put** /v1/api/time/connectors/clockify | Connect Clockify: approved time entries are pushed to the mapped projects
[**CreateTimeEntry**](TimeAPI.md#createtimeentry) | **Post** /v1/api/time/entries | Create a completed time entry
[**CreateTimeRateCard**](TimeAPI.md#createtimeratecard) | **Post** /v1/api/time/rate-cards | Create a workspace, project, or member time rate card
[**DeleteTimeEntry**](TimeAPI.md#deletetimeentry) | **Delete** /v1/api/time/entries/{id} | Delete an unlocked time entry
[**DisconnectClockify**](TimeAPI.md#disconnectclockify) | **Delete** /v1/api/time/connectors/clockify | Disconnect Clockify and delete the stored key
[**DismissTimeSuggestion**](TimeAPI.md#dismisstimesuggestion) | **Post** /v1/api/time/suggestions/{id}/dismiss | Dismiss a timer suggestion
[**GetActiveTimeTimer**](TimeAPI.md#getactivetimetimer) | **Get** /v1/api/time/timers/active | List the caller&#39;s active running timers
[**GetClientVisibleTimeSummary**](TimeAPI.md#getclientvisibletimesummary) | **Get** /v1/api/time/client/summary | Get client-visible time rollup summary
[**GetClockifyCatalog**](TimeAPI.md#getclockifycatalog) | **Post** /v1/api/time/connectors/clockify/catalog | Load or refresh the Clockify projects, tasks, and tags for a workspace
[**GetClockifyConnection**](TimeAPI.md#getclockifyconnection) | **Get** /v1/api/time/connectors/clockify | Read whether the workspace pushes approved time to Clockify
[**GetClockifyTagMatch**](TimeAPI.md#getclockifytagmatch) | **Get** /v1/api/time/connectors/clockify/tag-match | Read where each time tag goes in Clockify, per mapped project
[**GetMyTimeSettings**](TimeAPI.md#getmytimesettings) | **Get** /v1/api/time/settings/me | Read the caller&#39;s tracking rules, with the grouping an owner or admin set for them
[**GetProjectBillingContract**](TimeAPI.md#getprojectbillingcontract) | **Get** /v1/api/time/contracts/{projectId} | Get the active commercial billing contract for a project
[**GetProjectPeopleSeconds**](TimeAPI.md#getprojectpeopleseconds) | **Get** /v1/api/time/projects/{projectId}/people-seconds | Get your time and the whole team&#39;s time on a project in seconds
[**GetTimeSettings**](TimeAPI.md#gettimesettings) | **Get** /v1/api/time/settings | Read the workspace&#39;s time tracking settings
[**IngestTimeSignals**](TimeAPI.md#ingesttimesignals) | **Post** /v1/api/time/signals/ingest | Coalesce and ingest employee-private activity spans
[**ListClientVisibleTimeEntries**](TimeAPI.md#listclientvisibletimeentries) | **Get** /v1/api/time/client/entries | List client-visible submitted, approved, and locked time entries
[**ListClockifyWorkspaces**](TimeAPI.md#listclockifyworkspaces) | **Post** /v1/api/time/connectors/clockify/workspaces | List Clockify workspaces and the current user for the provided or stored API key
[**ListPendingIdlePeriods**](TimeAPI.md#listpendingidleperiods) | **Get** /v1/api/time/idle | List unresolved idle periods that overlap the caller&#39;s entries
[**ListTimeEntries**](TimeAPI.md#listtimeentries) | **Get** /v1/api/time/entries | List time entries
[**ListTimeRateCards**](TimeAPI.md#listtimeratecards) | **Get** /v1/api/time/rate-cards | List workspace, project, and member time rate cards
[**ListTimeSignals**](TimeAPI.md#listtimesignals) | **Get** /v1/api/time/signals | List the caller&#39;s private activity signals
[**ListTimeSuggestions**](TimeAPI.md#listtimesuggestions) | **Get** /v1/api/time/suggestions | List pending timer suggestions for the caller
[**ListTimeTags**](TimeAPI.md#listtimetags) | **Get** /v1/api/time/tags | List the workspace&#39;s time tags
[**LockTimeEntriesForInvoice**](TimeAPI.md#locktimeentriesforinvoice) | **Post** /v1/api/time/invoice-locks | Lock approved billable time entries into the client billable ledger
[**PreviewTimeInvoiceLock**](TimeAPI.md#previewtimeinvoicelock) | **Post** /v1/api/time/invoice-lock-preview | Preview time entries already billed as agent usage
[**QueryActorTimeOverview**](TimeAPI.md#queryactortimeoverview) | **Get** /v1/api/time/actor-overview | Query human and agent time for an overview
[**QueryTimeReport**](TimeAPI.md#querytimereport) | **Get** /v1/api/time/reports | Query aggregated daily rollup time reports
[**ResolveIdlePeriod**](TimeAPI.md#resolveidleperiod) | **Post** /v1/api/time/idle/resolve | Preview or apply an idle period resolution across overlapping entries
[**StartTimeTimer**](TimeAPI.md#starttimetimer) | **Post** /v1/api/time/timers/start | Start a work or break timer
[**StopAllTimeTimers**](TimeAPI.md#stopalltimetimers) | **Post** /v1/api/time/timers/stop-all | Stop all active running timers for the caller
[**StopTimeTimer**](TimeAPI.md#stoptimetimer) | **Post** /v1/api/time/timers/stop | Stop an active running timer
[**TransitionTimeEntries**](TimeAPI.md#transitiontimeentries) | **Post** /v1/api/time/entries/transition | Submit, approve, or return unlocked time entries
[**UpdateTimeEntry**](TimeAPI.md#updatetimeentry) | **Patch** /v1/api/time/entries/{id} | Update an unlocked time entry
[**UpdateTimeSettings**](TimeAPI.md#updatetimesettings) | **Put** /v1/api/time/settings | Update workspace time tracking settings and defaults
[**UpdateTimeTags**](TimeAPI.md#updatetimetags) | **Put** /v1/api/time/tags | Replace the workspace&#39;s time tags
[**UpsertProjectBillingContract**](TimeAPI.md#upsertprojectbillingcontract) | **Put** /v1/api/time/contracts/{projectId} | Create or update a project&#39;s commercial billing contract



## ConnectClockify

> ClockifyConnectionResponse ConnectClockify(ctx).UpsertClockifyConnection(upsertClockifyConnection).XOrganizationId(xOrganizationId).Execute()

Connect Clockify: approved time entries are pushed to the mapped projects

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
	var upsertClockifyConnection openapiclient.UpsertClockifyConnection
	if err := json.Unmarshal([]byte("{\"clockifyWorkspaceId\":\"text\",\"projectMap\":{\"key\":{\"clockifyProjectId\":\"text\"}}}"), &upsertClockifyConnection); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.ConnectClockify(ctx).UpsertClockifyConnection(upsertClockifyConnection).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ConnectClockify``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConnectClockify`: ClockifyConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ConnectClockify`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiConnectClockifyRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **upsertClockifyConnection** | [**UpsertClockifyConnection**](UpsertClockifyConnection.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClockifyConnectionResponse**](ClockifyConnectionResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateTimeEntry

> RecordedTimeEntryResponse CreateTimeEntry(ctx).CreateTimeEntry(createTimeEntry).XOrganizationId(xOrganizationId).Execute()

Create a completed time entry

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
	var createTimeEntry openapiclient.CreateTimeEntry
	if err := json.Unmarshal([]byte("{\"endedAtMs\":1,\"startedAtMs\":1}"), &createTimeEntry); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.CreateTimeEntry(ctx).CreateTimeEntry(createTimeEntry).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.CreateTimeEntry``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateTimeEntry`: RecordedTimeEntryResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.CreateTimeEntry`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateTimeEntryRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTimeEntry** | [**CreateTimeEntry**](CreateTimeEntry.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RecordedTimeEntryResponse**](RecordedTimeEntryResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateTimeRateCard

> SingleTimeRateCardResponse CreateTimeRateCard(ctx).CreateTimeRateCard(createTimeRateCard).XOrganizationId(xOrganizationId).Execute()

Create a workspace, project, or member time rate card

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
	var createTimeRateCard openapiclient.CreateTimeRateCard
	if err := json.Unmarshal([]byte("{\"scope\":\"workspace\"}"), &createTimeRateCard); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.CreateTimeRateCard(ctx).CreateTimeRateCard(createTimeRateCard).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.CreateTimeRateCard``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateTimeRateCard`: SingleTimeRateCardResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.CreateTimeRateCard`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateTimeRateCardRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTimeRateCard** | [**CreateTimeRateCard**](CreateTimeRateCard.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SingleTimeRateCardResponse**](SingleTimeRateCardResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteTimeEntry

> DeleteTimeEntryResponse DeleteTimeEntry(ctx, id).XOrganizationId(xOrganizationId).Execute()

Delete an unlocked time entry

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
	resp, r, err := apiClient.TimeAPI.DeleteTimeEntry(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.DeleteTimeEntry``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteTimeEntry`: DeleteTimeEntryResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.DeleteTimeEntry`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDeleteTimeEntryRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**DeleteTimeEntryResponse**](DeleteTimeEntryResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DisconnectClockify

> ClockifyDisconnectedResponse DisconnectClockify(ctx).XOrganizationId(xOrganizationId).Execute()

Disconnect Clockify and delete the stored key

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
	resp, r, err := apiClient.TimeAPI.DisconnectClockify(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.DisconnectClockify``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DisconnectClockify`: ClockifyDisconnectedResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.DisconnectClockify`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiDisconnectClockifyRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClockifyDisconnectedResponse**](ClockifyDisconnectedResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DismissTimeSuggestion

> DismissSuggestionResponse DismissTimeSuggestion(ctx, id).XOrganizationId(xOrganizationId).Execute()

Dismiss a timer suggestion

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
	resp, r, err := apiClient.TimeAPI.DismissTimeSuggestion(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.DismissTimeSuggestion``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DismissTimeSuggestion`: DismissSuggestionResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.DismissTimeSuggestion`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDismissTimeSuggestionRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**DismissSuggestionResponse**](DismissSuggestionResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetActiveTimeTimer

> ActiveTimersResponse GetActiveTimeTimer(ctx).ActorType(actorType).XOrganizationId(xOrganizationId).Execute()

List the caller's active running timers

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
	actorType := "actorType_example" // string | Optional actor type filter (human or agent). (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.GetActiveTimeTimer(ctx).ActorType(actorType).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetActiveTimeTimer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetActiveTimeTimer`: ActiveTimersResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetActiveTimeTimer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetActiveTimeTimerRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **actorType** | **string** | Optional actor type filter (human or agent). |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ActiveTimersResponse**](ActiveTimersResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClientVisibleTimeSummary

> ClientTimeSummaryResponse GetClientVisibleTimeSummary(ctx).ProjectId(projectId).PeriodStartUtc(periodStartUtc).PeriodEndUtc(periodEndUtc).Granularity(granularity).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Get client-visible time rollup summary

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
	projectId := "projectId_example" // string | Optional granted project filter. (optional)
	periodStartUtc := "periodStartUtc_example" // string | Start UTC day (YYYY-MM-DD). (optional)
	periodEndUtc := "periodEndUtc_example" // string | End UTC day (YYYY-MM-DD). (optional)
	granularity := "granularity_example" // string | Bucket granularity: day, week, or month. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.GetClientVisibleTimeSummary(ctx).ProjectId(projectId).PeriodStartUtc(periodStartUtc).PeriodEndUtc(periodEndUtc).Granularity(granularity).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetClientVisibleTimeSummary``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClientVisibleTimeSummary`: ClientTimeSummaryResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetClientVisibleTimeSummary`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetClientVisibleTimeSummaryRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Optional granted project filter. |
 **periodStartUtc** | **string** | Start UTC day (YYYY-MM-DD). |
 **periodEndUtc** | **string** | End UTC day (YYYY-MM-DD). |
 **granularity** | **string** | Bucket granularity: day, week, or month. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ClientTimeSummaryResponse**](ClientTimeSummaryResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClockifyCatalog

> ClockifyCatalogResponse GetClockifyCatalog(ctx).ClockifyCatalogRequest(clockifyCatalogRequest).XOrganizationId(xOrganizationId).Execute()

Load or refresh the Clockify projects, tasks, and tags for a workspace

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
	var clockifyCatalogRequest openapiclient.ClockifyCatalogRequest
	if err := json.Unmarshal([]byte("{\"clockifyWorkspaceId\":\"text\"}"), &clockifyCatalogRequest); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.GetClockifyCatalog(ctx).ClockifyCatalogRequest(clockifyCatalogRequest).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetClockifyCatalog``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClockifyCatalog`: ClockifyCatalogResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetClockifyCatalog`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetClockifyCatalogRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clockifyCatalogRequest** | [**ClockifyCatalogRequest**](ClockifyCatalogRequest.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClockifyCatalogResponse**](ClockifyCatalogResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClockifyConnection

> ClockifyConnectionResponse GetClockifyConnection(ctx).XOrganizationId(xOrganizationId).Execute()

Read whether the workspace pushes approved time to Clockify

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
	resp, r, err := apiClient.TimeAPI.GetClockifyConnection(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetClockifyConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClockifyConnection`: ClockifyConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetClockifyConnection`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetClockifyConnectionRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClockifyConnectionResponse**](ClockifyConnectionResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClockifyTagMatch

> []ClockifyTagMatchResponseInner GetClockifyTagMatch(ctx).XOrganizationId(xOrganizationId).Execute()

Read where each time tag goes in Clockify, per mapped project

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
	resp, r, err := apiClient.TimeAPI.GetClockifyTagMatch(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetClockifyTagMatch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClockifyTagMatch`: []ClockifyTagMatchResponseInner
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetClockifyTagMatch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetClockifyTagMatchRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]ClockifyTagMatchResponseInner**](ClockifyTagMatchResponseInner.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMyTimeSettings

> PersonalTimeSettingsResponse GetMyTimeSettings(ctx).XOrganizationId(xOrganizationId).Execute()

Read the caller's tracking rules, with the grouping an owner or admin set for them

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
	resp, r, err := apiClient.TimeAPI.GetMyTimeSettings(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetMyTimeSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMyTimeSettings`: PersonalTimeSettingsResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetMyTimeSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetMyTimeSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PersonalTimeSettingsResponse**](PersonalTimeSettingsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetProjectBillingContract

> SingleProjectBillingContractResponse GetProjectBillingContract(ctx, projectId).XOrganizationId(xOrganizationId).Execute()

Get the active commercial billing contract for a project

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
	projectId := "projectId_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.GetProjectBillingContract(ctx, projectId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetProjectBillingContract``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProjectBillingContract`: SingleProjectBillingContractResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetProjectBillingContract`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetProjectBillingContractRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SingleProjectBillingContractResponse**](SingleProjectBillingContractResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetProjectPeopleSeconds

> ProjectPeopleSecondsResponse GetProjectPeopleSeconds(ctx, projectId).FromMs(fromMs).ToMs(toMs).XOrganizationId(xOrganizationId).Execute()

Get your time and the whole team's time on a project in seconds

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
	projectId := "projectId_example" // string |
	fromMs := "fromMs_example" // string | Inclusive start in epoch milliseconds.
	toMs := "toMs_example" // string | Exclusive end in epoch milliseconds, at most 366 days after the start.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.GetProjectPeopleSeconds(ctx, projectId).FromMs(fromMs).ToMs(toMs).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetProjectPeopleSeconds``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProjectPeopleSeconds`: ProjectPeopleSecondsResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetProjectPeopleSeconds`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetProjectPeopleSecondsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **fromMs** | **string** | Inclusive start in epoch milliseconds. |
 **toMs** | **string** | Exclusive end in epoch milliseconds, at most 366 days after the start. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ProjectPeopleSecondsResponse**](ProjectPeopleSecondsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetTimeSettings

> TimeSettingsResponse GetTimeSettings(ctx).XOrganizationId(xOrganizationId).Execute()

Read the workspace's time tracking settings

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
	resp, r, err := apiClient.TimeAPI.GetTimeSettings(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.GetTimeSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetTimeSettings`: TimeSettingsResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.GetTimeSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetTimeSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeSettingsResponse**](TimeSettingsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## IngestTimeSignals

> IngestSpansResponse IngestTimeSignals(ctx).IngestSpans(ingestSpans).XOrganizationId(xOrganizationId).Execute()

Coalesce and ingest employee-private activity spans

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
	var ingestSpans openapiclient.IngestSpans
	if err := json.Unmarshal([]byte("{\"spans\":[{\"deviceId\":\"text\",\"endedAtMs\":1,\"idempotencyKey\":\"text\",\"kind\":\"work\",\"origin\":\"desktop_hook\",\"startedAtMs\":1}]}"), &ingestSpans); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.IngestTimeSignals(ctx).IngestSpans(ingestSpans).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.IngestTimeSignals``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `IngestTimeSignals`: IngestSpansResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.IngestTimeSignals`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiIngestTimeSignalsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ingestSpans** | [**IngestSpans**](IngestSpans.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**IngestSpansResponse**](IngestSpansResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClientVisibleTimeEntries

> TimeEntriesListResponse ListClientVisibleTimeEntries(ctx).ProjectId(projectId).FromMs(fromMs).ToMs(toMs).Limit(limit).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()

List client-visible submitted, approved, and locked time entries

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
	projectId := "projectId_example" // string | Optional granted project filter. (optional)
	fromMs := "fromMs_example" // string | Optional start timestamp in epoch milliseconds. (optional)
	toMs := "toMs_example" // string | Optional end timestamp in epoch milliseconds. (optional)
	limit := "limit_example" // string | Maximum number of entries to return. (optional)
	cursor := "cursor_example" // string | The nextCursor of the page before. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.ListClientVisibleTimeEntries(ctx).ProjectId(projectId).FromMs(fromMs).ToMs(toMs).Limit(limit).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ListClientVisibleTimeEntries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClientVisibleTimeEntries`: TimeEntriesListResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ListClientVisibleTimeEntries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListClientVisibleTimeEntriesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Optional granted project filter. |
 **fromMs** | **string** | Optional start timestamp in epoch milliseconds. |
 **toMs** | **string** | Optional end timestamp in epoch milliseconds. |
 **limit** | **string** | Maximum number of entries to return. |
 **cursor** | **string** | The nextCursor of the page before. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeEntriesListResponse**](TimeEntriesListResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClockifyWorkspaces

> ClockifyWorkspacesResponse ListClockifyWorkspaces(ctx).ClockifyWorkspacesRequest(clockifyWorkspacesRequest).XOrganizationId(xOrganizationId).Execute()

List Clockify workspaces and the current user for the provided or stored API key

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
	var clockifyWorkspacesRequest openapiclient.ClockifyWorkspacesRequest
	if err := json.Unmarshal([]byte("{}"), &clockifyWorkspacesRequest); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.ListClockifyWorkspaces(ctx).ClockifyWorkspacesRequest(clockifyWorkspacesRequest).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ListClockifyWorkspaces``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClockifyWorkspaces`: ClockifyWorkspacesResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ListClockifyWorkspaces`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListClockifyWorkspacesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clockifyWorkspacesRequest** | [**ClockifyWorkspacesRequest**](ClockifyWorkspacesRequest.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClockifyWorkspacesResponse**](ClockifyWorkspacesResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPendingIdlePeriods

> ListIdlePeriodsResponse ListPendingIdlePeriods(ctx).FromMs(fromMs).ToMs(toMs).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List unresolved idle periods that overlap the caller's entries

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
	fromMs := "fromMs_example" // string | Optional start timestamp in epoch milliseconds. (optional)
	toMs := "toMs_example" // string | Optional end timestamp in epoch milliseconds. (optional)
	limit := "limit_example" // string | Maximum number of pending idle periods to return (default 100, max 200). (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.ListPendingIdlePeriods(ctx).FromMs(fromMs).ToMs(toMs).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ListPendingIdlePeriods``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPendingIdlePeriods`: ListIdlePeriodsResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ListPendingIdlePeriods`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPendingIdlePeriodsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fromMs** | **string** | Optional start timestamp in epoch milliseconds. |
 **toMs** | **string** | Optional end timestamp in epoch milliseconds. |
 **limit** | **string** | Maximum number of pending idle periods to return (default 100, max 200). |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ListIdlePeriodsResponse**](ListIdlePeriodsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListTimeEntries

> TimeEntriesListResponse ListTimeEntries(ctx).ProjectId(projectId).CycleId(cycleId).UserId(userId).ActorType(actorType).Status(status).Visibility(visibility).FromMs(fromMs).ToMs(toMs).Limit(limit).Billable(billable).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()

List time entries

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
	projectId := "projectId_example" // string | Filter by project. (optional)
	cycleId := "cycleId_example" // string | Filter by cycle. (optional)
	userId := "userId_example" // string | Filter by user. (optional)
	actorType := "actorType_example" // string | Filter by actor type (human or agent). (optional)
	status := "status_example" // string | Filter by entry status. (optional)
	visibility := "visibility_example" // string | Filter by visibility (private or client). (optional)
	fromMs := "fromMs_example" // string | Optional start timestamp in epoch milliseconds. (optional)
	toMs := "toMs_example" // string | Optional end timestamp in epoch milliseconds. (optional)
	limit := "limit_example" // string | Maximum number of entries to return. (optional)
	billable := "billable_example" // string | true: only billable entries; false: only non-billable entries. (optional)
	cursor := "cursor_example" // string | The nextCursor of the page before. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.ListTimeEntries(ctx).ProjectId(projectId).CycleId(cycleId).UserId(userId).ActorType(actorType).Status(status).Visibility(visibility).FromMs(fromMs).ToMs(toMs).Limit(limit).Billable(billable).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ListTimeEntries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListTimeEntries`: TimeEntriesListResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ListTimeEntries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListTimeEntriesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Filter by project. |
 **cycleId** | **string** | Filter by cycle. |
 **userId** | **string** | Filter by user. |
 **actorType** | **string** | Filter by actor type (human or agent). |
 **status** | **string** | Filter by entry status. |
 **visibility** | **string** | Filter by visibility (private or client). |
 **fromMs** | **string** | Optional start timestamp in epoch milliseconds. |
 **toMs** | **string** | Optional end timestamp in epoch milliseconds. |
 **limit** | **string** | Maximum number of entries to return. |
 **billable** | **string** | true: only billable entries; false: only non-billable entries. |
 **cursor** | **string** | The nextCursor of the page before. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeEntriesListResponse**](TimeEntriesListResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListTimeRateCards

> TimeRateCardsListResponse ListTimeRateCards(ctx).XOrganizationId(xOrganizationId).Execute()

List workspace, project, and member time rate cards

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
	resp, r, err := apiClient.TimeAPI.ListTimeRateCards(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ListTimeRateCards``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListTimeRateCards`: TimeRateCardsListResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ListTimeRateCards`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListTimeRateCardsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeRateCardsListResponse**](TimeRateCardsListResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListTimeSignals

> TimeSignalsListResponse ListTimeSignals(ctx).ProjectId(projectId).FromMs(fromMs).ToMs(toMs).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List the caller's private activity signals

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
	projectId := "projectId_example" // string | Optional project filter. (optional)
	fromMs := "fromMs_example" // string | Optional start timestamp in epoch milliseconds. (optional)
	toMs := "toMs_example" // string | Optional end timestamp in epoch milliseconds. (optional)
	limit := "limit_example" // string | Maximum number of spans to return. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.ListTimeSignals(ctx).ProjectId(projectId).FromMs(fromMs).ToMs(toMs).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ListTimeSignals``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListTimeSignals`: TimeSignalsListResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ListTimeSignals`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListTimeSignalsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Optional project filter. |
 **fromMs** | **string** | Optional start timestamp in epoch milliseconds. |
 **toMs** | **string** | Optional end timestamp in epoch milliseconds. |
 **limit** | **string** | Maximum number of spans to return. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeSignalsListResponse**](TimeSignalsListResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListTimeSuggestions

> TimeSuggestionsListResponse ListTimeSuggestions(ctx).XOrganizationId(xOrganizationId).Execute()

List pending timer suggestions for the caller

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
	resp, r, err := apiClient.TimeAPI.ListTimeSuggestions(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ListTimeSuggestions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListTimeSuggestions`: TimeSuggestionsListResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ListTimeSuggestions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListTimeSuggestionsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeSuggestionsListResponse**](TimeSuggestionsListResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListTimeTags

> TimeTagsResponse ListTimeTags(ctx).XOrganizationId(xOrganizationId).Execute()

List the workspace's time tags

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
	resp, r, err := apiClient.TimeAPI.ListTimeTags(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ListTimeTags``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListTimeTags`: TimeTagsResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ListTimeTags`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListTimeTagsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeTagsResponse**](TimeTagsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## LockTimeEntriesForInvoice

> InvoiceLockResponse LockTimeEntriesForInvoice(ctx).LockEntriesForInvoice(lockEntriesForInvoice).XOrganizationId(xOrganizationId).Execute()

Lock approved billable time entries into the client billable ledger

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
	var lockEntriesForInvoice openapiclient.LockEntriesForInvoice
	if err := json.Unmarshal([]byte("{\"entryIds\":[\"text\"],\"lockIntentId\":\"textxxxx\",\"projectId\":\"text\"}"), &lockEntriesForInvoice); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.LockTimeEntriesForInvoice(ctx).LockEntriesForInvoice(lockEntriesForInvoice).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.LockTimeEntriesForInvoice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `LockTimeEntriesForInvoice`: InvoiceLockResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.LockTimeEntriesForInvoice`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiLockTimeEntriesForInvoiceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **lockEntriesForInvoice** | [**LockEntriesForInvoice**](LockEntriesForInvoice.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**InvoiceLockResponse**](InvoiceLockResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreviewTimeInvoiceLock

> InvoiceLockPreviewResponse PreviewTimeInvoiceLock(ctx).PreviewInvoiceLock(previewInvoiceLock).XOrganizationId(xOrganizationId).Execute()

Preview time entries already billed as agent usage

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
	var previewInvoiceLock openapiclient.PreviewInvoiceLock
	if err := json.Unmarshal([]byte("{\"entryIds\":[\"text\"],\"projectId\":\"text\"}"), &previewInvoiceLock); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.PreviewTimeInvoiceLock(ctx).PreviewInvoiceLock(previewInvoiceLock).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.PreviewTimeInvoiceLock``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewTimeInvoiceLock`: InvoiceLockPreviewResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.PreviewTimeInvoiceLock`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiPreviewTimeInvoiceLockRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **previewInvoiceLock** | [**PreviewInvoiceLock**](PreviewInvoiceLock.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**InvoiceLockPreviewResponse**](InvoiceLockPreviewResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## QueryActorTimeOverview

> ActorTimeResponse QueryActorTimeOverview(ctx).PeriodStartUtc(periodStartUtc).PeriodEndUtc(periodEndUtc).ActorProjectId(actorProjectId).ActorUserId(actorUserId).ActorBillable(actorBillable).ActorProjectPage(actorProjectPage).ActorPersonPage(actorPersonPage).XOrganizationId(xOrganizationId).Execute()

Query human and agent time for an overview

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
	periodStartUtc := "periodStartUtc_example" // string | Start UTC day (YYYY-MM-DD).
	periodEndUtc := "periodEndUtc_example" // string | End UTC day (YYYY-MM-DD).
	actorProjectId := "actorProjectId_example" // string | Project filter. (optional)
	actorUserId := "actorUserId_example" // string | Person filter. (optional)
	actorBillable := "actorBillable_example" // string | Billability filter. (optional)
	actorProjectPage := "actorProjectPage_example" // string | Zero-based page of 100 projects. (optional)
	actorPersonPage := "actorPersonPage_example" // string | Zero-based page of 100 people. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.QueryActorTimeOverview(ctx).PeriodStartUtc(periodStartUtc).PeriodEndUtc(periodEndUtc).ActorProjectId(actorProjectId).ActorUserId(actorUserId).ActorBillable(actorBillable).ActorProjectPage(actorProjectPage).ActorPersonPage(actorPersonPage).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.QueryActorTimeOverview``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `QueryActorTimeOverview`: ActorTimeResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.QueryActorTimeOverview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiQueryActorTimeOverviewRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **periodStartUtc** | **string** | Start UTC day (YYYY-MM-DD). |
 **periodEndUtc** | **string** | End UTC day (YYYY-MM-DD). |
 **actorProjectId** | **string** | Project filter. |
 **actorUserId** | **string** | Person filter. |
 **actorBillable** | **string** | Billability filter. |
 **actorProjectPage** | **string** | Zero-based page of 100 projects. |
 **actorPersonPage** | **string** | Zero-based page of 100 people. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ActorTimeResponse**](ActorTimeResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## QueryTimeReport

> TimeReportResponse QueryTimeReport(ctx).PeriodStartUtc(periodStartUtc).PeriodEndUtc(periodEndUtc).Granularity(granularity).GroupBy(groupBy).ProjectId(projectId).UserId(userId).Visibility(visibility).Currency(currency).DefaultHourlyRateMicros(defaultHourlyRateMicros).PaidEdges(paidEdges).XOrganizationId(xOrganizationId).Execute()

Query aggregated daily rollup time reports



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
	periodStartUtc := "periodStartUtc_example" // string | Start UTC day (YYYY-MM-DD). (optional)
	periodEndUtc := "periodEndUtc_example" // string | End UTC day (YYYY-MM-DD). (optional)
	granularity := "granularity_example" // string | Bucket granularity: day, week, or month. (optional)
	groupBy := "groupBy_example" // string | Grouping mode: project, user, or matrix. (optional)
	projectId := "projectId_example" // string | Optional project filter. (optional)
	userId := "userId_example" // string | Optional user filter. (optional)
	visibility := "visibility_example" // string | Optional visibility filter. (optional)
	currency := "currency_example" // string | ISO-4217 currency code. (optional)
	defaultHourlyRateMicros := "defaultHourlyRateMicros_example" // string | Fallback hourly rate in integer micros. (optional)
	paidEdges := "paidEdges_example" // string | Optional bucket edges for paid hours, comma-separated epoch ms ascending (2 to 401 over at most 400 days). Adds paidHours.people[].buckets. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.QueryTimeReport(ctx).PeriodStartUtc(periodStartUtc).PeriodEndUtc(periodEndUtc).Granularity(granularity).GroupBy(groupBy).ProjectId(projectId).UserId(userId).Visibility(visibility).Currency(currency).DefaultHourlyRateMicros(defaultHourlyRateMicros).PaidEdges(paidEdges).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.QueryTimeReport``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `QueryTimeReport`: TimeReportResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.QueryTimeReport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiQueryTimeReportRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **periodStartUtc** | **string** | Start UTC day (YYYY-MM-DD). |
 **periodEndUtc** | **string** | End UTC day (YYYY-MM-DD). |
 **granularity** | **string** | Bucket granularity: day, week, or month. |
 **groupBy** | **string** | Grouping mode: project, user, or matrix. |
 **projectId** | **string** | Optional project filter. |
 **userId** | **string** | Optional user filter. |
 **visibility** | **string** | Optional visibility filter. |
 **currency** | **string** | ISO-4217 currency code. |
 **defaultHourlyRateMicros** | **string** | Fallback hourly rate in integer micros. |
 **paidEdges** | **string** | Optional bucket edges for paid hours, comma-separated epoch ms ascending (2 to 401 over at most 400 days). Adds paidHours.people[].buckets. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeReportResponse**](TimeReportResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResolveIdlePeriod

> ResolveIdlePeriodResponse ResolveIdlePeriod(ctx).ResolveIdlePeriod(resolveIdlePeriod).XOrganizationId(xOrganizationId).Execute()

Preview or apply an idle period resolution across overlapping entries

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
	var resolveIdlePeriod openapiclient.ResolveIdlePeriod
	if err := json.Unmarshal([]byte("{\"action\":\"keep\",\"idlePeriodId\":\"text\"}"), &resolveIdlePeriod); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.ResolveIdlePeriod(ctx).ResolveIdlePeriod(resolveIdlePeriod).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.ResolveIdlePeriod``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ResolveIdlePeriod`: ResolveIdlePeriodResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.ResolveIdlePeriod`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiResolveIdlePeriodRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resolveIdlePeriod** | [**ResolveIdlePeriod**](ResolveIdlePeriod.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ResolveIdlePeriodResponse**](ResolveIdlePeriodResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StartTimeTimer

> StartTimerResponse StartTimeTimer(ctx).StartTimer(startTimer).XOrganizationId(xOrganizationId).Execute()

Start a work or break timer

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
	var startTimer openapiclient.StartTimer
	if err := json.Unmarshal([]byte("{}"), &startTimer); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.StartTimeTimer(ctx).StartTimer(startTimer).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.StartTimeTimer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StartTimeTimer`: StartTimerResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.StartTimeTimer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiStartTimeTimerRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **startTimer** | [**StartTimer**](StartTimer.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**StartTimerResponse**](StartTimerResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StopAllTimeTimers

> StopAllTimersResponse StopAllTimeTimers(ctx).StopAllTimers(stopAllTimers).XOrganizationId(xOrganizationId).Execute()

Stop all active running timers for the caller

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
	var stopAllTimers openapiclient.StopAllTimers
	if err := json.Unmarshal([]byte("{}"), &stopAllTimers); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.StopAllTimeTimers(ctx).StopAllTimers(stopAllTimers).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.StopAllTimeTimers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StopAllTimeTimers`: StopAllTimersResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.StopAllTimeTimers`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiStopAllTimeTimersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stopAllTimers** | [**StopAllTimers**](StopAllTimers.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**StopAllTimersResponse**](StopAllTimersResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StopTimeTimer

> StopTimerResponse StopTimeTimer(ctx).StopTimer(stopTimer).XOrganizationId(xOrganizationId).Execute()

Stop an active running timer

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
	var stopTimer openapiclient.StopTimer
	if err := json.Unmarshal([]byte("{}"), &stopTimer); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.StopTimeTimer(ctx).StopTimer(stopTimer).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.StopTimeTimer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StopTimeTimer`: StopTimerResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.StopTimeTimer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiStopTimeTimerRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stopTimer** | [**StopTimer**](StopTimer.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**StopTimerResponse**](StopTimerResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TransitionTimeEntries

> TransitionedTimeEntriesResponse TransitionTimeEntries(ctx).TransitionTimeEntries(transitionTimeEntries).XOrganizationId(xOrganizationId).Execute()

Submit, approve, or return unlocked time entries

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
	var transitionTimeEntries openapiclient.TransitionTimeEntries
	if err := json.Unmarshal([]byte("{\"entryIds\":[\"text\"],\"targetStatus\":\"draft\"}"), &transitionTimeEntries); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.TransitionTimeEntries(ctx).TransitionTimeEntries(transitionTimeEntries).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.TransitionTimeEntries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TransitionTimeEntries`: TransitionedTimeEntriesResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.TransitionTimeEntries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiTransitionTimeEntriesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transitionTimeEntries** | [**TransitionTimeEntries**](TransitionTimeEntries.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TransitionedTimeEntriesResponse**](TransitionedTimeEntriesResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateTimeEntry

> SingleTimeEntryResponse UpdateTimeEntry(ctx, id).UpdateTimeEntry(updateTimeEntry).XOrganizationId(xOrganizationId).Execute()

Update an unlocked time entry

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
	var updateTimeEntry openapiclient.UpdateTimeEntry
	if err := json.Unmarshal([]byte("{}"), &updateTimeEntry); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.UpdateTimeEntry(ctx, id).UpdateTimeEntry(updateTimeEntry).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.UpdateTimeEntry``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateTimeEntry`: SingleTimeEntryResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.UpdateTimeEntry`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiUpdateTimeEntryRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateTimeEntry** | [**UpdateTimeEntry**](UpdateTimeEntry.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SingleTimeEntryResponse**](SingleTimeEntryResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateTimeSettings

> TimeSettingsResponse UpdateTimeSettings(ctx).UpdateTimeSettings(updateTimeSettings).XOrganizationId(xOrganizationId).Execute()

Update workspace time tracking settings and defaults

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
	var updateTimeSettings openapiclient.UpdateTimeSettings
	if err := json.Unmarshal([]byte("{}"), &updateTimeSettings); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.UpdateTimeSettings(ctx).UpdateTimeSettings(updateTimeSettings).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.UpdateTimeSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateTimeSettings`: TimeSettingsResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.UpdateTimeSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiUpdateTimeSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateTimeSettings** | [**UpdateTimeSettings**](UpdateTimeSettings.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeSettingsResponse**](TimeSettingsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateTimeTags

> TimeTagsResponse UpdateTimeTags(ctx).UpdateTimeTags(updateTimeTags).XOrganizationId(xOrganizationId).Execute()

Replace the workspace's time tags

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
	var updateTimeTags openapiclient.UpdateTimeTags
	if err := json.Unmarshal([]byte("{\"tags\":[{\"billable\":true,\"id\":\"text\",\"name\":\"text\"}]}"), &updateTimeTags); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.UpdateTimeTags(ctx).UpdateTimeTags(updateTimeTags).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.UpdateTimeTags``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateTimeTags`: TimeTagsResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.UpdateTimeTags`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiUpdateTimeTagsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateTimeTags** | [**UpdateTimeTags**](UpdateTimeTags.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**TimeTagsResponse**](TimeTagsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpsertProjectBillingContract

> SingleProjectBillingContractResponse UpsertProjectBillingContract(ctx, projectId).UpsertProjectBillingContract(upsertProjectBillingContract).XOrganizationId(xOrganizationId).Execute()

Create or update a project's commercial billing contract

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
	projectId := "projectId_example" // string |
	var upsertProjectBillingContract openapiclient.UpsertProjectBillingContract
	if err := json.Unmarshal([]byte("{\"mode\":\"time_and_materials\"}"), &upsertProjectBillingContract); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TimeAPI.UpsertProjectBillingContract(ctx, projectId).UpsertProjectBillingContract(upsertProjectBillingContract).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TimeAPI.UpsertProjectBillingContract``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpsertProjectBillingContract`: SingleProjectBillingContractResponse
	fmt.Fprintf(os.Stdout, "Response from `TimeAPI.UpsertProjectBillingContract`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiUpsertProjectBillingContractRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **upsertProjectBillingContract** | [**UpsertProjectBillingContract**](UpsertProjectBillingContract.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SingleProjectBillingContractResponse**](SingleProjectBillingContractResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

