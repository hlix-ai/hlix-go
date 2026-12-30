# FeedbackAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SubmitFeedback**](FeedbackAPI.md#submitfeedback) | **Post** /v1/api/feedback | Send product feedback to the hlix team



## SubmitFeedback

> FeedbackAccepted SubmitFeedback(ctx).FeedbackInput(feedbackInput).XOrganizationId(xOrganizationId).Execute()

Send product feedback to the hlix team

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
	var feedbackInput openapiclient.FeedbackInput
	if err := json.Unmarshal([]byte("{\"contactable\":true,\"message\":\"text\",\"rating\":1}"), &feedbackInput); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FeedbackAPI.SubmitFeedback(ctx).FeedbackInput(feedbackInput).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FeedbackAPI.SubmitFeedback``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SubmitFeedback`: FeedbackAccepted
	fmt.Fprintf(os.Stdout, "Response from `FeedbackAPI.SubmitFeedback`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSubmitFeedbackRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **feedbackInput** | [**FeedbackInput**](FeedbackInput.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**FeedbackAccepted**](FeedbackAccepted.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

