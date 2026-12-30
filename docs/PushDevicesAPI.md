# PushDevicesAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**RegisterPushDevice**](PushDevicesAPI.md#registerpushdevice) | **Put** /v1/api/push-devices | Register this phone for push alerts
[**UnregisterPushDevice**](PushDevicesAPI.md#unregisterpushdevice) | **Delete** /v1/api/push-devices | Stop push alerts to this phone



## RegisterPushDevice

> RegisterPushDevice(ctx).RegisterPushDevice(registerPushDevice).XOrganizationId(xOrganizationId).Execute()

Register this phone for push alerts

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
	var registerPushDevice openapiclient.RegisterPushDevice
	if err := json.Unmarshal([]byte("{\"platform\":\"ios\",\"token\":\"text\"}"), &registerPushDevice); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.PushDevicesAPI.RegisterPushDevice(ctx).RegisterPushDevice(registerPushDevice).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PushDevicesAPI.RegisterPushDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiRegisterPushDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registerPushDevice** | [**RegisterPushDevice**](RegisterPushDevice.md) |  |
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


## UnregisterPushDevice

> UnregisterPushDevice(ctx).UnregisterPushDevice(unregisterPushDevice).XOrganizationId(xOrganizationId).Execute()

Stop push alerts to this phone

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
	var unregisterPushDevice openapiclient.UnregisterPushDevice
	if err := json.Unmarshal([]byte("{\"token\":\"text\"}"), &unregisterPushDevice); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.PushDevicesAPI.UnregisterPushDevice(ctx).UnregisterPushDevice(unregisterPushDevice).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PushDevicesAPI.UnregisterPushDevice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiUnregisterPushDeviceRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **unregisterPushDevice** | [**UnregisterPushDevice**](UnregisterPushDevice.md) |  |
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

