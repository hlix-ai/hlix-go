# ModelConfigAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ClearAiSettings**](ModelConfigAPI.md#clearaisettings) | **Delete** /v1/api/model-config/{slot} | Clear one workspace settings group
[**ClearMediaSettings**](ModelConfigAPI.md#clearmediasettings) | **Delete** /v1/api/model-config/media | Clear the workspace&#39;s media slot
[**ClearProjectAiSettings**](ModelConfigAPI.md#clearprojectaisettings) | **Delete** /v1/api/model-config/projects/{projectId}/{slot} | Clear a project&#39;s override of one settings group
[**ClearProjectMediaSettings**](ModelConfigAPI.md#clearprojectmediasettings) | **Delete** /v1/api/model-config/projects/{projectId}/media | Clear a project&#39;s override of the media slot
[**GetMediaSettings**](ModelConfigAPI.md#getmediasettings) | **Get** /v1/api/model-config/media | Read the workspace&#39;s media slot
[**GetResolvedAiSettings**](ModelConfigAPI.md#getresolvedaisettings) | **Get** /v1/api/model-config/resolved | Resolve the workspace&#39;s AI settings, with provenance
[**GetResolvedProjectAiSettings**](ModelConfigAPI.md#getresolvedprojectaisettings) | **Get** /v1/api/model-config/projects/{projectId}/resolved | Resolve a project&#39;s AI settings, with provenance
[**ListAiSettings**](ModelConfigAPI.md#listaisettings) | **Get** /v1/api/model-config | List the workspace&#39;s AI settings rows
[**ListModelCatalog**](ModelConfigAPI.md#listmodelcatalog) | **Get** /v1/api/model-config/catalog | List the models a picker offers: thinking models, or the media models of one capability
[**SetAiSettings**](ModelConfigAPI.md#setaisettings) | **Put** /v1/api/model-config/{slot} | Set one workspace settings group
[**SetMediaSettings**](ModelConfigAPI.md#setmediasettings) | **Put** /v1/api/model-config/media | Set the workspace&#39;s media slot
[**SetProjectAiSettings**](ModelConfigAPI.md#setprojectaisettings) | **Put** /v1/api/model-config/projects/{projectId}/{slot} | Set a project&#39;s override of one settings group
[**SetProjectMediaSettings**](ModelConfigAPI.md#setprojectmediasettings) | **Put** /v1/api/model-config/projects/{projectId}/media | Set a project&#39;s override of the media slot



## ClearAiSettings

> DeletedAck ClearAiSettings(ctx, slot).XOrganizationId(xOrganizationId).Execute()

Clear one workspace settings group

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
	slot := "slot_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModelConfigAPI.ClearAiSettings(ctx, slot).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.ClearAiSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClearAiSettings`: DeletedAck
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.ClearAiSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slot** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiClearAiSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**DeletedAck**](DeletedAck.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ClearMediaSettings

> DeletedAck ClearMediaSettings(ctx).XOrganizationId(xOrganizationId).Execute()

Clear the workspace's media slot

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
	resp, r, err := apiClient.ModelConfigAPI.ClearMediaSettings(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.ClearMediaSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClearMediaSettings`: DeletedAck
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.ClearMediaSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiClearMediaSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**DeletedAck**](DeletedAck.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ClearProjectAiSettings

> DeletedAck ClearProjectAiSettings(ctx, projectId, slot).XOrganizationId(xOrganizationId).Execute()

Clear a project's override of one settings group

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
	slot := "slot_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModelConfigAPI.ClearProjectAiSettings(ctx, projectId, slot).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.ClearProjectAiSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClearProjectAiSettings`: DeletedAck
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.ClearProjectAiSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** |  |
**slot** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiClearProjectAiSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**DeletedAck**](DeletedAck.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ClearProjectMediaSettings

> DeletedAck ClearProjectMediaSettings(ctx, projectId).XOrganizationId(xOrganizationId).Execute()

Clear a project's override of the media slot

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
	resp, r, err := apiClient.ModelConfigAPI.ClearProjectMediaSettings(ctx, projectId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.ClearProjectMediaSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClearProjectMediaSettings`: DeletedAck
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.ClearProjectMediaSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiClearProjectMediaSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**DeletedAck**](DeletedAck.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMediaSettings

> WorkspaceMediaSettings GetMediaSettings(ctx).XOrganizationId(xOrganizationId).Execute()

Read the workspace's media slot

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
	resp, r, err := apiClient.ModelConfigAPI.GetMediaSettings(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.GetMediaSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMediaSettings`: WorkspaceMediaSettings
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.GetMediaSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetMediaSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**WorkspaceMediaSettings**](WorkspaceMediaSettings.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetResolvedAiSettings

> ResolvedSettings GetResolvedAiSettings(ctx).XOrganizationId(xOrganizationId).Execute()

Resolve the workspace's AI settings, with provenance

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
	resp, r, err := apiClient.ModelConfigAPI.GetResolvedAiSettings(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.GetResolvedAiSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetResolvedAiSettings`: ResolvedSettings
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.GetResolvedAiSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetResolvedAiSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ResolvedSettings**](ResolvedSettings.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetResolvedProjectAiSettings

> ResolvedSettings GetResolvedProjectAiSettings(ctx, projectId).XOrganizationId(xOrganizationId).Execute()

Resolve a project's AI settings, with provenance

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
	resp, r, err := apiClient.ModelConfigAPI.GetResolvedProjectAiSettings(ctx, projectId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.GetResolvedProjectAiSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetResolvedProjectAiSettings`: ResolvedSettings
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.GetResolvedProjectAiSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetResolvedProjectAiSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ResolvedSettings**](ResolvedSettings.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAiSettings

> []CoreSettingsRow ListAiSettings(ctx).XOrganizationId(xOrganizationId).Execute()

List the workspace's AI settings rows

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
	resp, r, err := apiClient.ModelConfigAPI.ListAiSettings(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.ListAiSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAiSettings`: []CoreSettingsRow
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.ListAiSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListAiSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]CoreSettingsRow**](CoreSettingsRow.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListModelCatalog

> ModelCatalog ListModelCatalog(ctx).Makes(makes).StartsFrom(startsFrom).ProjectId(projectId).Coder(coder).XOrganizationId(xOrganizationId).Execute()

List the models a picker offers: thinking models, or the media models of one capability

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
	makes := "makes_example" // string | `text` (the default: tool-capable chat models), or a media capability: `video`, `image`, `speech` or `music`. Media rows carry `makes`, `media` (what it starts from, its limits and its unit price) and `recommended` from the hlix policy. (optional)
	startsFrom := "startsFrom_example" // string | What the work starts from (`image`, `first_last_frame`, `reference_images`, `sound`): each row then carries `fit`, `{ usable: true }` or `{ usable: false, reason }`. (optional)
	projectId := "projectId_example" // string | A project whose cost cap applies: a media model whose dearest call exceeds what the cap leaves is `above_cost_cap`. (optional)
	coder := "coder_example" // string | The thinking list for the cycle's harness on Hlix credits: `hlix` (the default, and the project manager's) offers the models the hlix harness runs, a family by its alias; an outside harness (`codex`, `opencode`, ...) offers every model the AI proxy serves it. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModelConfigAPI.ListModelCatalog(ctx).Makes(makes).StartsFrom(startsFrom).ProjectId(projectId).Coder(coder).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.ListModelCatalog``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListModelCatalog`: ModelCatalog
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.ListModelCatalog`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListModelCatalogRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **makes** | **string** | &#x60;text&#x60; (the default: tool-capable chat models), or a media capability: &#x60;video&#x60;, &#x60;image&#x60;, &#x60;speech&#x60; or &#x60;music&#x60;. Media rows carry &#x60;makes&#x60;, &#x60;media&#x60; (what it starts from, its limits and its unit price) and &#x60;recommended&#x60; from the hlix policy. |
 **startsFrom** | **string** | What the work starts from (&#x60;image&#x60;, &#x60;first_last_frame&#x60;, &#x60;reference_images&#x60;, &#x60;sound&#x60;): each row then carries &#x60;fit&#x60;, &#x60;{ usable: true }&#x60; or &#x60;{ usable: false, reason }&#x60;. |
 **projectId** | **string** | A project whose cost cap applies: a media model whose dearest call exceeds what the cap leaves is &#x60;above_cost_cap&#x60;. |
 **coder** | **string** | The thinking list for the cycle&#39;s harness on Hlix credits: &#x60;hlix&#x60; (the default, and the project manager&#39;s) offers the models the hlix harness runs, a family by its alias; an outside harness (&#x60;codex&#x60;, &#x60;opencode&#x60;, ...) offers every model the AI proxy serves it. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ModelCatalog**](ModelCatalog.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetAiSettings

> CoreSettingsRow SetAiSettings(ctx, slot).UpsertSettings(upsertSettings).XOrganizationId(xOrganizationId).Execute()

Set one workspace settings group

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
	slot := "slot_example" // string |
	var upsertSettings openapiclient.UpsertSettings
	if err := json.Unmarshal([]byte("{}"), &upsertSettings); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModelConfigAPI.SetAiSettings(ctx, slot).UpsertSettings(upsertSettings).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.SetAiSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetAiSettings`: CoreSettingsRow
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.SetAiSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slot** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSetAiSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **upsertSettings** | [**UpsertSettings**](UpsertSettings.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**CoreSettingsRow**](CoreSettingsRow.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetMediaSettings

> MediaSettingsRow SetMediaSettings(ctx).MediaSettings(mediaSettings).XOrganizationId(xOrganizationId).Execute()

Set the workspace's media slot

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
	var mediaSettings openapiclient.MediaSettings
	if err := json.Unmarshal([]byte("{}"), &mediaSettings); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModelConfigAPI.SetMediaSettings(ctx).MediaSettings(mediaSettings).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.SetMediaSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetMediaSettings`: MediaSettingsRow
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.SetMediaSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSetMediaSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mediaSettings** | [**MediaSettings**](MediaSettings.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**MediaSettingsRow**](MediaSettingsRow.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetProjectAiSettings

> CoreSettingsRow SetProjectAiSettings(ctx, projectId, slot).UpsertSettings(upsertSettings).XOrganizationId(xOrganizationId).Execute()

Set a project's override of one settings group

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
	slot := "slot_example" // string |
	var upsertSettings openapiclient.UpsertSettings
	if err := json.Unmarshal([]byte("{}"), &upsertSettings); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModelConfigAPI.SetProjectAiSettings(ctx, projectId, slot).UpsertSettings(upsertSettings).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.SetProjectAiSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetProjectAiSettings`: CoreSettingsRow
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.SetProjectAiSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** |  |
**slot** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSetProjectAiSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **upsertSettings** | [**UpsertSettings**](UpsertSettings.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**CoreSettingsRow**](CoreSettingsRow.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetProjectMediaSettings

> MediaSettingsRow SetProjectMediaSettings(ctx, projectId).ProjectMediaSettings(projectMediaSettings).XOrganizationId(xOrganizationId).Execute()

Set a project's override of the media slot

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
	var projectMediaSettings openapiclient.ProjectMediaSettings
	if err := json.Unmarshal([]byte("{}"), &projectMediaSettings); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModelConfigAPI.SetProjectMediaSettings(ctx, projectId).ProjectMediaSettings(projectMediaSettings).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelConfigAPI.SetProjectMediaSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetProjectMediaSettings`: MediaSettingsRow
	fmt.Fprintf(os.Stdout, "Response from `ModelConfigAPI.SetProjectMediaSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSetProjectMediaSettingsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectMediaSettings** | [**ProjectMediaSettings**](ProjectMediaSettings.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**MediaSettingsRow**](MediaSettingsRow.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

