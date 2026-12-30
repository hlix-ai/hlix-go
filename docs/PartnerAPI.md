# PartnerAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AcceptPartnerAppOffer**](PartnerAPI.md#acceptpartnerappoffer) | **Post** /v1/api/partner-app/requests/{id}/offer/accept | Accept the offer of a request: work starts
[**CreatePartnerApp**](PartnerAPI.md#createpartnerapp) | **Post** /v1/api/partner/apps | Create an app with its test keys
[**CreatePartnerWorkspace**](PartnerAPI.md#createpartnerworkspace) | **Post** /v1/api/partner/workspace | Create a partner workspace for the signed-in user, who becomes its owner
[**DeclinePartnerAppOffer**](PartnerAPI.md#declinepartnerappoffer) | **Post** /v1/api/partner-app/requests/{id}/offer/decline | Decline the offer of a request: the request ends and nothing runs
[**DeletePartnerApp**](PartnerAPI.md#deletepartnerapp) | **Delete** /v1/api/partner/apps/{id} | Delete an app and its test and live keys
[**DisconnectPartnerConnection**](PartnerAPI.md#disconnectpartnerconnection) | **Delete** /v1/api/partner-connections/{id} | Disconnect one agent from a partner app
[**DownloadPartnerAppRequestFile**](PartnerAPI.md#downloadpartnerapprequestfile) | **Get** /v1/api/partner-app/requests/{id}/files/{fileId} | Download one file of a finished delivery
[**GetPartnerApp**](PartnerAPI.md#getpartnerapp) | **Get** /v1/api/partner/apps/{id} | Read an app and its modes
[**GetPartnerAppEvent**](PartnerAPI.md#getpartnerappevent) | **Get** /v1/api/partner/apps/{id}/events/{eventId} | Read one event
[**GetPartnerAppRequest**](PartnerAPI.md#getpartnerapprequest) | **Get** /v1/api/partner-app/requests/{id} | Read a request and its delivery
[**GetPartnerAppStats**](PartnerAPI.md#getpartnerappstats) | **Get** /v1/api/partner/apps/{id}/stats | Read the numbers of one app
[**GetPartnerWorkspace**](PartnerAPI.md#getpartnerworkspace) | **Get** /v1/api/partner/workspace | Read the partner workspace profile and the program limits
[**ListPartnerAppConnections**](PartnerAPI.md#listpartnerappconnections) | **Get** /v1/api/partner/apps/{id}/connections | Read how many agents are connected to an app in one mode, and one page of them
[**ListPartnerAppEvents**](PartnerAPI.md#listpartnerappevents) | **Get** /v1/api/partner/apps/{id}/events | List the events sent to an app
[**ListPartnerAppGrantedConnections**](PartnerAPI.md#listpartnerappgrantedconnections) | **Get** /v1/api/partner-app/connections | List the agents a person connected to your app
[**ListPartnerApps**](PartnerAPI.md#listpartnerapps) | **Get** /v1/api/partner/apps | List the workspace&#39;s apps
[**ListPartnerConnections**](PartnerAPI.md#listpartnerconnections) | **Get** /v1/api/partner-connections | List the partner apps that hold this workspace&#39;s agents
[**MarkPartnerSignup**](PartnerAPI.md#markpartnersignup) | **Post** /v1/api/partner/signup | Record that the signed-in person with no workspace signed up as a partner
[**RemovePartnerAppConnection**](PartnerAPI.md#removepartnerappconnection) | **Delete** /v1/api/partner-app/connections/{id} | Drop one agent: the connection ends and requests to it are refused
[**RequestPartnerLiveAccess**](PartnerAPI.md#requestpartnerliveaccess) | **Post** /v1/api/partner/apps/{id}/live-access | Apply for live access for one app
[**ResendPartnerAppEvent**](PartnerAPI.md#resendpartnerappevent) | **Post** /v1/api/partner/apps/{id}/events/{eventId}/send | Send an event again now, with the same event id and body, whatever its status
[**RotatePartnerClientSecret**](PartnerAPI.md#rotatepartnerclientsecret) | **Post** /v1/api/partner/apps/{id}/{mode}/client-secret | Rotate the client secret of one mode
[**RotatePartnerEventSecret**](PartnerAPI.md#rotatepartnereventsecret) | **Post** /v1/api/partner/apps/{id}/{mode}/event-secret | Rotate the event signing secret of one mode
[**SendPartnerAppRequest**](PartnerAPI.md#sendpartnerapprequest) | **Post** /v1/api/partner-app/requests | Send a request to a connected agent
[**SendPartnerAppTestEvent**](PartnerAPI.md#sendpartnerapptestevent) | **Post** /v1/api/partner/apps/{id}/{mode}/test-event | Send a test event
[**SetPartnerEventUrl**](PartnerAPI.md#setpartnereventurl) | **Put** /v1/api/partner/apps/{id}/{mode}/event-url | Set or clear the event URL of one mode
[**SetPartnerReturnUrls**](PartnerAPI.md#setpartnerreturnurls) | **Put** /v1/api/partner/apps/{id}/{mode}/return-urls | Replace the return URLs of one mode (test or live)
[**UpdatePartnerApp**](PartnerAPI.md#updatepartnerapp) | **Patch** /v1/api/partner/apps/{id} | Change an app&#39;s name, type or description
[**UpdatePartnerAppRequest**](PartnerAPI.md#updatepartnerapprequest) | **Post** /v1/api/partner-app/requests/{id}/updates | Add to a request already sent: a change, a comment or a revision



## AcceptPartnerAppOffer

> PartnerAppRequestProgress AcceptPartnerAppOffer(ctx, id).PartnerAppOfferAccept(partnerAppOfferAccept).Execute()

Accept the offer of a request: work starts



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
	var partnerAppOfferAccept openapiclient.PartnerAppOfferAccept
	if err := json.Unmarshal([]byte("{\"revision\":1}"), &partnerAppOfferAccept); err != nil {
		panic(err)
	}

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.AcceptPartnerAppOffer(ctx, id).PartnerAppOfferAccept(partnerAppOfferAccept).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.AcceptPartnerAppOffer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AcceptPartnerAppOffer`: PartnerAppRequestProgress
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.AcceptPartnerAppOffer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiAcceptPartnerAppOfferRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **partnerAppOfferAccept** | [**PartnerAppOfferAccept**](PartnerAppOfferAccept.md) |  |

### Return type

[**PartnerAppRequestProgress**](PartnerAppRequestProgress.md)

### Authorization

[partnerAppToken](../README.md#partnerAppToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreatePartnerApp

> PartnerCreatedApp CreatePartnerApp(ctx).CreatePartnerApp(createPartnerApp).XOrganizationId(xOrganizationId).Execute()

Create an app with its test keys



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
	var createPartnerApp openapiclient.CreatePartnerApp
	if err := json.Unmarshal([]byte("{\"name\":\"text\",\"type\":\"marketplace\"}"), &createPartnerApp); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.CreatePartnerApp(ctx).CreatePartnerApp(createPartnerApp).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.CreatePartnerApp``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePartnerApp`: PartnerCreatedApp
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.CreatePartnerApp`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreatePartnerAppRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPartnerApp** | [**CreatePartnerApp**](CreatePartnerApp.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerCreatedApp**](PartnerCreatedApp.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreatePartnerWorkspace

> PartnerWorkspace CreatePartnerWorkspace(ctx).CreatePartnerWorkspace(createPartnerWorkspace).XOrganizationId(xOrganizationId).Execute()

Create a partner workspace for the signed-in user, who becomes its owner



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
	var createPartnerWorkspace openapiclient.CreatePartnerWorkspace
	if err := json.Unmarshal([]byte("{\"name\":\"text\",\"partnerType\":\"marketplace\"}"), &createPartnerWorkspace); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.CreatePartnerWorkspace(ctx).CreatePartnerWorkspace(createPartnerWorkspace).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.CreatePartnerWorkspace``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePartnerWorkspace`: PartnerWorkspace
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.CreatePartnerWorkspace`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreatePartnerWorkspaceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPartnerWorkspace** | [**CreatePartnerWorkspace**](CreatePartnerWorkspace.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerWorkspace**](PartnerWorkspace.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeclinePartnerAppOffer

> PartnerAppRequestProgress DeclinePartnerAppOffer(ctx, id).Execute()

Decline the offer of a request: the request ends and nothing runs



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.DeclinePartnerAppOffer(ctx, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.DeclinePartnerAppOffer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeclinePartnerAppOffer`: PartnerAppRequestProgress
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.DeclinePartnerAppOffer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDeclinePartnerAppOfferRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerAppRequestProgress**](PartnerAppRequestProgress.md)

### Authorization

[partnerAppToken](../README.md#partnerAppToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeletePartnerApp

> PartnerAppDeleted DeletePartnerApp(ctx, id).XOrganizationId(xOrganizationId).Execute()

Delete an app and its test and live keys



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
	resp, r, err := apiClient.PartnerAPI.DeletePartnerApp(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.DeletePartnerApp``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeletePartnerApp`: PartnerAppDeleted
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.DeletePartnerApp`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDeletePartnerAppRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerAppDeleted**](PartnerAppDeleted.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DisconnectPartnerConnection

> PartnerConnectionRemoved DisconnectPartnerConnection(ctx, id).XOrganizationId(xOrganizationId).Execute()

Disconnect one agent from a partner app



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
	resp, r, err := apiClient.PartnerAPI.DisconnectPartnerConnection(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.DisconnectPartnerConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DisconnectPartnerConnection`: PartnerConnectionRemoved
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.DisconnectPartnerConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDisconnectPartnerConnectionRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerConnectionRemoved**](PartnerConnectionRemoved.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DownloadPartnerAppRequestFile

> *os.File DownloadPartnerAppRequestFile(ctx, id, fileId).Execute()

Download one file of a finished delivery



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
	fileId := "fileId_example" // string |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.DownloadPartnerAppRequestFile(ctx, id, fileId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.DownloadPartnerAppRequestFile``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DownloadPartnerAppRequestFile`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.DownloadPartnerAppRequestFile`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**fileId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDownloadPartnerAppRequestFileRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

`*os.File`

### Authorization

[partnerAppToken](../README.md#partnerAppToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerApp

> PartnerApp GetPartnerApp(ctx, id).XOrganizationId(xOrganizationId).Execute()

Read an app and its modes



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
	resp, r, err := apiClient.PartnerAPI.GetPartnerApp(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.GetPartnerApp``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerApp`: PartnerApp
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.GetPartnerApp`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetPartnerAppRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerApp**](PartnerApp.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerAppEvent

> PartnerEventDetail GetPartnerAppEvent(ctx, id, eventId).XOrganizationId(xOrganizationId).Execute()

Read one event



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
	eventId := "eventId_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.GetPartnerAppEvent(ctx, id, eventId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.GetPartnerAppEvent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerAppEvent`: PartnerEventDetail
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.GetPartnerAppEvent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**eventId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetPartnerAppEventRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerEventDetail**](PartnerEventDetail.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerAppRequest

> PartnerAppRequestProgress GetPartnerAppRequest(ctx, id).Execute()

Read a request and its delivery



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.GetPartnerAppRequest(ctx, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.GetPartnerAppRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerAppRequest`: PartnerAppRequestProgress
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.GetPartnerAppRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetPartnerAppRequestRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerAppRequestProgress**](PartnerAppRequestProgress.md)

### Authorization

[partnerAppToken](../README.md#partnerAppToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerAppStats

> PartnerStats GetPartnerAppStats(ctx, id).Mode(mode).XOrganizationId(xOrganizationId).Execute()

Read the numbers of one app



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
	mode := "mode_example" // string | test (default) or live. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.GetPartnerAppStats(ctx, id).Mode(mode).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.GetPartnerAppStats``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerAppStats`: PartnerStats
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.GetPartnerAppStats`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetPartnerAppStatsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **mode** | **string** | test (default) or live. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerStats**](PartnerStats.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerWorkspace

> PartnerWorkspace GetPartnerWorkspace(ctx).XOrganizationId(xOrganizationId).Execute()

Read the partner workspace profile and the program limits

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
	resp, r, err := apiClient.PartnerAPI.GetPartnerWorkspace(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.GetPartnerWorkspace``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerWorkspace`: PartnerWorkspace
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.GetPartnerWorkspace`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetPartnerWorkspaceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerWorkspace**](PartnerWorkspace.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerAppConnections

> PartnerPortalConnections ListPartnerAppConnections(ctx, id).Mode(mode).Limit(limit).After(after).XOrganizationId(xOrganizationId).Execute()

Read how many agents are connected to an app in one mode, and one page of them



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
	mode := "mode_example" // string | test (default) or live. (optional)
	limit := "limit_example" // string | A page of 1 to 100 (default 25). (optional)
	after := "after_example" // string | The cursor the previous page returned as next. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.ListPartnerAppConnections(ctx, id).Mode(mode).Limit(limit).After(after).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.ListPartnerAppConnections``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerAppConnections`: PartnerPortalConnections
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.ListPartnerAppConnections`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListPartnerAppConnectionsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **mode** | **string** | test (default) or live. |
 **limit** | **string** | A page of 1 to 100 (default 25). |
 **after** | **string** | The cursor the previous page returned as next. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerPortalConnections**](PartnerPortalConnections.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerAppEvents

> PartnerEventList ListPartnerAppEvents(ctx, id).Mode(mode).Status(status).Type_(type_).Limit(limit).After(after).XOrganizationId(xOrganizationId).Execute()

List the events sent to an app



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
	mode := "mode_example" // string | test (default) or live. (optional)
	status := "status_example" // string | pending, delivered, failed or expired. (optional)
	type_ := "type__example" // string | One event type, such as request.delivered. (optional)
	limit := "limit_example" // string | A page of 1 to 100 (default 25). (optional)
	after := "after_example" // string | The cursor the previous page returned as next. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.ListPartnerAppEvents(ctx, id).Mode(mode).Status(status).Type_(type_).Limit(limit).After(after).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.ListPartnerAppEvents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerAppEvents`: PartnerEventList
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.ListPartnerAppEvents`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListPartnerAppEventsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **mode** | **string** | test (default) or live. |
 **status** | **string** | pending, delivered, failed or expired. |
 **type_** | **string** | One event type, such as request.delivered. |
 **limit** | **string** | A page of 1 to 100 (default 25). |
 **after** | **string** | The cursor the previous page returned as next. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerEventList**](PartnerEventList.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerAppGrantedConnections

> PartnerConnectionList ListPartnerAppGrantedConnections(ctx).Execute()

List the agents a person connected to your app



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.ListPartnerAppGrantedConnections(ctx).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.ListPartnerAppGrantedConnections``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerAppGrantedConnections`: PartnerConnectionList
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.ListPartnerAppGrantedConnections`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Pass optional parameters through the `apiListPartnerAppGrantedConnectionsRequest` request builder.


### Return type

[**PartnerConnectionList**](PartnerConnectionList.md)

### Authorization

[partnerAppToken](../README.md#partnerAppToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerApps

> PartnerAppList ListPartnerApps(ctx).XOrganizationId(xOrganizationId).Execute()

List the workspace's apps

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
	resp, r, err := apiClient.PartnerAPI.ListPartnerApps(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.ListPartnerApps``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerApps`: PartnerAppList
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.ListPartnerApps`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPartnerAppsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerAppList**](PartnerAppList.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerConnections

> PartnerWorkspaceConnections ListPartnerConnections(ctx).XOrganizationId(xOrganizationId).Execute()

List the partner apps that hold this workspace's agents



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
	resp, r, err := apiClient.PartnerAPI.ListPartnerConnections(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.ListPartnerConnections``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerConnections`: PartnerWorkspaceConnections
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.ListPartnerConnections`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListPartnerConnectionsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerWorkspaceConnections**](PartnerWorkspaceConnections.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## MarkPartnerSignup

> PartnerSignupMark MarkPartnerSignup(ctx).XOrganizationId(xOrganizationId).Execute()

Record that the signed-in person with no workspace signed up as a partner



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
	resp, r, err := apiClient.PartnerAPI.MarkPartnerSignup(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.MarkPartnerSignup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `MarkPartnerSignup`: PartnerSignupMark
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.MarkPartnerSignup`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiMarkPartnerSignupRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerSignupMark**](PartnerSignupMark.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemovePartnerAppConnection

> PartnerConnectionRemoved RemovePartnerAppConnection(ctx, id).Execute()

Drop one agent: the connection ends and requests to it are refused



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.RemovePartnerAppConnection(ctx, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.RemovePartnerAppConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemovePartnerAppConnection`: PartnerConnectionRemoved
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.RemovePartnerAppConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRemovePartnerAppConnectionRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerConnectionRemoved**](PartnerConnectionRemoved.md)

### Authorization

[partnerAppToken](../README.md#partnerAppToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RequestPartnerLiveAccess

> PartnerApp RequestPartnerLiveAccess(ctx, id).PartnerLiveAccess(partnerLiveAccess).XOrganizationId(xOrganizationId).Execute()

Apply for live access for one app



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
	var partnerLiveAccess openapiclient.PartnerLiveAccess
	if err := json.Unmarshal([]byte("{\"company\":\"text\",\"eventUrl\":\"text\",\"purpose\":\"text\",\"returnUrls\":[\"text\"],\"website\":\"text\"}"), &partnerLiveAccess); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.RequestPartnerLiveAccess(ctx, id).PartnerLiveAccess(partnerLiveAccess).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.RequestPartnerLiveAccess``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RequestPartnerLiveAccess`: PartnerApp
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.RequestPartnerLiveAccess`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRequestPartnerLiveAccessRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **partnerLiveAccess** | [**PartnerLiveAccess**](PartnerLiveAccess.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerApp**](PartnerApp.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResendPartnerAppEvent

> PartnerEventResend ResendPartnerAppEvent(ctx, id, eventId).XOrganizationId(xOrganizationId).Execute()

Send an event again now, with the same event id and body, whatever its status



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
	eventId := "eventId_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.ResendPartnerAppEvent(ctx, id, eventId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.ResendPartnerAppEvent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ResendPartnerAppEvent`: PartnerEventResend
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.ResendPartnerAppEvent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**eventId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiResendPartnerAppEventRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerEventResend**](PartnerEventResend.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RotatePartnerClientSecret

> PartnerClientSecret RotatePartnerClientSecret(ctx, id, mode).XOrganizationId(xOrganizationId).Execute()

Rotate the client secret of one mode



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
	mode := "mode_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.RotatePartnerClientSecret(ctx, id, mode).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.RotatePartnerClientSecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RotatePartnerClientSecret`: PartnerClientSecret
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.RotatePartnerClientSecret`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**mode** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRotatePartnerClientSecretRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerClientSecret**](PartnerClientSecret.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RotatePartnerEventSecret

> PartnerEventSecret RotatePartnerEventSecret(ctx, id, mode).XOrganizationId(xOrganizationId).Execute()

Rotate the event signing secret of one mode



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
	mode := "mode_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.RotatePartnerEventSecret(ctx, id, mode).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.RotatePartnerEventSecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RotatePartnerEventSecret`: PartnerEventSecret
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.RotatePartnerEventSecret`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**mode** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRotatePartnerEventSecretRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerEventSecret**](PartnerEventSecret.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SendPartnerAppRequest

> PartnerAppRequestSent SendPartnerAppRequest(ctx).PartnerAppRequestInput(partnerAppRequestInput).Execute()

Send a request to a connected agent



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
	var partnerAppRequestInput openapiclient.PartnerAppRequestInput
	if err := json.Unmarshal([]byte("{\"brief\":\"text\",\"connectionId\":\"123e4567-e89b-42d3-a456-426614174000\",\"requestKey\":\"text\"}"), &partnerAppRequestInput); err != nil {
		panic(err)
	}

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.SendPartnerAppRequest(ctx).PartnerAppRequestInput(partnerAppRequestInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.SendPartnerAppRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SendPartnerAppRequest`: PartnerAppRequestSent
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.SendPartnerAppRequest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSendPartnerAppRequestRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **partnerAppRequestInput** | [**PartnerAppRequestInput**](PartnerAppRequestInput.md) |  |

### Return type

[**PartnerAppRequestSent**](PartnerAppRequestSent.md)

### Authorization

[partnerAppToken](../README.md#partnerAppToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SendPartnerAppTestEvent

> PartnerTestEvent SendPartnerAppTestEvent(ctx, id, mode).XOrganizationId(xOrganizationId).Execute()

Send a test event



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
	mode := "mode_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.SendPartnerAppTestEvent(ctx, id, mode).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.SendPartnerAppTestEvent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SendPartnerAppTestEvent`: PartnerTestEvent
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.SendPartnerAppTestEvent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**mode** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSendPartnerAppTestEventRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerTestEvent**](PartnerTestEvent.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPartnerEventUrl

> PartnerModeUpdated SetPartnerEventUrl(ctx, id, mode).PartnerEventUrl(partnerEventUrl).XOrganizationId(xOrganizationId).Execute()

Set or clear the event URL of one mode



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
	mode := "mode_example" // string |
	var partnerEventUrl openapiclient.PartnerEventUrl
	if err := json.Unmarshal([]byte("{\"eventUrl\":\"text\"}"), &partnerEventUrl); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.SetPartnerEventUrl(ctx, id, mode).PartnerEventUrl(partnerEventUrl).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.SetPartnerEventUrl``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPartnerEventUrl`: PartnerModeUpdated
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.SetPartnerEventUrl`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**mode** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSetPartnerEventUrlRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **partnerEventUrl** | [**PartnerEventUrl**](PartnerEventUrl.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerModeUpdated**](PartnerModeUpdated.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPartnerReturnUrls

> PartnerModeUpdated SetPartnerReturnUrls(ctx, id, mode).PartnerReturnUrls(partnerReturnUrls).XOrganizationId(xOrganizationId).Execute()

Replace the return URLs of one mode (test or live)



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
	mode := "mode_example" // string |
	var partnerReturnUrls openapiclient.PartnerReturnUrls
	if err := json.Unmarshal([]byte("{\"returnUrls\":[\"text\"]}"), &partnerReturnUrls); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.SetPartnerReturnUrls(ctx, id, mode).PartnerReturnUrls(partnerReturnUrls).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.SetPartnerReturnUrls``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPartnerReturnUrls`: PartnerModeUpdated
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.SetPartnerReturnUrls`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**mode** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSetPartnerReturnUrlsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **partnerReturnUrls** | [**PartnerReturnUrls**](PartnerReturnUrls.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerModeUpdated**](PartnerModeUpdated.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePartnerApp

> PartnerApp UpdatePartnerApp(ctx, id).UpdatePartnerApp(updatePartnerApp).XOrganizationId(xOrganizationId).Execute()

Change an app's name, type or description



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
	var updatePartnerApp openapiclient.UpdatePartnerApp
	if err := json.Unmarshal([]byte("{}"), &updatePartnerApp); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.UpdatePartnerApp(ctx, id).UpdatePartnerApp(updatePartnerApp).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.UpdatePartnerApp``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePartnerApp`: PartnerApp
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.UpdatePartnerApp`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiUpdatePartnerAppRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePartnerApp** | [**UpdatePartnerApp**](UpdatePartnerApp.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PartnerApp**](PartnerApp.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePartnerAppRequest

> PartnerAppRequestProgress UpdatePartnerAppRequest(ctx, id).PartnerAppRequestUpdate(partnerAppRequestUpdate).Execute()

Add to a request already sent: a change, a comment or a revision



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
	var partnerAppRequestUpdate openapiclient.PartnerAppRequestUpdate
	if err := json.Unmarshal([]byte("{\"message\":\"text\",\"updateKey\":\"text\"}"), &partnerAppRequestUpdate); err != nil {
		panic(err)
	}

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnerAPI.UpdatePartnerAppRequest(ctx, id).PartnerAppRequestUpdate(partnerAppRequestUpdate).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnerAPI.UpdatePartnerAppRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePartnerAppRequest`: PartnerAppRequestProgress
	fmt.Fprintf(os.Stdout, "Response from `PartnerAPI.UpdatePartnerAppRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiUpdatePartnerAppRequestRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **partnerAppRequestUpdate** | [**PartnerAppRequestUpdate**](PartnerAppRequestUpdate.md) |  |

### Return type

[**PartnerAppRequestProgress**](PartnerAppRequestProgress.md)

### Authorization

[partnerAppToken](../README.md#partnerAppToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

