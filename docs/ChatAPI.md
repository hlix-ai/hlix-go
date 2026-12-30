# ChatAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AnswerChatAgain**](ChatAPI.md#answerchatagain) | **Post** /v1/api/chat/again | Ask the agent to answer a client request&#39;s last message again
[**AnswerChatApproval**](ChatAPI.md#answerchatapproval) | **Post** /v1/api/chat/approvals/{requestId} | Answer an approval the agent asked for
[**AnswerChatConnectCard**](ChatAPI.md#answerchatconnectcard) | **Post** /v1/api/chat/connect-cards/{cardId} | Record a press on a connect card, and let the agent go on once the service works
[**AnswerChatDeviceRun**](ChatAPI.md#answerchatdevicerun) | **Post** /v1/api/chat/device-runs/{requestId} | Answer a command the assistant asked the desktop app to run on this device
[**AnswerChatPrivateInput**](ChatAPI.md#answerchatprivateinput) | **Post** /v1/api/chat/private-input/{requestId} | Deliver or cancel an out-of-band private input request
[**CheckUrgentChatMessage**](ChatAPI.md#checkurgentchatmessage) | **Post** /v1/api/chat/urgent | Stop only the project&#39;s recent work an urgent message contradicts
[**ConnectAssistantVoice**](ChatAPI.md#connectassistantvoice) | **Post** /v1/api/chat/voice | Call your workspace assistant with optional screen sharing
[**ConnectChatSocket**](ChatAPI.md#connectchatsocket) | **Post** /v1/api/chat/connect | Get the proof a conversation&#39;s socket upgrade presents
[**ConnectProjectStream**](ChatAPI.md#connectprojectstream) | **Post** /v1/api/projects/{id}/stream/connect | Get the proof a project stream&#39;s socket upgrade presents
[**ConnectSharedChat**](ChatAPI.md#connectsharedchat) | **Post** /v1/api/shared-chats/{token}/connect | Get a socket token for a shared chat
[**CreateChat**](ChatAPI.md#createchat) | **Post** /v1/api/chats | Start a chat session with an agent
[**CreateChatLink**](ChatAPI.md#createchatlink) | **Post** /v1/api/chat-links | Share one chat with a link
[**EndChatLink**](ChatAPI.md#endchatlink) | **Delete** /v1/api/chat-links/{id} | End the link of a chat
[**GetAssistantVoiceGift**](ChatAPI.md#getassistantvoicegift) | **Get** /v1/api/chat/voice/gift | Whether the caller has free voice minutes
[**GetChatConnectCard**](ChatAPI.md#getchatconnectcard) | **Get** /v1/api/chat/connect-cards/{cardId} | What the person did with a connect card
[**GetChatLink**](ChatAPI.md#getchatlink) | **Get** /v1/api/chat-links | Read the link of a chat
[**GetChatXray**](ChatAPI.md#getchatxray) | **Get** /v1/api/chat/xray | See what happened in a conversation: its steps, how long each took and what each message cost
[**ListChatApprovals**](ChatAPI.md#listchatapprovals) | **Get** /v1/api/chat/approvals | List what a conversation waits for a person to answer
[**ListChatDirectory**](ChatAPI.md#listchatdirectory) | **Get** /v1/api/chat/directory | Search your private and accessible shared project conversations
[**ListChatMessages**](ChatAPI.md#listchatmessages) | **Get** /v1/api/chat/messages | Read a conversation&#39;s messages, newest page first
[**ListChats**](ChatAPI.md#listchats) | **Get** /v1/api/chats | List the chat sessions of a conversation you may see
[**ListSharedChatMessages**](ChatAPI.md#listsharedchatmessages) | **Get** /v1/api/shared-chats/{token}/messages | Read a shared chat as a guest
[**PreviewSharedChat**](ChatAPI.md#previewsharedchat) | **Get** /v1/api/shared-chats/{token} | Read what a chat link opens
[**SendChatTurn**](ChatAPI.md#sendchatturn) | **Post** /v1/api/chat/turns | Send a message to a conversation and return while the agent works
[**SendSharedChatMessage**](ChatAPI.md#sendsharedchatmessage) | **Post** /v1/api/shared-chats/{token}/messages | Leave a message in a shared chat as a guest
[**SetAssistantVoiceVideo**](ChatAPI.md#setassistantvoicevideo) | **Post** /v1/api/chat/voice/video | Tell a running call that the caller started or stopped sharing video
[**SetPrivateChatModel**](ChatAPI.md#setprivatechatmodel) | **Patch** /v1/api/chats/{id}/model | Choose the model for your private conversation
[**StopChatTurn**](ChatAPI.md#stopchatturn) | **Post** /v1/api/chat/stop | Stop the turn a conversation is running
[**StreamChatEvents**](ChatAPI.md#streamchatevents) | **Get** /v1/api/chat/events | Follow a conversation as Server-Sent Events
[**TakeChatDeviceRun**](ChatAPI.md#takechatdevicerun) | **Post** /v1/api/chat/device-runs/{requestId}/take | Say the desktop app is about to run a command the assistant asked for
[**UploadChatAttachment**](ChatAPI.md#uploadchatattachment) | **Post** /v1/api/chat/attachments | Store a file for a chat turn to name



## AnswerChatAgain

> ConversationReceipt AnswerChatAgain(ctx).ConversationAgain(conversationAgain).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Ask the agent to answer a client request's last message again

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
	var conversationAgain openapiclient.ConversationAgain
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\"}"), &conversationAgain); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.AnswerChatAgain(ctx).ConversationAgain(conversationAgain).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.AnswerChatAgain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AnswerChatAgain`: ConversationReceipt
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.AnswerChatAgain`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiAnswerChatAgainRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversationAgain** | [**ConversationAgain**](ConversationAgain.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationReceipt**](ConversationReceipt.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## AnswerChatApproval

> ConversationApprovalResult AnswerChatApproval(ctx, requestId).ConversationApproval(conversationApproval).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Answer an approval the agent asked for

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
	requestId := "requestId_example" // string |
	var conversationApproval openapiclient.ConversationApproval
	if err := json.Unmarshal([]byte("{\"approved\":true,\"chatId\":\"text\"}"), &conversationApproval); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.AnswerChatApproval(ctx, requestId).ConversationApproval(conversationApproval).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.AnswerChatApproval``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AnswerChatApproval`: ConversationApprovalResult
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.AnswerChatApproval`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**requestId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiAnswerChatApprovalRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **conversationApproval** | [**ConversationApproval**](ConversationApproval.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationApprovalResult**](ConversationApprovalResult.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## AnswerChatConnectCard

> ConnectCardState AnswerChatConnectCard(ctx, cardId).ConnectCard(connectCard).XOrganizationId(xOrganizationId).Execute()

Record a press on a connect card, and let the agent go on once the service works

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
	cardId := "cardId_example" // string |
	connectCard := openapiclient.ConnectCard{ConnectCardOneOf: openapiclient.NewConnectCardOneOf("Action_example", "ChatId_example", "ServerId_example")} // ConnectCard |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.AnswerChatConnectCard(ctx, cardId).ConnectCard(connectCard).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.AnswerChatConnectCard``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AnswerChatConnectCard`: ConnectCardState
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.AnswerChatConnectCard`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**cardId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiAnswerChatConnectCardRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **connectCard** | [**ConnectCard**](ConnectCard.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ConnectCardState**](ConnectCardState.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## AnswerChatDeviceRun

> ConversationApprovalResult AnswerChatDeviceRun(ctx, requestId).ConversationDeviceRun(conversationDeviceRun).XOrganizationId(xOrganizationId).Execute()

Answer a command the assistant asked the desktop app to run on this device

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
	requestId := "requestId_example" // string |
	var conversationDeviceRun openapiclient.ConversationDeviceRun
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\"}"), &conversationDeviceRun); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.AnswerChatDeviceRun(ctx, requestId).ConversationDeviceRun(conversationDeviceRun).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.AnswerChatDeviceRun``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AnswerChatDeviceRun`: ConversationApprovalResult
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.AnswerChatDeviceRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**requestId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiAnswerChatDeviceRunRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **conversationDeviceRun** | [**ConversationDeviceRun**](ConversationDeviceRun.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ConversationApprovalResult**](ConversationApprovalResult.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## AnswerChatPrivateInput

> ConversationPrivateInputResult AnswerChatPrivateInput(ctx, requestId).ConversationPrivateInput(conversationPrivateInput).XOrganizationId(xOrganizationId).Execute()

Deliver or cancel an out-of-band private input request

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
	requestId := "requestId_example" // string |
	var conversationPrivateInput openapiclient.ConversationPrivateInput
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\"}"), &conversationPrivateInput); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.AnswerChatPrivateInput(ctx, requestId).ConversationPrivateInput(conversationPrivateInput).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.AnswerChatPrivateInput``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AnswerChatPrivateInput`: ConversationPrivateInputResult
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.AnswerChatPrivateInput`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**requestId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiAnswerChatPrivateInputRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **conversationPrivateInput** | [**ConversationPrivateInput**](ConversationPrivateInput.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ConversationPrivateInputResult**](ConversationPrivateInputResult.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CheckUrgentChatMessage

> ChatUrgentResponse CheckUrgentChatMessage(ctx).ChatUrgent(chatUrgent).XOrganizationId(xOrganizationId).Execute()

Stop only the project's recent work an urgent message contradicts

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
	var chatUrgent openapiclient.ChatUrgent
	if err := json.Unmarshal([]byte("{\"content\":\"text\",\"projectId\":\"123e4567-e89b-42d3-a456-426614174000\"}"), &chatUrgent); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.CheckUrgentChatMessage(ctx).ChatUrgent(chatUrgent).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.CheckUrgentChatMessage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CheckUrgentChatMessage`: ChatUrgentResponse
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.CheckUrgentChatMessage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCheckUrgentChatMessageRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatUrgent** | [**ChatUrgent**](ChatUrgent.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ChatUrgentResponse**](ChatUrgentResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConnectAssistantVoice

> VoiceAnswer ConnectAssistantVoice(ctx).ConversationVoice(conversationVoice).XOrganizationId(xOrganizationId).Execute()

Call your workspace assistant with optional screen sharing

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
	var conversationVoice openapiclient.ConversationVoice
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\",\"language\":\"en\",\"offerSdp\":\"text\",\"voice\":\"Callirrhoe\"}"), &conversationVoice); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	configuration.AddDefaultHeader("Cookie", os.Getenv("HLIX_SESSION_COOKIE"))
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.ConnectAssistantVoice(ctx).ConversationVoice(conversationVoice).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ConnectAssistantVoice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConnectAssistantVoice`: VoiceAnswer
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ConnectAssistantVoice`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiConnectAssistantVoiceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversationVoice** | [**ConversationVoice**](ConversationVoice.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**VoiceAnswer**](VoiceAnswer.md)

### Authorization

Verified user session cookie; API keys are not accepted. Set `HLIX_SESSION_COOKIE` to the complete Cookie header from that session., Signed-in user session; API keys are not accepted. Set `HLIX_SESSION_COOKIE` to the complete issued Cookie header.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConnectChatSocket

> ConversationConnection ConnectChatSocket(ctx).ConversationConnect(conversationConnect).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Get the proof a conversation's socket upgrade presents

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
	var conversationConnect openapiclient.ConversationConnect
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\"}"), &conversationConnect); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.ConnectChatSocket(ctx).ConversationConnect(conversationConnect).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ConnectChatSocket``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConnectChatSocket`: ConversationConnection
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ConnectChatSocket`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiConnectChatSocketRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversationConnect** | [**ConversationConnect**](ConversationConnect.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationConnection**](ConversationConnection.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConnectProjectStream

> ConversationConnection ConnectProjectStream(ctx, id).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Get the proof a project stream's socket upgrade presents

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
	resp, r, err := apiClient.ChatAPI.ConnectProjectStream(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ConnectProjectStream``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConnectProjectStream`: ConversationConnection
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ConnectProjectStream`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiConnectProjectStreamRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationConnection**](ConversationConnection.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConnectSharedChat

> SharedChatConnection ConnectSharedChat(ctx, token).XOrganizationId(xOrganizationId).Execute()

Get a socket token for a shared chat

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
	resp, r, err := apiClient.ChatAPI.ConnectSharedChat(ctx, token).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ConnectSharedChat``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConnectSharedChat`: SharedChatConnection
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ConnectSharedChat`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiConnectSharedChatRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SharedChatConnection**](SharedChatConnection.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateChat

> ConversationChatCreated CreateChat(ctx).ConversationChatCreate(conversationChatCreate).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Start a chat session with an agent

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
	var conversationChatCreate openapiclient.ConversationChatCreate
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\",\"id\":\"123e4567-e89b-42d3-a456-426614174000\"}"), &conversationChatCreate); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.CreateChat(ctx).ConversationChatCreate(conversationChatCreate).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.CreateChat``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateChat`: ConversationChatCreated
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.CreateChat`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateChatRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversationChatCreate** | [**ConversationChatCreate**](ConversationChatCreate.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationChatCreated**](ConversationChatCreated.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateChatLink

> ChatLinkCreated CreateChatLink(ctx).CreateChatLink(createChatLink).XOrganizationId(xOrganizationId).Execute()

Share one chat with a link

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
	var createChatLink openapiclient.CreateChatLink
	if err := json.Unmarshal([]byte("{\"access\":\"read\",\"chatId\":\"text\"}"), &createChatLink); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.CreateChatLink(ctx).CreateChatLink(createChatLink).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.CreateChatLink``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateChatLink`: ChatLinkCreated
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.CreateChatLink`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateChatLinkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createChatLink** | [**CreateChatLink**](CreateChatLink.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ChatLinkCreated**](ChatLinkCreated.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EndChatLink

> MessageAck EndChatLink(ctx, id).XOrganizationId(xOrganizationId).Execute()

End the link of a chat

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
	resp, r, err := apiClient.ChatAPI.EndChatLink(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.EndChatLink``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EndChatLink`: MessageAck
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.EndChatLink`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiEndChatLinkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**MessageAck**](MessageAck.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAssistantVoiceGift

> VoiceGiftStanding GetAssistantVoiceGift(ctx).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()

Whether the caller has free voice minutes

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
	chatId := "chatId_example" // string | The caller's own assistant chat.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.GetAssistantVoiceGift(ctx).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.GetAssistantVoiceGift``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAssistantVoiceGift`: VoiceGiftStanding
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.GetAssistantVoiceGift`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetAssistantVoiceGiftRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatId** | **string** | The caller&#39;s own assistant chat. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**VoiceGiftStanding**](VoiceGiftStanding.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetChatConnectCard

> ConnectCardState GetChatConnectCard(ctx, cardId).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()

What the person did with a connect card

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
	cardId := "cardId_example" // string |
	chatId := "chatId_example" // string | The conversation the card is in.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.GetChatConnectCard(ctx, cardId).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.GetChatConnectCard``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetChatConnectCard`: ConnectCardState
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.GetChatConnectCard`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**cardId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetChatConnectCardRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **chatId** | **string** | The conversation the card is in. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ConnectCardState**](ConnectCardState.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetChatLink

> ChatLinkResponse GetChatLink(ctx).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()

Read the link of a chat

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
	chatId := "chatId_example" // string | The chat's address: your assistant, your private project chat, or a project's shared chat.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.GetChatLink(ctx).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.GetChatLink``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetChatLink`: ChatLinkResponse
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.GetChatLink`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetChatLinkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatId** | **string** | The chat&#39;s address: your assistant, your private project chat, or a project&#39;s shared chat. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ChatLinkResponse**](ChatLinkResponse.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetChatXray

> ConversationXray GetChatXray(ctx).ChatId(chatId).Limit(limit).Before(before).XOrganizationId(xOrganizationId).Execute()

See what happened in a conversation: its steps, how long each took and what each message cost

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
	chatId := "chatId_example" // string | The conversation's address.
	limit := "limit_example" // string | How many messages one page holds, 1 to 30. Default 10. (optional)
	before := "before_example" // string | The `next` of the page you have: read the older ones. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.GetChatXray(ctx).ChatId(chatId).Limit(limit).Before(before).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.GetChatXray``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetChatXray`: ConversationXray
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.GetChatXray`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiGetChatXrayRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatId** | **string** | The conversation&#39;s address. |
 **limit** | **string** | How many messages one page holds, 1 to 30. Default 10. |
 **before** | **string** | The &#x60;next&#x60; of the page you have: read the older ones. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ConversationXray**](ConversationXray.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListChatApprovals

> ConversationWaiting ListChatApprovals(ctx).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()

List what a conversation waits for a person to answer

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
	chatId := "chatId_example" // string | The conversation's address, or one of its sessions'.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.ListChatApprovals(ctx).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ListChatApprovals``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListChatApprovals`: ConversationWaiting
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ListChatApprovals`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListChatApprovalsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatId** | **string** | The conversation&#39;s address, or one of its sessions&#39;. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ConversationWaiting**](ConversationWaiting.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListChatDirectory

> ChatDirectoryResponse ListChatDirectory(ctx).Q(q).Visibility(visibility).ProjectId(projectId).Page(page).PageSize(pageSize).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Search your private and accessible shared project conversations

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
	q := "q_example" // string | Search title, project or agent name. Up to 200 characters. (optional)
	visibility := "visibility_example" // string | all (default), private or shared. (optional)
	projectId := "projectId_example" // string | Limit shared conversations to an accessible project. (optional)
	page := "page_example" // string | One-based page, default 1. (optional)
	pageSize := "pageSize_example" // string | 1–50 conversations per page, default 20. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.ListChatDirectory(ctx).Q(q).Visibility(visibility).ProjectId(projectId).Page(page).PageSize(pageSize).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ListChatDirectory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListChatDirectory`: ChatDirectoryResponse
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ListChatDirectory`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListChatDirectoryRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** | Search title, project or agent name. Up to 200 characters. |
 **visibility** | **string** | all (default), private or shared. |
 **projectId** | **string** | Limit shared conversations to an accessible project. |
 **page** | **string** | One-based page, default 1. |
 **pageSize** | **string** | 1–50 conversations per page, default 20. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ChatDirectoryResponse**](ChatDirectoryResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListChatMessages

> ConversationMessages ListChatMessages(ctx).ChatId(chatId).Limit(limit).Before(before).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Read a conversation's messages, newest page first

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
	chatId := "chatId_example" // string | The conversation's address.
	limit := "limit_example" // string | How many transcript entries one page holds, 1 to 200. Default 50. (optional)
	before := "before_example" // string | The `next` of the page you have: read the messages before it. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.ListChatMessages(ctx).ChatId(chatId).Limit(limit).Before(before).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ListChatMessages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListChatMessages`: ConversationMessages
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ListChatMessages`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListChatMessagesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatId** | **string** | The conversation&#39;s address. |
 **limit** | **string** | How many transcript entries one page holds, 1 to 200. Default 50. |
 **before** | **string** | The &#x60;next&#x60; of the page you have: read the messages before it. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationMessages**](ConversationMessages.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListChats

> ConversationChats ListChats(ctx).ChatId(chatId).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

List the chat sessions of a conversation you may see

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
	chatId := "chatId_example" // string | The conversation's address, or one of its sessions'.
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.ListChats(ctx).ChatId(chatId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ListChats``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListChats`: ConversationChats
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ListChats`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListChatsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatId** | **string** | The conversation&#39;s address, or one of its sessions&#39;. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationChats**](ConversationChats.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSharedChatMessages

> SharedChatMessages ListSharedChatMessages(ctx, token).Before(before).XOrganizationId(xOrganizationId).Execute()

Read a shared chat as a guest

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
	before := "before_example" // string | The `next` of the page before, for older messages. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.ListSharedChatMessages(ctx, token).Before(before).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.ListSharedChatMessages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSharedChatMessages`: SharedChatMessages
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.ListSharedChatMessages`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListSharedChatMessagesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **before** | **string** | The &#x60;next&#x60; of the page before, for older messages. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**SharedChatMessages**](SharedChatMessages.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreviewSharedChat

> SharedChatPreview PreviewSharedChat(ctx, token).Execute()

Read what a chat link opens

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
	resp, r, err := apiClient.ChatAPI.PreviewSharedChat(ctx, token).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.PreviewSharedChat``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewSharedChat`: SharedChatPreview
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.PreviewSharedChat`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiPreviewSharedChatRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**SharedChatPreview**](SharedChatPreview.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SendChatTurn

> ConversationReceipt SendChatTurn(ctx).ConversationSend(conversationSend).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Send a message to a conversation and return while the agent works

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
	var conversationSend openapiclient.ConversationSend
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\",\"message\":\"text\"}"), &conversationSend); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.SendChatTurn(ctx).ConversationSend(conversationSend).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.SendChatTurn``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SendChatTurn`: ConversationReceipt
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.SendChatTurn`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSendChatTurnRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversationSend** | [**ConversationSend**](ConversationSend.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationReceipt**](ConversationReceipt.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SendSharedChatMessage

> GuestMessageReceipt SendSharedChatMessage(ctx, token).GuestMessage(guestMessage).XOrganizationId(xOrganizationId).Execute()

Leave a message in a shared chat as a guest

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
	token := "token_example" // string |
	var guestMessage openapiclient.GuestMessage
	if err := json.Unmarshal([]byte("{\"message\":\"text\",\"messageId\":\"123e4567-e89b-42d3-a456-426614174000\"}"), &guestMessage); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.SendSharedChatMessage(ctx, token).GuestMessage(guestMessage).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.SendSharedChatMessage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SendSharedChatMessage`: GuestMessageReceipt
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.SendSharedChatMessage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSendSharedChatMessageRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **guestMessage** | [**GuestMessage**](GuestMessage.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**GuestMessageReceipt**](GuestMessageReceipt.md)

### Authorization

[sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetAssistantVoiceVideo

> VoiceVideoResult SetAssistantVoiceVideo(ctx).ConversationVoiceVideo(conversationVoiceVideo).XOrganizationId(xOrganizationId).Execute()

Tell a running call that the caller started or stopped sharing video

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
	var conversationVoiceVideo openapiclient.ConversationVoiceVideo
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\",\"resumeToken\":\"text\",\"sharing\":true}"), &conversationVoiceVideo); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.SetAssistantVoiceVideo(ctx).ConversationVoiceVideo(conversationVoiceVideo).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.SetAssistantVoiceVideo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetAssistantVoiceVideo`: VoiceVideoResult
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.SetAssistantVoiceVideo`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiSetAssistantVoiceVideoRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversationVoiceVideo** | [**ConversationVoiceVideo**](ConversationVoiceVideo.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**VoiceVideoResult**](VoiceVideoResult.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPrivateChatModel

> PrivateChatModelResponse SetPrivateChatModel(ctx, id).ConversationModel(conversationModel).XOrganizationId(xOrganizationId).Execute()

Choose the model for your private conversation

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
	var conversationModel openapiclient.ConversationModel
	if err := json.Unmarshal([]byte("{\"model\":\"text\"}"), &conversationModel); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.SetPrivateChatModel(ctx, id).ConversationModel(conversationModel).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.SetPrivateChatModel``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPrivateChatModel`: PrivateChatModelResponse
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.SetPrivateChatModel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiSetPrivateChatModelRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **conversationModel** | [**ConversationModel**](ConversationModel.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**PrivateChatModelResponse**](PrivateChatModelResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StopChatTurn

> ConversationStopResponse StopChatTurn(ctx).ConversationStop(conversationStop).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Stop the turn a conversation is running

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
	var conversationStop openapiclient.ConversationStop
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\"}"), &conversationStop); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.StopChatTurn(ctx).ConversationStop(conversationStop).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.StopChatTurn``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StopChatTurn`: ConversationStopResponse
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.StopChatTurn`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiStopChatTurnRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversationStop** | [**ConversationStop**](ConversationStop.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

[**ConversationStopResponse**](ConversationStopResponse.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamChatEvents

> string StreamChatEvents(ctx).ChatId(chatId).From(from).Gen(gen).XOrganizationId(xOrganizationId).XClientPortal(xClientPortal).Execute()

Follow a conversation as Server-Sent Events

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
	chatId := "chatId_example" // string | The conversation's address.
	from := "from_example" // string | The next event the client wants; `Last-Event-ID` says the same after a reconnect. (optional)
	gen := "gen_example" // string | The stream generation `from` belongs to; a stale one starts from a snapshot. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.StreamChatEvents(ctx).ChatId(chatId).From(from).Gen(gen).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.StreamChatEvents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamChatEvents`: string
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.StreamChatEvents`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiStreamChatEventsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatId** | **string** | The conversation&#39;s address. |
 **from** | **string** | The next event the client wants; &#x60;Last-Event-ID&#x60; says the same after a reconnect. |
 **gen** | **string** | The stream generation &#x60;from&#x60; belongs to; a stale one starts from a snapshot. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |
 **xClientPortal** | **string** | The agency Workspace ID for a signed-in client&#39;s portal requests. A verified user session and portal membership are required; API keys cannot authenticate portal access. This header does not grant agency administration access. |

### Return type

**string**

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/event-stream, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TakeChatDeviceRun

> ConversationDeviceTakeResult TakeChatDeviceRun(ctx, requestId).ConversationDeviceTake(conversationDeviceTake).XOrganizationId(xOrganizationId).Execute()

Say the desktop app is about to run a command the assistant asked for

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
	requestId := "requestId_example" // string |
	var conversationDeviceTake openapiclient.ConversationDeviceTake
	if err := json.Unmarshal([]byte("{\"chatId\":\"text\"}"), &conversationDeviceTake); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.TakeChatDeviceRun(ctx, requestId).ConversationDeviceTake(conversationDeviceTake).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.TakeChatDeviceRun``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TakeChatDeviceRun`: ConversationDeviceTakeResult
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.TakeChatDeviceRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**requestId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiTakeChatDeviceRunRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **conversationDeviceTake** | [**ConversationDeviceTake**](ConversationDeviceTake.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ConversationDeviceTakeResult**](ConversationDeviceTakeResult.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UploadChatAttachment

> ChatAttachment UploadChatAttachment(ctx).File(file).XOrganizationId(xOrganizationId).Execute()

Store a file for a chat turn to name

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
	file := os.NewFile(1234, "some_file") // *os.File |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChatAPI.UploadChatAttachment(ctx).File(file).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChatAPI.UploadChatAttachment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UploadChatAttachment`: ChatAttachment
	fmt.Fprintf(os.Stdout, "Response from `ChatAPI.UploadChatAttachment`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiUploadChatAttachmentRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | ***os.File** |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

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

