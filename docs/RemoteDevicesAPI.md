# RemoteDevicesAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ChallengeRemoteDevice**](RemoteDevicesAPI.md#challengeremotedevice) | **Post** /v1/api/remote-devices/{id}/challenge | Get a challenge the device answers with its key
[**ChallengeRemovedRemoteDevice**](RemoteDevicesAPI.md#challengeremovedremotedevice) | **Post** /v1/api/remote-devices/relink-challenge | Get a challenge a removed device answers with its key to link again
[**ConnectRemoteDevice**](RemoteDevicesAPI.md#connectremotedevice) | **Post** /v1/api/remote-devices/{id}/connect | Get a token to open the device&#39;s relay socket
[**GetRemoteDevice**](RemoteDevicesAPI.md#getremotedevice) | **Get** /v1/api/remote-devices/{id} | Read one device of the caller&#39;s own
[**ListRemoteDevices**](RemoteDevicesAPI.md#listremotedevices) | **Get** /v1/api/remote-devices | List the caller&#39;s devices and which are online
[**NotifyPairedPhones**](RemoteDevicesAPI.md#notifypairedphones) | **Post** /v1/api/remote-devices/{id}/alerts | Notify the signed-in person&#39;s paired phones about an agent on this device
[**RegisterRemoteDevice**](RemoteDevicesAPI.md#registerremotedevice) | **Post** /v1/api/remote-devices | Register this device (the desktop app, on each start)
[**RemoveRemoteDevice**](RemoteDevicesAPI.md#removeremotedevice) | **Delete** /v1/api/remote-devices/{id} | Remove a device; its relay connections close
[**RenameRemoteDevice**](RemoteDevicesAPI.md#renameremotedevice) | **Patch** /v1/api/remote-devices/{id} | Rename a device
[**TurnOffRemoteDeviceBrowsers**](RemoteDevicesAPI.md#turnoffremotedevicebrowsers) | **Patch** /v1/api/remote-devices/{id}/browsers | Turn off browsers starting work on a device without asking



## ChallengeRemoteDevice

> RemoteChallenge ChallengeRemoteDevice(ctx, id).XOrganizationId(xOrganizationId).Execute()

Get a challenge the device answers with its key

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
	resp, r, err := apiClient.RemoteDevicesAPI.ChallengeRemoteDevice(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.ChallengeRemoteDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ChallengeRemoteDevice`: RemoteChallenge
	fmt.Fprintf(os.Stdout, "Response from `RemoteDevicesAPI.ChallengeRemoteDevice`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiChallengeRemoteDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RemoteChallenge**](RemoteChallenge.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ChallengeRemovedRemoteDevice

> RemoteRelinkChallenge ChallengeRemovedRemoteDevice(ctx).RelinkChallenge(relinkChallenge).XOrganizationId(xOrganizationId).Execute()

Get a challenge a removed device answers with its key to link again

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
	var relinkChallenge openapiclient.RelinkChallenge
	if err := json.Unmarshal([]byte("{\"publicKey\":\"MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY\"}"), &relinkChallenge); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RemoteDevicesAPI.ChallengeRemovedRemoteDevice(ctx).RelinkChallenge(relinkChallenge).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.ChallengeRemovedRemoteDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ChallengeRemovedRemoteDevice`: RemoteRelinkChallenge
	fmt.Fprintf(os.Stdout, "Response from `RemoteDevicesAPI.ChallengeRemovedRemoteDevice`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiChallengeRemovedRemoteDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **relinkChallenge** | [**RelinkChallenge**](RelinkChallenge.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RemoteRelinkChallenge**](RemoteRelinkChallenge.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConnectRemoteDevice

> RemoteConnect ConnectRemoteDevice(ctx, id).ConnectRemoteDevice(connectRemoteDevice).XOrganizationId(xOrganizationId).Execute()

Get a token to open the device's relay socket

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
	connectRemoteDevice := openapiclient.ConnectRemoteDevice{ConnectRemoteDeviceOneOf: openapiclient.NewConnectRemoteDeviceOneOf("Challenge_example", "Proof_example", "Role_example")} // ConnectRemoteDevice |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RemoteDevicesAPI.ConnectRemoteDevice(ctx, id).ConnectRemoteDevice(connectRemoteDevice).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.ConnectRemoteDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConnectRemoteDevice`: RemoteConnect
	fmt.Fprintf(os.Stdout, "Response from `RemoteDevicesAPI.ConnectRemoteDevice`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiConnectRemoteDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **connectRemoteDevice** | [**ConnectRemoteDevice**](ConnectRemoteDevice.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RemoteConnect**](RemoteConnect.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRemoteDevice

> RemoteDeviceName GetRemoteDevice(ctx, id).XOrganizationId(xOrganizationId).Execute()

Read one device of the caller's own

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
	resp, r, err := apiClient.RemoteDevicesAPI.GetRemoteDevice(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.GetRemoteDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetRemoteDevice`: RemoteDeviceName
	fmt.Fprintf(os.Stdout, "Response from `RemoteDevicesAPI.GetRemoteDevice`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetRemoteDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RemoteDeviceName**](RemoteDeviceName.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListRemoteDevices

> RemoteDevices ListRemoteDevices(ctx).XOrganizationId(xOrganizationId).Execute()

List the caller's devices and which are online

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
	resp, r, err := apiClient.RemoteDevicesAPI.ListRemoteDevices(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.ListRemoteDevices``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListRemoteDevices`: RemoteDevices
	fmt.Fprintf(os.Stdout, "Response from `RemoteDevicesAPI.ListRemoteDevices`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListRemoteDevicesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RemoteDevices**](RemoteDevices.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## NotifyPairedPhones

> NotifyPairedPhones(ctx, id).PairedAlert(pairedAlert).XOrganizationId(xOrganizationId).Execute()

Notify the signed-in person's paired phones about an agent on this device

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
	var pairedAlert openapiclient.PairedAlert
	if err := json.Unmarshal([]byte("{\"kind\":\"waiting\",\"project\":\"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\",\"tab\":\"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\",\"topic\":\"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\"}"), &pairedAlert); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.RemoteDevicesAPI.NotifyPairedPhones(ctx, id).PairedAlert(pairedAlert).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.NotifyPairedPhones``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiNotifyPairedPhonesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pairedAlert** | [**PairedAlert**](PairedAlert.md) |  |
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


## RegisterRemoteDevice

> RemoteDevice RegisterRemoteDevice(ctx).RegisterRemoteDevice(registerRemoteDevice).XOrganizationId(xOrganizationId).Execute()

Register this device (the desktop app, on each start)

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
	var registerRemoteDevice openapiclient.RegisterRemoteDevice
	if err := json.Unmarshal([]byte("{\"name\":\"text\",\"publicKey\":\"MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY\"}"), &registerRemoteDevice); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RemoteDevicesAPI.RegisterRemoteDevice(ctx).RegisterRemoteDevice(registerRemoteDevice).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.RegisterRemoteDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RegisterRemoteDevice`: RemoteDevice
	fmt.Fprintf(os.Stdout, "Response from `RemoteDevicesAPI.RegisterRemoteDevice`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiRegisterRemoteDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registerRemoteDevice** | [**RegisterRemoteDevice**](RegisterRemoteDevice.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RemoteDevice**](RemoteDevice.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemoveRemoteDevice

> RemoveRemoteDevice(ctx, id).XOrganizationId(xOrganizationId).Execute()

Remove a device; its relay connections close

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
	r, err := apiClient.RemoteDevicesAPI.RemoveRemoteDevice(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.RemoveRemoteDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRemoveRemoteDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RenameRemoteDevice

> RemoteDevice RenameRemoteDevice(ctx, id).RenameRemoteDevice(renameRemoteDevice).XOrganizationId(xOrganizationId).Execute()

Rename a device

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
	var renameRemoteDevice openapiclient.RenameRemoteDevice
	if err := json.Unmarshal([]byte("{\"name\":\"text\"}"), &renameRemoteDevice); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RemoteDevicesAPI.RenameRemoteDevice(ctx, id).RenameRemoteDevice(renameRemoteDevice).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.RenameRemoteDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RenameRemoteDevice`: RemoteDevice
	fmt.Fprintf(os.Stdout, "Response from `RemoteDevicesAPI.RenameRemoteDevice`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiRenameRemoteDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **renameRemoteDevice** | [**RenameRemoteDevice**](RenameRemoteDevice.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RemoteDevice**](RemoteDevice.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TurnOffRemoteDeviceBrowsers

> RemoteDevice TurnOffRemoteDeviceBrowsers(ctx, id).BrowsersOff(browsersOff).XOrganizationId(xOrganizationId).Execute()

Turn off browsers starting work on a device without asking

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
	var browsersOff openapiclient.BrowsersOff
	if err := json.Unmarshal([]byte("{\"browsers\":\"off\"}"), &browsersOff); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RemoteDevicesAPI.TurnOffRemoteDeviceBrowsers(ctx, id).BrowsersOff(browsersOff).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RemoteDevicesAPI.TurnOffRemoteDeviceBrowsers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TurnOffRemoteDeviceBrowsers`: RemoteDevice
	fmt.Fprintf(os.Stdout, "Response from `RemoteDevicesAPI.TurnOffRemoteDeviceBrowsers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiTurnOffRemoteDeviceBrowsersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **browsersOff** | [**BrowsersOff**](BrowsersOff.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**RemoteDevice**](RemoteDevice.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

