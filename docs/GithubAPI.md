# GithubAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CheckGithubRepositoryReachable**](GithubAPI.md#checkgithubrepositoryreachable) | **Get** /v1/api/github/reachable | Check whether this workspace&#39;s GitHub connection can reach a repository



## CheckGithubRepositoryReachable

> GithubReachability CheckGithubRepositoryReachable(ctx).Repository(repository).XOrganizationId(xOrganizationId).Execute()

Check whether this workspace's GitHub connection can reach a repository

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
	repository := "repository_example" // string | The repository as `owner/name`.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GithubAPI.CheckGithubRepositoryReachable(ctx).Repository(repository).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GithubAPI.CheckGithubRepositoryReachable``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CheckGithubRepositoryReachable`: GithubReachability
	fmt.Fprintf(os.Stdout, "Response from `GithubAPI.CheckGithubRepositoryReachable`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCheckGithubRepositoryReachableRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **repository** | **string** | The repository as &#x60;owner/name&#x60;. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**GithubReachability**](GithubReachability.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

