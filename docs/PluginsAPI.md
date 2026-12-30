# PluginsAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ChangeSharedPluginData**](PluginsAPI.md#changesharedplugindata) | **Patch** /v1/api/plugins/{id}/shared | Change what a project shares in one plugin
[**GetPlugin**](PluginsAPI.md#getplugin) | **Get** /v1/api/plugins/{id} | Read a plugin installation
[**GetPluginCatalogDetail**](PluginsAPI.md#getplugincatalogdetail) | **Get** /v1/api/plugins/catalog/detail | Read MCP Registry details and a public repository README
[**GetPluginContext**](PluginsAPI.md#getplugincontext) | **Get** /v1/api/plugins/context | Read bounded project summaries for plugin views
[**GetPublicPlugin**](PluginsAPI.md#getpublicplugin) | **Get** /v1/api/plugin-directory/{handle}/{slug} | Read a public plugin and its recent releases
[**GetPublishedPluginBundle**](PluginsAPI.md#getpublishedpluginbundle) | **Get** /v1/api/plugin-directory/{handle}/{slug}/bundle/{sha256} | Download the reviewed plugin by its SHA-256 digest
[**ImportPluginArchive**](PluginsAPI.md#importpluginarchive) | **Post** /v1/api/plugins/import-archive | Preview a standard plugin or Agent Skills ZIP
[**InstallPlugin**](PluginsAPI.md#installplugin) | **Post** /v1/api/plugins | Install a plugin with encrypted inputs
[**ListPluginCatalog**](PluginsAPI.md#listplugincatalog) | **Get** /v1/api/plugins/catalog | Browse official MCP Registry recipes
[**ListPluginReports**](PluginsAPI.md#listpluginreports) | **Get** /v1/api/plugins/reports | Read the most recent outcome of each project hook
[**ListPluginRuntime**](PluginsAPI.md#listpluginruntime) | **Get** /v1/api/plugins/runtime | List enabled plugin views, commands and themes
[**ListPluginSubmissions**](PluginsAPI.md#listpluginsubmissions) | **Get** /v1/api/plugin-submissions | Read your submissions and review feedback
[**ListPlugins**](PluginsAPI.md#listplugins) | **Get** /v1/api/plugins | List installed workspace plugins
[**ListPublicPlugins**](PluginsAPI.md#listpublicplugins) | **Get** /v1/api/plugin-directory | Browse published plugins and their authors
[**ListSharedPluginData**](PluginsAPI.md#listsharedplugindata) | **Get** /v1/api/plugins/shared | Read what the people of a project share in its plugins
[**PreviewPlugin**](PluginsAPI.md#previewplugin) | **Post** /v1/api/plugins/preview | Validate a plugin manifest without installing
[**RemovePlugin**](PluginsAPI.md#removeplugin) | **Delete** /v1/api/plugins/{id} | Remove a plugin from subsequent runs
[**SubmitPlugin**](PluginsAPI.md#submitplugin) | **Post** /v1/api/plugin-submissions | Submit a public plugin or an update for review
[**UpdatePlugin**](PluginsAPI.md#updateplugin) | **Patch** /v1/api/plugins/{id} | Update plugin setup, version or project availability
[**WithdrawPluginSubmission**](PluginsAPI.md#withdrawpluginsubmission) | **Delete** /v1/api/plugin-submissions/{id} | Withdraw your submission or published release



## ChangeSharedPluginData

> PluginShareResponse ChangeSharedPluginData(ctx, id).SharePluginData(sharePluginData).XOrganizationId(xOrganizationId).Execute()

Change what a project shares in one plugin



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
	var sharePluginData openapiclient.SharePluginData
	if err := json.Unmarshal([]byte("{\"changes\":{\"key\":\"text\"},\"projectId\":\"123e4567-e89b-42d3-a456-426614174000\"}"), &sharePluginData); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ChangeSharedPluginData(ctx, id).SharePluginData(sharePluginData).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ChangeSharedPluginData``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ChangeSharedPluginData`: PluginShareResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ChangeSharedPluginData`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiChangeSharedPluginDataRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **sharePluginData** | [**SharePluginData**](SharePluginData.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginShareResponse**](PluginShareResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPlugin

> PluginResponse GetPlugin(ctx, id).XOrganizationId(xOrganizationId).Execute()

Read a plugin installation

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
	resp, r, err := apiClient.PluginsAPI.GetPlugin(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.GetPlugin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPlugin`: PluginResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.GetPlugin`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetPluginRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginResponse**](PluginResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPluginCatalogDetail

> PluginCatalogDetailResponse GetPluginCatalogDetail(ctx).Name(name).Version(version).XOrganizationId(xOrganizationId).Execute()

Read MCP Registry details and a public repository README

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
	name := "name_example" // string | Canonical MCP Registry server name.
	version := "version_example" // string | Exact registry version or latest (default). (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.GetPluginCatalogDetail(ctx).Name(name).Version(version).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.GetPluginCatalogDetail``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPluginCatalogDetail`: PluginCatalogDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.GetPluginCatalogDetail`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetPluginCatalogDetailRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **string** | Canonical MCP Registry server name. |
 **version** | **string** | Exact registry version or latest (default). |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginCatalogDetailResponse**](PluginCatalogDetailResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPluginContext

> PluginContextResponse GetPluginContext(ctx).ProjectId(projectId).Reads(reads).XOrganizationId(xOrganizationId).Execute()

Read bounded project summaries for plugin views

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
	projectId := "projectId_example" // string | Project to read.
	reads := "reads_example" // string | Comma-separated list of project, cycles and tasks.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.GetPluginContext(ctx).ProjectId(projectId).Reads(reads).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.GetPluginContext``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPluginContext`: PluginContextResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.GetPluginContext`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetPluginContextRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Project to read. |
 **reads** | **string** | Comma-separated list of project, cycles and tasks. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginContextResponse**](PluginContextResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPublicPlugin

> DirectoryDetail GetPublicPlugin(ctx, handle, slug).Execute()

Read a public plugin and its recent releases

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
	handle := "handle_example" // string |
	slug := "slug_example" // string |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.GetPublicPlugin(ctx, handle, slug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.GetPublicPlugin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublicPlugin`: DirectoryDetail
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.GetPublicPlugin`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  |
**slug** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetPublicPluginRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**DirectoryDetail**](DirectoryDetail.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPublishedPluginBundle

> ManifestV2 GetPublishedPluginBundle(ctx, handle, slug, sha256).Execute()

Download the reviewed plugin by its SHA-256 digest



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
	handle := "handle_example" // string |
	slug := "slug_example" // string |
	sha256 := "sha256_example" // string |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.GetPublishedPluginBundle(ctx, handle, slug, sha256).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.GetPublishedPluginBundle``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublishedPluginBundle`: ManifestV2
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.GetPublishedPluginBundle`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  |
**slug** | **string** |  |
**sha256** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetPublishedPluginBundleRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**ManifestV2**](ManifestV2.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ImportPluginArchive

> PluginArchivePreviewResponse ImportPluginArchive(ctx).Body(body).XOrganizationId(xOrganizationId).Execute()

Preview a standard plugin or Agent Skills ZIP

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
	body := os.NewFile(1234, "some_file") // *os.File |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ImportPluginArchive(ctx).Body(body).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ImportPluginArchive``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ImportPluginArchive`: PluginArchivePreviewResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ImportPluginArchive`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiImportPluginArchiveRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | ***os.File** |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginArchivePreviewResponse**](PluginArchivePreviewResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/zip
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## InstallPlugin

> PluginResponse InstallPlugin(ctx).CreatePlugin(createPlugin).XOrganizationId(xOrganizationId).Execute()

Install a plugin with encrypted inputs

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
	var createPlugin openapiclient.CreatePlugin
	if err := json.Unmarshal([]byte("{\"inputs\":{\"key\":\"text\"},\"manifest\":{\"description\":\"text\",\"id\":\"text\",\"inputs\":[{\"key\":\"EUR\",\"label\":\"text\",\"required\":true,\"secret\":true}],\"mcpServers\":[{\"name\":\"text\",\"transport\":\"stdio\"}],\"name\":\"text\",\"schemaVersion\":1,\"skills\":[{\"files\":[{\"content\":\"text\",\"path\":\"text\"}],\"slug\":\"text\"}],\"version\":\"text\"},\"projectIds\":[\"123e4567-e89b-42d3-a456-426614174000\"]}"), &createPlugin); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.InstallPlugin(ctx).CreatePlugin(createPlugin).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.InstallPlugin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `InstallPlugin`: PluginResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.InstallPlugin`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiInstallPluginRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPlugin** | [**CreatePlugin**](CreatePlugin.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginResponse**](PluginResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPluginCatalog

> PluginCatalogResponse ListPluginCatalog(ctx).Search(search).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()

Browse official MCP Registry recipes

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
	search := "search_example" // string | Registry search text. (optional)
	cursor := "cursor_example" // string | Opaque next cursor paired with the same search. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ListPluginCatalog(ctx).Search(search).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ListPluginCatalog``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPluginCatalog`: PluginCatalogResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ListPluginCatalog`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPluginCatalogRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search** | **string** | Registry search text. |
 **cursor** | **string** | Opaque next cursor paired with the same search. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginCatalogResponse**](PluginCatalogResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPluginReports

> PluginReportsResponse ListPluginReports(ctx).ProjectId(projectId).XOrganizationId(xOrganizationId).Execute()

Read the most recent outcome of each project hook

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
	projectId := "projectId_example" // string | Project to inspect.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ListPluginReports(ctx).ProjectId(projectId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ListPluginReports``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPluginReports`: PluginReportsResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ListPluginReports`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPluginReportsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Project to inspect. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginReportsResponse**](PluginReportsResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPluginRuntime

> PluginListResponse ListPluginRuntime(ctx).ProjectId(projectId).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()

List enabled plugin views, commands and themes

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
	projectId := "projectId_example" // string | Include plugins enabled for this project. (optional)
	cursor := "cursor_example" // string | Cursor returned with the previous page. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ListPluginRuntime(ctx).ProjectId(projectId).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ListPluginRuntime``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPluginRuntime`: PluginListResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ListPluginRuntime`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPluginRuntimeRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Include plugins enabled for this project. |
 **cursor** | **string** | Cursor returned with the previous page. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginListResponse**](PluginListResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPluginSubmissions

> SubmissionPage ListPluginSubmissions(ctx).After(after).XOrganizationId(xOrganizationId).Execute()

Read your submissions and review feedback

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
	ctx := context.Background()
	after := "after_example" // string | Cursor returned with the previous page. (optional)

	configuration := openapiclient.NewConfiguration()
	configuration.AddDefaultHeader("Cookie", os.Getenv("HLIX_SESSION_COOKIE"))
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ListPluginSubmissions(ctx).After(after).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ListPluginSubmissions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPluginSubmissions`: SubmissionPage
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ListPluginSubmissions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPluginSubmissionsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **after** | **string** | Cursor returned with the previous page. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SubmissionPage**](SubmissionPage.md)

### Authorization

Signed-in user session; API keys are not accepted. Set `HLIX_SESSION_COOKIE` to the complete issued Cookie header.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPlugins

> PluginListResponse ListPlugins(ctx).ProjectId(projectId).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()

List installed workspace plugins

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
	projectId := "projectId_example" // string | Only enabled plugins available to this project. (optional)
	cursor := "cursor_example" // string | Cursor returned with the previous page. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ListPlugins(ctx).ProjectId(projectId).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ListPlugins``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPlugins`: PluginListResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ListPlugins`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPluginsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Only enabled plugins available to this project. |
 **cursor** | **string** | Cursor returned with the previous page. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginListResponse**](PluginListResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPublicPlugins

> DirectoryPage ListPublicPlugins(ctx).Handle(handle).Search(search).After(after).Execute()

Browse published plugins and their authors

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
	handle := "handle_example" // string | Only this publisher's plugins. (optional)
	search := "search_example" // string | Find a plugin, category or author. (optional)
	after := "after_example" // string | Cursor returned with the previous page. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ListPublicPlugins(ctx).Handle(handle).Search(search).After(after).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ListPublicPlugins``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPublicPlugins`: DirectoryPage
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ListPublicPlugins`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPublicPluginsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **string** | Only this publisher&#39;s plugins. |
 **search** | **string** | Find a plugin, category or author. |
 **after** | **string** | Cursor returned with the previous page. |

### Return type

[**DirectoryPage**](DirectoryPage.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSharedPluginData

> PluginSharedResponse ListSharedPluginData(ctx).ProjectId(projectId).XOrganizationId(xOrganizationId).Execute()

Read what the people of a project share in its plugins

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
	projectId := "projectId_example" // string | Project whose shared plugin data to read.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.ListSharedPluginData(ctx).ProjectId(projectId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.ListSharedPluginData``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSharedPluginData`: PluginSharedResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.ListSharedPluginData`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListSharedPluginDataRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **string** | Project whose shared plugin data to read. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginSharedResponse**](PluginSharedResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreviewPlugin

> PluginPreviewResponse PreviewPlugin(ctx).PreviewPlugin(previewPlugin).XOrganizationId(xOrganizationId).Execute()

Validate a plugin manifest without installing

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
	var previewPlugin openapiclient.PreviewPlugin
	if err := json.Unmarshal([]byte("{\"manifest\":{\"description\":\"text\",\"id\":\"text\",\"inputs\":[{\"key\":\"EUR\",\"label\":\"text\",\"required\":true,\"secret\":true}],\"mcpServers\":[{\"name\":\"text\",\"transport\":\"stdio\"}],\"name\":\"text\",\"schemaVersion\":1,\"skills\":[{\"files\":[{\"content\":\"text\",\"path\":\"text\"}],\"slug\":\"text\"}],\"version\":\"text\"}}"), &previewPlugin); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.PreviewPlugin(ctx).PreviewPlugin(previewPlugin).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.PreviewPlugin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewPlugin`: PluginPreviewResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.PreviewPlugin`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiPreviewPluginRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **previewPlugin** | [**PreviewPlugin**](PreviewPlugin.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginPreviewResponse**](PluginPreviewResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemovePlugin

> PluginRemoveResponse RemovePlugin(ctx, id).XOrganizationId(xOrganizationId).Execute()

Remove a plugin from subsequent runs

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
	resp, r, err := apiClient.PluginsAPI.RemovePlugin(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.RemovePlugin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemovePlugin`: PluginRemoveResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.RemovePlugin`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRemovePluginRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginRemoveResponse**](PluginRemoveResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SubmitPlugin

> SubmittedRelease SubmitPlugin(ctx).PluginSubmission(pluginSubmission).XOrganizationId(xOrganizationId).Execute()

Submit a public plugin or an update for review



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
	var pluginSubmission openapiclient.PluginSubmission
	if err := json.Unmarshal([]byte("{\"category\":\"Tools\",\"manifest\":{\"capabilities\":[\"theme:apply\"],\"description\":\"text\",\"executionTier\":\"data\",\"id\":\"text\",\"inputs\":[{\"key\":\"EUR\",\"label\":\"text\",\"required\":true,\"secret\":true}],\"mcpServers\":[{\"name\":\"text\",\"transport\":\"stdio\"}],\"name\":\"text\",\"schemaVersion\":2,\"skills\":[{\"files\":[{\"content\":\"text\",\"path\":\"text\"}],\"slug\":\"text\"}],\"version\":\"text\"},\"notes\":\"text\",\"overview\":\"text\",\"repository\":\"https://github.com/acme/plugins\"}"), &pluginSubmission); err != nil {
		panic(err)
	}

	configuration := openapiclient.NewConfiguration()
	configuration.AddDefaultHeader("Cookie", os.Getenv("HLIX_SESSION_COOKIE"))
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.SubmitPlugin(ctx).PluginSubmission(pluginSubmission).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.SubmitPlugin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SubmitPlugin`: SubmittedRelease
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.SubmitPlugin`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSubmitPluginRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pluginSubmission** | [**PluginSubmission**](PluginSubmission.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SubmittedRelease**](SubmittedRelease.md)

### Authorization

Signed-in user session; API keys are not accepted. Set `HLIX_SESSION_COOKIE` to the complete issued Cookie header.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePlugin

> PluginResponse UpdatePlugin(ctx, id).UpdatePlugin(updatePlugin).XOrganizationId(xOrganizationId).Execute()

Update plugin setup, version or project availability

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
	var updatePlugin openapiclient.UpdatePlugin
	if err := json.Unmarshal([]byte("{}"), &updatePlugin); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.UpdatePlugin(ctx, id).UpdatePlugin(updatePlugin).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.UpdatePlugin``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePlugin`: PluginResponse
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.UpdatePlugin`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiUpdatePluginRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePlugin** | [**UpdatePlugin**](UpdatePlugin.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PluginResponse**](PluginResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## WithdrawPluginSubmission

> SubmittedRelease WithdrawPluginSubmission(ctx, id).XOrganizationId(xOrganizationId).Execute()

Withdraw your submission or published release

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
	ctx := context.Background()
	id := "id_example" // string |

	configuration := openapiclient.NewConfiguration()
	configuration.AddDefaultHeader("Cookie", os.Getenv("HLIX_SESSION_COOKIE"))
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PluginsAPI.WithdrawPluginSubmission(ctx, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PluginsAPI.WithdrawPluginSubmission``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WithdrawPluginSubmission`: SubmittedRelease
	fmt.Fprintf(os.Stdout, "Response from `PluginsAPI.WithdrawPluginSubmission`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiWithdrawPluginSubmissionRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SubmittedRelease**](SubmittedRelease.md)

### Authorization

Signed-in user session; API keys are not accepted. Set `HLIX_SESSION_COOKIE` to the complete issued Cookie header.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

