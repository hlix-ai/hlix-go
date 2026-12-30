# LocalMirrorsAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**EnqueueLocalMirrorSteer**](LocalMirrorsAPI.md#enqueuelocalmirrorsteer) | **Post** /v1/api/local-mirrors/{id}/steer | Queue a teammate message for an opted-in local mirror
[**GetLocalMirrorDetail**](LocalMirrorsAPI.md#getlocalmirrordetail) | **Get** /v1/api/local-mirrors/{id} | Read one local mirror with tier-appropriate transcript tail and recent steers
[**ListLocalMirrors**](LocalMirrorsAPI.md#listlocalmirrors) | **Get** /v1/api/local-mirrors | List active opted-in local device mirrors for a project
[**ListPendingLocalMirrorSteers**](LocalMirrorsAPI.md#listpendinglocalmirrorsteers) | **Get** /v1/api/local-mirrors/{id}/steers/pending | List pending teammate messages waiting for pickup by the owning device
[**ResolveLocalMirrorSteer**](LocalMirrorsAPI.md#resolvelocalmirrorsteer) | **Post** /v1/api/local-mirrors/{id}/steers/{steerId}/resolve | Record the on-device DeviceAuthority outcome for a queued message
[**UpsertLocalMirror**](LocalMirrorsAPI.md#upsertlocalmirror) | **Put** /v1/api/local-mirrors/{id} | Upsert or purge an owned local device mirror snapshot



## EnqueueLocalMirrorSteer

> LocalMirrorSteerResponse EnqueueLocalMirrorSteer(ctx, id).EnqueueLocalMirrorSteer(enqueueLocalMirrorSteer).XOrganizationId(xOrganizationId).Execute()

Queue a teammate message for an opted-in local mirror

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
	var enqueueLocalMirrorSteer openapiclient.EnqueueLocalMirrorSteer
	if err := json.Unmarshal([]byte("{\"message\":\"text\",\"operationId\":\"text\"}"), &enqueueLocalMirrorSteer); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LocalMirrorsAPI.EnqueueLocalMirrorSteer(ctx, id).EnqueueLocalMirrorSteer(enqueueLocalMirrorSteer).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LocalMirrorsAPI.EnqueueLocalMirrorSteer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EnqueueLocalMirrorSteer`: LocalMirrorSteerResponse
	fmt.Fprintf(os.Stdout, "Response from `LocalMirrorsAPI.EnqueueLocalMirrorSteer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiEnqueueLocalMirrorSteerRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **enqueueLocalMirrorSteer** | [**EnqueueLocalMirrorSteer**](EnqueueLocalMirrorSteer.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**LocalMirrorSteerResponse**](LocalMirrorSteerResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLocalMirrorDetail

> LocalMirrorDetailResponse GetLocalMirrorDetail(ctx, id).AfterSeq(afterSeq).Limit(limit).XOrganizationId(xOrganizationId).Execute()

Read one local mirror with tier-appropriate transcript tail and recent steers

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
	afterSeq := "afterSeq_example" // string | Return entries strictly after this sequence number. (optional)
	limit := "limit_example" // string | Maximum number of transcript entries returned (1..100). (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LocalMirrorsAPI.GetLocalMirrorDetail(ctx, id).AfterSeq(afterSeq).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LocalMirrorsAPI.GetLocalMirrorDetail``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLocalMirrorDetail`: LocalMirrorDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `LocalMirrorsAPI.GetLocalMirrorDetail`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetLocalMirrorDetailRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **afterSeq** | **string** | Return entries strictly after this sequence number. |
 **limit** | **string** | Maximum number of transcript entries returned (1..100). |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**LocalMirrorDetailResponse**](LocalMirrorDetailResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListLocalMirrors

> LocalMirrorsListResponse ListLocalMirrors(ctx).ProjectId(projectId).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List active opted-in local device mirrors for a project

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
	projectId := "projectId_example" // string | Project identifier to list local mirrors for.
	limit := "limit_example" // string | Maximum number of mirrors returned (1..50). (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LocalMirrorsAPI.ListLocalMirrors(ctx).ProjectId(projectId).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LocalMirrorsAPI.ListLocalMirrors``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListLocalMirrors`: LocalMirrorsListResponse
	fmt.Fprintf(os.Stdout, "Response from `LocalMirrorsAPI.ListLocalMirrors`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListLocalMirrorsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Project identifier to list local mirrors for. |
 **limit** | **string** | Maximum number of mirrors returned (1..50). |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**LocalMirrorsListResponse**](LocalMirrorsListResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPendingLocalMirrorSteers

> LocalMirrorPendingSteersResponse ListPendingLocalMirrorSteers(ctx, id).XOrganizationId(xOrganizationId).Execute()

List pending teammate messages waiting for pickup by the owning device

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
	resp, r, err := apiClient.LocalMirrorsAPI.ListPendingLocalMirrorSteers(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LocalMirrorsAPI.ListPendingLocalMirrorSteers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPendingLocalMirrorSteers`: LocalMirrorPendingSteersResponse
	fmt.Fprintf(os.Stdout, "Response from `LocalMirrorsAPI.ListPendingLocalMirrorSteers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListPendingLocalMirrorSteersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**LocalMirrorPendingSteersResponse**](LocalMirrorPendingSteersResponse.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResolveLocalMirrorSteer

> LocalMirrorSteerResponse ResolveLocalMirrorSteer(ctx, id, steerId).ResolveLocalMirrorSteer(resolveLocalMirrorSteer).XOrganizationId(xOrganizationId).Execute()

Record the on-device DeviceAuthority outcome for a queued message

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
	steerId := "steerId_example" // string |
	var resolveLocalMirrorSteer openapiclient.ResolveLocalMirrorSteer
	if err := json.Unmarshal([]byte("{\"status\":\"delivered\"}"), &resolveLocalMirrorSteer); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LocalMirrorsAPI.ResolveLocalMirrorSteer(ctx, id, steerId).ResolveLocalMirrorSteer(resolveLocalMirrorSteer).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LocalMirrorsAPI.ResolveLocalMirrorSteer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ResolveLocalMirrorSteer`: LocalMirrorSteerResponse
	fmt.Fprintf(os.Stdout, "Response from `LocalMirrorsAPI.ResolveLocalMirrorSteer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**steerId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiResolveLocalMirrorSteerRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **resolveLocalMirrorSteer** | [**ResolveLocalMirrorSteer**](ResolveLocalMirrorSteer.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**LocalMirrorSteerResponse**](LocalMirrorSteerResponse.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpsertLocalMirror

> LocalMirrorUpsertResponse UpsertLocalMirror(ctx, id).UpsertLocalMirror(upsertLocalMirror).XOrganizationId(xOrganizationId).Execute()

Upsert or purge an owned local device mirror snapshot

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
	var upsertLocalMirror openapiclient.UpsertLocalMirror
	if err := json.Unmarshal([]byte("{\"deviceId\":\"text\",\"projectId\":\"text\",\"visibilityTier\":\"off\"}"), &upsertLocalMirror); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LocalMirrorsAPI.UpsertLocalMirror(ctx, id).UpsertLocalMirror(upsertLocalMirror).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LocalMirrorsAPI.UpsertLocalMirror``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpsertLocalMirror`: LocalMirrorUpsertResponse
	fmt.Fprintf(os.Stdout, "Response from `LocalMirrorsAPI.UpsertLocalMirror`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiUpsertLocalMirrorRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **upsertLocalMirror** | [**UpsertLocalMirror**](UpsertLocalMirror.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**LocalMirrorUpsertResponse**](LocalMirrorUpsertResponse.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

