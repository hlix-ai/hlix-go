# WorkspaceJoinAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddWorkspaceDomain**](WorkspaceJoinAPI.md#addworkspacedomain) | **Post** /v1/api/workspace-domains | Allow a company email domain
[**CreateWorkspaceInviteLink**](WorkspaceJoinAPI.md#createworkspaceinvitelink) | **Post** /v1/api/workspace-invite-links | Create an invite link for the Member or Admin role
[**JoinWorkspaceByEmailDomain**](WorkspaceJoinAPI.md#joinworkspacebyemaildomain) | **Post** /v1/api/me/workspace-offers/{organizationId}/join | Join an offered workspace as Member
[**JoinWorkspaceByInviteLink**](WorkspaceJoinAPI.md#joinworkspacebyinvitelink) | **Post** /v1/api/invite-links/{token}/join | Join a workspace through an invite link
[**ListWorkspaceDomains**](WorkspaceJoinAPI.md#listworkspacedomains) | **Get** /v1/api/workspace-domains | List the company email domains people can join by
[**ListWorkspaceInviteLinks**](WorkspaceJoinAPI.md#listworkspaceinvitelinks) | **Get** /v1/api/workspace-invite-links | List the workspace&#39;s live invite links
[**ListWorkspaceOffers**](WorkspaceJoinAPI.md#listworkspaceoffers) | **Get** /v1/api/me/workspace-offers | Workspaces you can join by your verified email domain
[**PreviewWorkspaceInviteLink**](WorkspaceJoinAPI.md#previewworkspaceinvitelink) | **Get** /v1/api/invite-links/{token} | Read what an invite link opens
[**RegenerateWorkspaceInviteLink**](WorkspaceJoinAPI.md#regenerateworkspaceinvitelink) | **Post** /v1/api/workspace-invite-links/{id}/regenerate | Replace an invite link with a new one of the same role
[**RemoveWorkspaceDomain**](WorkspaceJoinAPI.md#removeworkspacedomain) | **Delete** /v1/api/workspace-domains/{id} | Stop allowing a company email domain
[**RevokeWorkspaceInviteLink**](WorkspaceJoinAPI.md#revokeworkspaceinvitelink) | **Delete** /v1/api/workspace-invite-links/{id} | Revoke an invite link



## AddWorkspaceDomain

> WorkspaceDomain AddWorkspaceDomain(ctx).AddWorkspaceDomain(addWorkspaceDomain).XOrganizationId(xOrganizationId).Execute()

Allow a company email domain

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
	var addWorkspaceDomain openapiclient.AddWorkspaceDomain
	if err := json.Unmarshal([]byte("{\"domain\":\"text\"}"), &addWorkspaceDomain); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkspaceJoinAPI.AddWorkspaceDomain(ctx).AddWorkspaceDomain(addWorkspaceDomain).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.AddWorkspaceDomain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AddWorkspaceDomain`: WorkspaceDomain
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.AddWorkspaceDomain`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiAddWorkspaceDomainRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **addWorkspaceDomain** | [**AddWorkspaceDomain**](AddWorkspaceDomain.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**WorkspaceDomain**](WorkspaceDomain.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateWorkspaceInviteLink

> InviteLinkCreated CreateWorkspaceInviteLink(ctx).CreateInviteLink(createInviteLink).XOrganizationId(xOrganizationId).Execute()

Create an invite link for the Member or Admin role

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
	var createInviteLink openapiclient.CreateInviteLink
	if err := json.Unmarshal([]byte("{\"role\":\"member\"}"), &createInviteLink); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkspaceJoinAPI.CreateWorkspaceInviteLink(ctx).CreateInviteLink(createInviteLink).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.CreateWorkspaceInviteLink``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateWorkspaceInviteLink`: InviteLinkCreated
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.CreateWorkspaceInviteLink`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateWorkspaceInviteLinkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInviteLink** | [**CreateInviteLink**](CreateInviteLink.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**InviteLinkCreated**](InviteLinkCreated.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## JoinWorkspaceByEmailDomain

> JoinedWorkspace JoinWorkspaceByEmailDomain(ctx, organizationId).XOrganizationId(xOrganizationId).Execute()

Join an offered workspace as Member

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
	organizationId := "organizationId_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkspaceJoinAPI.JoinWorkspaceByEmailDomain(ctx, organizationId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.JoinWorkspaceByEmailDomain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `JoinWorkspaceByEmailDomain`: JoinedWorkspace
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.JoinWorkspaceByEmailDomain`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiJoinWorkspaceByEmailDomainRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**JoinedWorkspace**](JoinedWorkspace.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## JoinWorkspaceByInviteLink

> JoinedWorkspace JoinWorkspaceByInviteLink(ctx, token).XOrganizationId(xOrganizationId).Execute()

Join a workspace through an invite link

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
	token := "token_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkspaceJoinAPI.JoinWorkspaceByInviteLink(ctx, token).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.JoinWorkspaceByInviteLink``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `JoinWorkspaceByInviteLink`: JoinedWorkspace
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.JoinWorkspaceByInviteLink`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiJoinWorkspaceByInviteLinkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**JoinedWorkspace**](JoinedWorkspace.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListWorkspaceDomains

> []WorkspaceDomain ListWorkspaceDomains(ctx).XOrganizationId(xOrganizationId).Execute()

List the company email domains people can join by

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
	resp, r, err := apiClient.WorkspaceJoinAPI.ListWorkspaceDomains(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.ListWorkspaceDomains``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListWorkspaceDomains`: []WorkspaceDomain
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.ListWorkspaceDomains`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListWorkspaceDomainsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]WorkspaceDomain**](WorkspaceDomain.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListWorkspaceInviteLinks

> []InviteLink ListWorkspaceInviteLinks(ctx).XOrganizationId(xOrganizationId).Execute()

List the workspace's live invite links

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
	resp, r, err := apiClient.WorkspaceJoinAPI.ListWorkspaceInviteLinks(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.ListWorkspaceInviteLinks``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListWorkspaceInviteLinks`: []InviteLink
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.ListWorkspaceInviteLinks`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListWorkspaceInviteLinksRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]InviteLink**](InviteLink.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListWorkspaceOffers

> []WorkspaceOffer ListWorkspaceOffers(ctx).XOrganizationId(xOrganizationId).Execute()

Workspaces you can join by your verified email domain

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
	resp, r, err := apiClient.WorkspaceJoinAPI.ListWorkspaceOffers(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.ListWorkspaceOffers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListWorkspaceOffers`: []WorkspaceOffer
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.ListWorkspaceOffers`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListWorkspaceOffersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]WorkspaceOffer**](WorkspaceOffer.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreviewWorkspaceInviteLink

> InviteLinkPreview PreviewWorkspaceInviteLink(ctx, token).Execute()

Read what an invite link opens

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
	token := "token_example" // string |

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkspaceJoinAPI.PreviewWorkspaceInviteLink(ctx, token).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.PreviewWorkspaceInviteLink``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewWorkspaceInviteLink`: InviteLinkPreview
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.PreviewWorkspaceInviteLink`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiPreviewWorkspaceInviteLinkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**InviteLinkPreview**](InviteLinkPreview.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RegenerateWorkspaceInviteLink

> InviteLinkCreated RegenerateWorkspaceInviteLink(ctx, id).XOrganizationId(xOrganizationId).Execute()

Replace an invite link with a new one of the same role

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
	resp, r, err := apiClient.WorkspaceJoinAPI.RegenerateWorkspaceInviteLink(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.RegenerateWorkspaceInviteLink``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RegenerateWorkspaceInviteLink`: InviteLinkCreated
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.RegenerateWorkspaceInviteLink`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRegenerateWorkspaceInviteLinkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**InviteLinkCreated**](InviteLinkCreated.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemoveWorkspaceDomain

> MessageAck RemoveWorkspaceDomain(ctx, id).XOrganizationId(xOrganizationId).Execute()

Stop allowing a company email domain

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
	resp, r, err := apiClient.WorkspaceJoinAPI.RemoveWorkspaceDomain(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.RemoveWorkspaceDomain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemoveWorkspaceDomain`: MessageAck
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.RemoveWorkspaceDomain`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRemoveWorkspaceDomainRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**MessageAck**](MessageAck.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RevokeWorkspaceInviteLink

> MessageAck RevokeWorkspaceInviteLink(ctx, id).XOrganizationId(xOrganizationId).Execute()

Revoke an invite link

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
	resp, r, err := apiClient.WorkspaceJoinAPI.RevokeWorkspaceInviteLink(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkspaceJoinAPI.RevokeWorkspaceInviteLink``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RevokeWorkspaceInviteLink`: MessageAck
	fmt.Fprintf(os.Stdout, "Response from `WorkspaceJoinAPI.RevokeWorkspaceInviteLink`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRevokeWorkspaceInviteLinkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**MessageAck**](MessageAck.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

