# ClustersAPI

All URIs are relative to *https://server.hlix.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApplyProjectClusters**](ClustersAPI.md#applyprojectclusters) | **Post** /v1/api/projects/{id}/clusters/apply | Apply the cluster files of a project
[**AttachProjectCluster**](ClustersAPI.md#attachprojectcluster) | **Post** /v1/api/projects/{id}/clusters/attach | Attach a cluster to a project
[**CheckCluster**](ClustersAPI.md#checkcluster) | **Post** /v1/api/clusters/check | Check cluster files with the compiler
[**CreateCluster**](ClustersAPI.md#createcluster) | **Post** /v1/api/clusters | Create a cluster from checked files
[**DeleteCluster**](ClustersAPI.md#deletecluster) | **Delete** /v1/api/clusters/{id} | Delete a workspace cluster
[**DetachProjectCluster**](ClustersAPI.md#detachprojectcluster) | **Post** /v1/api/projects/{id}/clusters/detach | Detach a cluster from a project
[**DraftCluster**](ClustersAPI.md#draftcluster) | **Post** /v1/api/clusters/draft | Draft a cluster from a sentence
[**EstimateClusterBenchmark**](ClustersAPI.md#estimateclusterbenchmark) | **Get** /v1/api/clusters/{id}/benchmarks/{name}/estimate | Estimate what a benchmark run would cost on a project
[**GetCluster**](ClustersAPI.md#getcluster) | **Get** /v1/api/clusters/{id} | Read one cluster
[**GetClusterBenchmarkReplayOptions**](ClustersAPI.md#getclusterbenchmarkreplayoptions) | **Get** /v1/api/clusters/{id}/benchmark-replay-options | List the revisions and the past cycles a replay can choose
[**GetClusterBenchmarkRun**](ClustersAPI.md#getclusterbenchmarkrun) | **Get** /v1/api/clusters/{id}/benchmark-runs/{runId} | Read one benchmark run with each case
[**GetClusterFiles**](ClustersAPI.md#getclusterfiles) | **Get** /v1/api/clusters/{id}/files | Read the files of a cluster
[**GetClusterFlow**](ClustersAPI.md#getclusterflow) | **Get** /v1/api/clusters/{id}/flow | Read how fast the cycles of a cluster move and how often review passes first
[**GetClusterWork**](ClustersAPI.md#getclusterwork) | **Get** /v1/api/clusters/{id}/work | Count what is in each stage of a cluster now
[**ListClusterAgents**](ClustersAPI.md#listclusteragents) | **Get** /v1/api/clusters/{id}/agents | List who does the stages of a cluster
[**ListClusterBenchmarkRuns**](ClustersAPI.md#listclusterbenchmarkruns) | **Get** /v1/api/clusters/{id}/benchmarks/{name}/runs | List the runs of a benchmark
[**ListClusterBenchmarks**](ClustersAPI.md#listclusterbenchmarks) | **Get** /v1/api/clusters/{id}/benchmarks | List the benchmarks of a cluster
[**ListClusterCostDays**](ClustersAPI.md#listclustercostdays) | **Get** /v1/api/clusters/{id}/costs | List what a cluster was charged for each day
[**ListClusterGrowthCampaigns**](ClustersAPI.md#listclustergrowthcampaigns) | **Get** /v1/api/clusters/{id}/growth/campaigns | List the campaigns of every project that attaches a growth cluster
[**ListClusterGrowthInbox**](ClustersAPI.md#listclustergrowthinbox) | **Get** /v1/api/clusters/{id}/growth/inbox | List the reply threads of every project that attaches a growth cluster
[**ListClusterGrowthLeads**](ClustersAPI.md#listclustergrowthleads) | **Get** /v1/api/clusters/{id}/growth/leads | List the leads of every project that attaches a growth cluster
[**ListClusterGrowthSent**](ClustersAPI.md#listclustergrowthsent) | **Get** /v1/api/clusters/{id}/growth/sent | List everyone an email left for, across every project that attaches a growth cluster
[**ListClusterScoreDays**](ClustersAPI.md#listclusterscoredays) | **Get** /v1/api/clusters/{id}/scores/daily | Count the scores of a cluster for each day
[**ListClusterScores**](ClustersAPI.md#listclusterscores) | **Get** /v1/api/clusters/{id}/scores | List what the scorers of a cluster made of its runs
[**ListClusterStageItems**](ClustersAPI.md#listclusterstageitems) | **Get** /v1/api/clusters/{id}/work/{stage} | List what is in one stage of a cluster
[**ListClusterTemplates**](ClustersAPI.md#listclustertemplates) | **Get** /v1/api/clusters/templates | List the public cluster templates
[**ListClusterTriggers**](ClustersAPI.md#listclustertriggers) | **Get** /v1/api/clusters/{id}/triggers | List what each trigger of a cluster does across its projects
[**ListClusters**](ClustersAPI.md#listclusters) | **Get** /v1/api/clusters | List the clusters of the workspace
[**ListProjectClusterReferences**](ClustersAPI.md#listprojectclusterreferences) | **Get** /v1/api/projects/{id}/clusters/references | List the shared clusters a project uses
[**ListProjectClusterTriggers**](ClustersAPI.md#listprojectclustertriggers) | **Get** /v1/api/projects/{id}/clusters/triggers | List what each cluster trigger of a project does
[**ListProjectClusters**](ClustersAPI.md#listprojectclusters) | **Get** /v1/api/projects/{id}/clusters | List the clusters of a project
[**ListRuns**](ClustersAPI.md#listruns) | **Get** /v1/api/runs | List the runs of the workspace
[**OpenClusterBenchmarkFixPullRequest**](ClustersAPI.md#openclusterbenchmarkfixpullrequest) | **Post** /v1/api/clusters/{id}/benchmark-runs/{runId}/fix-pr | Open one repair pull request for a benchmark regression
[**StartClusterBenchmarkRun**](ClustersAPI.md#startclusterbenchmarkrun) | **Post** /v1/api/clusters/{id}/benchmarks/{name}/runs | Start a benchmark run on a project
[**StopClusterBenchmarkRun**](ClustersAPI.md#stopclusterbenchmarkrun) | **Post** /v1/api/clusters/{id}/benchmark-runs/{runId}/stop | Stop a benchmark run
[**UpdateCluster**](ClustersAPI.md#updatecluster) | **Patch** /v1/api/clusters/{id} | Rename a workspace cluster
[**WriteClusterFiles**](ClustersAPI.md#writeclusterfiles) | **Put** /v1/api/clusters/{id}/files | Replace the files of a workspace cluster



## ApplyProjectClusters

> ProjectClustersApply ApplyProjectClusters(ctx, id).ProjectClustersApplyBody(projectClustersApplyBody).XOrganizationId(xOrganizationId).Execute()

Apply the cluster files of a project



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
	var projectClustersApplyBody openapiclient.ProjectClustersApplyBody
	if err := json.Unmarshal([]byte("{\"files\":{\"key\":\"text\"}}"), &projectClustersApplyBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ApplyProjectClusters(ctx, id).ProjectClustersApplyBody(projectClustersApplyBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ApplyProjectClusters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApplyProjectClusters`: ProjectClustersApply
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ApplyProjectClusters`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiApplyProjectClustersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectClustersApplyBody** | [**ProjectClustersApplyBody**](ProjectClustersApplyBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ProjectClustersApply**](ProjectClustersApply.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## AttachProjectCluster

> ProjectClusterChange AttachProjectCluster(ctx, id).ProjectClusterChangeBody(projectClusterChangeBody).XOrganizationId(xOrganizationId).Execute()

Attach a cluster to a project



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
	var projectClusterChangeBody openapiclient.ProjectClusterChangeBody
	if err := json.Unmarshal([]byte("{\"cluster\":\"text\"}"), &projectClusterChangeBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.AttachProjectCluster(ctx, id).ProjectClusterChangeBody(projectClusterChangeBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.AttachProjectCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AttachProjectCluster`: ProjectClusterChange
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.AttachProjectCluster`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiAttachProjectClusterRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectClusterChangeBody** | [**ProjectClusterChangeBody**](ProjectClusterChangeBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ProjectClusterChange**](ProjectClusterChange.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CheckCluster

> ClusterCheck CheckCluster(ctx).ClusterCheckBody(clusterCheckBody).XOrganizationId(xOrganizationId).Execute()

Check cluster files with the compiler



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
	var clusterCheckBody openapiclient.ClusterCheckBody
	if err := json.Unmarshal([]byte("{\"files\":[{\"content\":\"text\",\"path\":\"text\"}]}"), &clusterCheckBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.CheckCluster(ctx).ClusterCheckBody(clusterCheckBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.CheckCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CheckCluster`: ClusterCheck
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.CheckCluster`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCheckClusterRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clusterCheckBody** | [**ClusterCheckBody**](ClusterCheckBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterCheck**](ClusterCheck.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCluster

> ClusterCreated CreateCluster(ctx).ClusterCreateBody(clusterCreateBody).XOrganizationId(xOrganizationId).Execute()

Create a cluster from checked files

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
	var clusterCreateBody openapiclient.ClusterCreateBody
	if err := json.Unmarshal([]byte("{\"files\":[{\"content\":\"text\",\"path\":\"text\"}],\"name\":\"text\"}"), &clusterCreateBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.CreateCluster(ctx).ClusterCreateBody(clusterCreateBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.CreateCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCluster`: ClusterCreated
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.CreateCluster`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiCreateClusterRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clusterCreateBody** | [**ClusterCreateBody**](ClusterCreateBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterCreated**](ClusterCreated.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteCluster

> ClusterDeleted DeleteCluster(ctx, id).XOrganizationId(xOrganizationId).Execute()

Delete a workspace cluster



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
	resp, r, err := apiClient.ClustersAPI.DeleteCluster(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.DeleteCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteCluster`: ClusterDeleted
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.DeleteCluster`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDeleteClusterRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterDeleted**](ClusterDeleted.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DetachProjectCluster

> ProjectClusterChange DetachProjectCluster(ctx, id).ProjectClusterChangeBody(projectClusterChangeBody).XOrganizationId(xOrganizationId).Execute()

Detach a cluster from a project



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
	var projectClusterChangeBody openapiclient.ProjectClusterChangeBody
	if err := json.Unmarshal([]byte("{\"cluster\":\"text\"}"), &projectClusterChangeBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.DetachProjectCluster(ctx, id).ProjectClusterChangeBody(projectClusterChangeBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.DetachProjectCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DetachProjectCluster`: ProjectClusterChange
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.DetachProjectCluster`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiDetachProjectClusterRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectClusterChangeBody** | [**ProjectClusterChangeBody**](ProjectClusterChangeBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ProjectClusterChange**](ProjectClusterChange.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DraftCluster

> ClusterDraft DraftCluster(ctx).ClusterDraftBody(clusterDraftBody).XOrganizationId(xOrganizationId).Execute()

Draft a cluster from a sentence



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
	var clusterDraftBody openapiclient.ClusterDraftBody
	if err := json.Unmarshal([]byte("{\"prompt\":\"text\"}"), &clusterDraftBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.DraftCluster(ctx).ClusterDraftBody(clusterDraftBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.DraftCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DraftCluster`: ClusterDraft
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.DraftCluster`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiDraftClusterRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clusterDraftBody** | [**ClusterDraftBody**](ClusterDraftBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterDraft**](ClusterDraft.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EstimateClusterBenchmark

> ClusterBenchmarkEstimate EstimateClusterBenchmark(ctx, id, name).ProjectId(projectId).RevisionId(revisionId).CycleIds(cycleIds).XOrganizationId(xOrganizationId).Execute()

Estimate what a benchmark run would cost on a project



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
	name := "name_example" // string |
	projectId := "projectId_example" // string | The project the cases would run on. (optional)
	revisionId := "revisionId_example" // string | For a replay: the revision of the cluster whose benchmark scorers judge it; the current revision when omitted. (optional)
	cycleIds := "cycleIds_example" // string | For a replay: comma-separated ids of finished work cycles of the project with a base commit, at most 50. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.EstimateClusterBenchmark(ctx, id, name).ProjectId(projectId).RevisionId(revisionId).CycleIds(cycleIds).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.EstimateClusterBenchmark``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EstimateClusterBenchmark`: ClusterBenchmarkEstimate
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.EstimateClusterBenchmark`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**name** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiEstimateClusterBenchmarkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **projectId** | **string** | The project the cases would run on. |
 **revisionId** | **string** | For a replay: the revision of the cluster whose benchmark scorers judge it; the current revision when omitted. |
 **cycleIds** | **string** | For a replay: comma-separated ids of finished work cycles of the project with a base commit, at most 50. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterBenchmarkEstimate**](ClusterBenchmarkEstimate.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCluster

> ClusterDetail GetCluster(ctx, id).XOrganizationId(xOrganizationId).Execute()

Read one cluster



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
	resp, r, err := apiClient.ClustersAPI.GetCluster(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.GetCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCluster`: ClusterDetail
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.GetCluster`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetClusterRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterDetail**](ClusterDetail.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClusterBenchmarkReplayOptions

> ClusterBenchmarkReplayOptions GetClusterBenchmarkReplayOptions(ctx, id).ProjectId(projectId).RevisionCursor(revisionCursor).CycleCursor(cycleCursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List the revisions and the past cycles a replay can choose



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
	projectId := "projectId_example" // string | The project whose finished cycles are listed. (optional)
	revisionCursor := "revisionCursor_example" // string | The `revisionNextCursor` of the page before. (optional)
	cycleCursor := "cycleCursor_example" // string | The `cycleNextCursor` of the page before. (optional)
	limit := "limit_example" // string | How many rows each list holds: 1 to 50, 20 when omitted. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.GetClusterBenchmarkReplayOptions(ctx, id).ProjectId(projectId).RevisionCursor(revisionCursor).CycleCursor(cycleCursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.GetClusterBenchmarkReplayOptions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClusterBenchmarkReplayOptions`: ClusterBenchmarkReplayOptions
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.GetClusterBenchmarkReplayOptions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetClusterBenchmarkReplayOptionsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectId** | **string** | The project whose finished cycles are listed. |
 **revisionCursor** | **string** | The &#x60;revisionNextCursor&#x60; of the page before. |
 **cycleCursor** | **string** | The &#x60;cycleNextCursor&#x60; of the page before. |
 **limit** | **string** | How many rows each list holds: 1 to 50, 20 when omitted. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterBenchmarkReplayOptions**](ClusterBenchmarkReplayOptions.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClusterBenchmarkRun

> ClusterBenchmarkRun GetClusterBenchmarkRun(ctx, id, runId).XOrganizationId(xOrganizationId).Execute()

Read one benchmark run with each case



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
	runId := "runId_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.GetClusterBenchmarkRun(ctx, id, runId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.GetClusterBenchmarkRun``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClusterBenchmarkRun`: ClusterBenchmarkRun
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.GetClusterBenchmarkRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**runId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetClusterBenchmarkRunRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterBenchmarkRun**](ClusterBenchmarkRun.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClusterFiles

> ClusterFiles GetClusterFiles(ctx, id).Source(source).XOrganizationId(xOrganizationId).Execute()

Read the files of a cluster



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
	source := "source_example" // string | `repository` reads a project cluster from its repository. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.GetClusterFiles(ctx, id).Source(source).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.GetClusterFiles``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClusterFiles`: ClusterFiles
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.GetClusterFiles`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetClusterFilesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **source** | **string** | &#x60;repository&#x60; reads a project cluster from its repository. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterFiles**](ClusterFiles.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClusterFlow

> ClusterFlow GetClusterFlow(ctx, id).From(from).XOrganizationId(xOrganizationId).Execute()

Read how fast the cycles of a cluster move and how often review passes first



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
	from := "from_example" // string | Start of the range (ISO 8601), at most 90 days back; a longer range is refused with `range_too_long`. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.GetClusterFlow(ctx, id).From(from).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.GetClusterFlow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClusterFlow`: ClusterFlow
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.GetClusterFlow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetClusterFlowRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **from** | **string** | Start of the range (ISO 8601), at most 90 days back; a longer range is refused with &#x60;range_too_long&#x60;. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterFlow**](ClusterFlow.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClusterWork

> ClusterWork GetClusterWork(ctx, id).XOrganizationId(xOrganizationId).Execute()

Count what is in each stage of a cluster now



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
	resp, r, err := apiClient.ClustersAPI.GetClusterWork(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.GetClusterWork``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClusterWork`: ClusterWork
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.GetClusterWork`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiGetClusterWorkRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterWork**](ClusterWork.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterAgents

> []ClusterAgentListResponseInner ListClusterAgents(ctx, id).XOrganizationId(xOrganizationId).Execute()

List who does the stages of a cluster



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
	resp, r, err := apiClient.ClustersAPI.ListClusterAgents(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterAgents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterAgents`: []ClusterAgentListResponseInner
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterAgents`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterAgentsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]ClusterAgentListResponseInner**](ClusterAgentListResponseInner.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterBenchmarkRuns

> ClusterBenchmarkRunList ListClusterBenchmarkRuns(ctx, id, name).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List the runs of a benchmark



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
	name := "name_example" // string |
	cursor := "cursor_example" // string | The `nextCursor` of the page before. (optional)
	limit := "limit_example" // string | How many runs a page holds: 1 to 100, 20 when omitted. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListClusterBenchmarkRuns(ctx, id, name).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterBenchmarkRuns``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterBenchmarkRuns`: ClusterBenchmarkRunList
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterBenchmarkRuns`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**name** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterBenchmarkRunsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **cursor** | **string** | The &#x60;nextCursor&#x60; of the page before. |
 **limit** | **string** | How many runs a page holds: 1 to 100, 20 when omitted. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterBenchmarkRunList**](ClusterBenchmarkRunList.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterBenchmarks

> ClusterBenchmarkList ListClusterBenchmarks(ctx, id).XOrganizationId(xOrganizationId).Execute()

List the benchmarks of a cluster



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
	resp, r, err := apiClient.ClustersAPI.ListClusterBenchmarks(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterBenchmarks``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterBenchmarks`: ClusterBenchmarkList
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterBenchmarks`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterBenchmarksRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterBenchmarkList**](ClusterBenchmarkList.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterCostDays

> ClusterCostDays ListClusterCostDays(ctx, id).From(from).XOrganizationId(xOrganizationId).Execute()

List what a cluster was charged for each day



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
	from := "from_example" // string | Start of the range (ISO 8601), at most 90 days back; a longer range is refused with `range_too_long`. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListClusterCostDays(ctx, id).From(from).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterCostDays``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterCostDays`: ClusterCostDays
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterCostDays`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterCostDaysRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **from** | **string** | Start of the range (ISO 8601), at most 90 days back; a longer range is refused with &#x60;range_too_long&#x60;. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterCostDays**](ClusterCostDays.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterGrowthCampaigns

> ClusterGrowthCampaigns ListClusterGrowthCampaigns(ctx, id).XOrganizationId(xOrganizationId).Execute()

List the campaigns of every project that attaches a growth cluster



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
	resp, r, err := apiClient.ClustersAPI.ListClusterGrowthCampaigns(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterGrowthCampaigns``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterGrowthCampaigns`: ClusterGrowthCampaigns
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterGrowthCampaigns`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterGrowthCampaignsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterGrowthCampaigns**](ClusterGrowthCampaigns.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterGrowthInbox

> ClusterGrowthInbox ListClusterGrowthInbox(ctx, id).Cursor(cursor).Filter(filter).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List the reply threads of every project that attaches a growth cluster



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
	cursor := "cursor_example" // string | The `nextCursor` of the page before. (optional)
	filter := "filter_example" // string | Only threads that need a reply, are hot, have replies, and so on. (optional)
	limit := "limit_example" // string | How many threads a page holds: 1 to 100, 50 when omitted. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListClusterGrowthInbox(ctx, id).Cursor(cursor).Filter(filter).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterGrowthInbox``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterGrowthInbox`: ClusterGrowthInbox
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterGrowthInbox`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterGrowthInboxRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **cursor** | **string** | The &#x60;nextCursor&#x60; of the page before. |
 **filter** | **string** | Only threads that need a reply, are hot, have replies, and so on. |
 **limit** | **string** | How many threads a page holds: 1 to 100, 50 when omitted. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterGrowthInbox**](ClusterGrowthInbox.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterGrowthLeads

> ClusterGrowthLeads ListClusterGrowthLeads(ctx, id).Cursor(cursor).Query(query).PlayId(playId).Status(status).MinFit(minFit).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List the leads of every project that attaches a growth cluster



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
	cursor := "cursor_example" // string | The `nextCursor` of the page before. (optional)
	query := "query_example" // string | Text in the company, domain, person, address, title or evidence. (optional)
	playId := "playId_example" // string | Only this campaign. (optional)
	status := "status_example" // string | Only leads in this status. (optional)
	minFit := "minFit_example" // string | Only leads with a fit score of at least this (0 to 100). (optional)
	limit := "limit_example" // string | How many leads a page holds: 1 to 100, 50 when omitted. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListClusterGrowthLeads(ctx, id).Cursor(cursor).Query(query).PlayId(playId).Status(status).MinFit(minFit).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterGrowthLeads``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterGrowthLeads`: ClusterGrowthLeads
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterGrowthLeads`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterGrowthLeadsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **cursor** | **string** | The &#x60;nextCursor&#x60; of the page before. |
 **query** | **string** | Text in the company, domain, person, address, title or evidence. |
 **playId** | **string** | Only this campaign. |
 **status** | **string** | Only leads in this status. |
 **minFit** | **string** | Only leads with a fit score of at least this (0 to 100). |
 **limit** | **string** | How many leads a page holds: 1 to 100, 50 when omitted. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterGrowthLeads**](ClusterGrowthLeads.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterGrowthSent

> ClusterGrowthSent ListClusterGrowthSent(ctx, id).Cursor(cursor).PlayId(playId).State(state).Query(query).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List everyone an email left for, across every project that attaches a growth cluster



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
	cursor := "cursor_example" // string | The `nextCursor` of the page before. (optional)
	playId := "playId_example" // string | Only this campaign. (optional)
	state := "state_example" // string | Only people in this state. (optional)
	query := "query_example" // string | Part of a name, company or email address. (optional)
	limit := "limit_example" // string | How many rows a page holds: 1 to 100, 50 when omitted. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListClusterGrowthSent(ctx, id).Cursor(cursor).PlayId(playId).State(state).Query(query).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterGrowthSent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterGrowthSent`: ClusterGrowthSent
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterGrowthSent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterGrowthSentRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **cursor** | **string** | The &#x60;nextCursor&#x60; of the page before. |
 **playId** | **string** | Only this campaign. |
 **state** | **string** | Only people in this state. |
 **query** | **string** | Part of a name, company or email address. |
 **limit** | **string** | How many rows a page holds: 1 to 100, 50 when omitted. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterGrowthSent**](ClusterGrowthSent.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterScoreDays

> ClusterScoreDays ListClusterScoreDays(ctx, id).From(from).XOrganizationId(xOrganizationId).Execute()

Count the scores of a cluster for each day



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
	from := "from_example" // string | Start of the range (ISO 8601), at most 90 days back; a longer range is refused with `range_too_long`. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListClusterScoreDays(ctx, id).From(from).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterScoreDays``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterScoreDays`: ClusterScoreDays
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterScoreDays`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterScoreDaysRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **from** | **string** | Start of the range (ISO 8601), at most 90 days back; a longer range is refused with &#x60;range_too_long&#x60;. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterScoreDays**](ClusterScoreDays.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterScores

> ClusterScoreList ListClusterScores(ctx, id).Scorer(scorer).From(from).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List what the scorers of a cluster made of its runs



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
	scorer := "scorer_example" // string | Only the scores of this scorer. (optional)
	from := "from_example" // string | Only scores made at or after this time (ISO 8601). (optional)
	cursor := "cursor_example" // string | The `nextCursor` of the page before. (optional)
	limit := "limit_example" // string | How many scores a page holds: 1 to 200, 50 when omitted. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListClusterScores(ctx, id).Scorer(scorer).From(from).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterScores``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterScores`: ClusterScoreList
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterScores`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterScoresRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **scorer** | **string** | Only the scores of this scorer. |
 **from** | **string** | Only scores made at or after this time (ISO 8601). |
 **cursor** | **string** | The &#x60;nextCursor&#x60; of the page before. |
 **limit** | **string** | How many scores a page holds: 1 to 200, 50 when omitted. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterScoreList**](ClusterScoreList.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterStageItems

> ClusterStageItems ListClusterStageItems(ctx, id, stage).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()

List what is in one stage of a cluster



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
	stage := "stage_example" // string |
	cursor := "cursor_example" // string | The `nextCursor` of the page before. (optional)
	limit := "limit_example" // string | How many items a page holds: 1 to 100, 25 when omitted. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListClusterStageItems(ctx, id, stage).Cursor(cursor).Limit(limit).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterStageItems``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterStageItems`: ClusterStageItems
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterStageItems`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**stage** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterStageItemsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **cursor** | **string** | The &#x60;nextCursor&#x60; of the page before. |
 **limit** | **string** | How many items a page holds: 1 to 100, 25 when omitted. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterStageItems**](ClusterStageItems.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterTemplates

> []ClusterTemplateListResponseInner ListClusterTemplates(ctx).XOrganizationId(xOrganizationId).Execute()

List the public cluster templates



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
	resp, r, err := apiClient.ClustersAPI.ListClusterTemplates(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterTemplates``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterTemplates`: []ClusterTemplateListResponseInner
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterTemplates`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListClusterTemplatesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]ClusterTemplateListResponseInner**](ClusterTemplateListResponseInner.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusterTriggers

> []ClusterTriggerListResponseInner ListClusterTriggers(ctx, id).XOrganizationId(xOrganizationId).Execute()

List what each trigger of a cluster does across its projects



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
	resp, r, err := apiClient.ClustersAPI.ListClusterTriggers(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusterTriggers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusterTriggers`: []ClusterTriggerListResponseInner
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusterTriggers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListClusterTriggersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]ClusterTriggerListResponseInner**](ClusterTriggerListResponseInner.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListClusters

> []ClusterListResponseInner ListClusters(ctx).XOrganizationId(xOrganizationId).Execute()

List the clusters of the workspace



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
	resp, r, err := apiClient.ClustersAPI.ListClusters(ctx).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListClusters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListClusters`: []ClusterListResponseInner
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListClusters`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListClustersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]ClusterListResponseInner**](ClusterListResponseInner.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListProjectClusterReferences

> ProjectClusterReferences ListProjectClusterReferences(ctx, id).XOrganizationId(xOrganizationId).Execute()

List the shared clusters a project uses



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
	resp, r, err := apiClient.ClustersAPI.ListProjectClusterReferences(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListProjectClusterReferences``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListProjectClusterReferences`: ProjectClusterReferences
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListProjectClusterReferences`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListProjectClusterReferencesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ProjectClusterReferences**](ProjectClusterReferences.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListProjectClusterTriggers

> []ProjectTriggerListResponseInner ListProjectClusterTriggers(ctx, id).XOrganizationId(xOrganizationId).Execute()

List what each cluster trigger of a project does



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
	resp, r, err := apiClient.ClustersAPI.ListProjectClusterTriggers(ctx, id).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListProjectClusterTriggers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListProjectClusterTriggers`: []ProjectTriggerListResponseInner
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListProjectClusterTriggers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListProjectClusterTriggersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]ProjectTriggerListResponseInner**](ProjectTriggerListResponseInner.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListProjectClusters

> []ProjectClusterListResponseInner ListProjectClusters(ctx, id).Detached(detached).XOrganizationId(xOrganizationId).Execute()

List the clusters of a project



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
	detached := "detached_example" // string | `true` also lists every cluster the project no longer has that was charged, merged or still works there in the week, marked `detached`, so the week's charges add up. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListProjectClusters(ctx, id).Detached(detached).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListProjectClusters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListProjectClusters`: []ProjectClusterListResponseInner
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListProjectClusters`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiListProjectClustersRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **detached** | **string** | &#x60;true&#x60; also lists every cluster the project no longer has that was charged, merged or still works there in the week, marked &#x60;detached&#x60;, so the week&#39;s charges add up. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**[]ProjectClusterListResponseInner**](ProjectClusterListResponseInner.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListRuns

> WorkspaceRunList ListRuns(ctx).ClusterId(clusterId).ProjectId(projectId).State(state).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()

List the runs of the workspace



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
	clusterId := "clusterId_example" // string | Only runs under this cluster: a built-in's name or a cluster's id. (optional)
	projectId := "projectId_example" // string | Only runs of this project. (optional)
	state := "state_example" // string | Only runs in this state: `running`, `succeeded`, `failed` or `stopped`. (optional)
	cursor := "cursor_example" // string | The `nextCursor` of the page before. (optional)
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.ListRuns(ctx).ClusterId(clusterId).ProjectId(projectId).State(state).Cursor(cursor).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.ListRuns``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListRuns`: WorkspaceRunList
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.ListRuns`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Pass optional parameters through the `apiListRunsRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clusterId** | **string** | Only runs under this cluster: a built-in&#39;s name or a cluster&#39;s id. |
 **projectId** | **string** | Only runs of this project. |
 **state** | **string** | Only runs in this state: &#x60;running&#x60;, &#x60;succeeded&#x60;, &#x60;failed&#x60; or &#x60;stopped&#x60;. |
 **cursor** | **string** | The &#x60;nextCursor&#x60; of the page before. |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**WorkspaceRunList**](WorkspaceRunList.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## OpenClusterBenchmarkFixPullRequest

> ClusterBenchmarkFixPr OpenClusterBenchmarkFixPullRequest(ctx, id, runId).ClusterBenchmarkFixPrBody(clusterBenchmarkFixPrBody).XOrganizationId(xOrganizationId).Execute()

Open one repair pull request for a benchmark regression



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
	runId := "runId_example" // string |
	var clusterBenchmarkFixPrBody openapiclient.ClusterBenchmarkFixPrBody
	if err := json.Unmarshal([]byte("{\"baselineRunId\":\"text\"}"), &clusterBenchmarkFixPrBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.OpenClusterBenchmarkFixPullRequest(ctx, id, runId).ClusterBenchmarkFixPrBody(clusterBenchmarkFixPrBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.OpenClusterBenchmarkFixPullRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `OpenClusterBenchmarkFixPullRequest`: ClusterBenchmarkFixPr
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.OpenClusterBenchmarkFixPullRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**runId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiOpenClusterBenchmarkFixPullRequestRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **clusterBenchmarkFixPrBody** | [**ClusterBenchmarkFixPrBody**](ClusterBenchmarkFixPrBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterBenchmarkFixPr**](ClusterBenchmarkFixPr.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StartClusterBenchmarkRun

> ClusterBenchmarkRun StartClusterBenchmarkRun(ctx, id, name).ClusterBenchmarkStartBody(clusterBenchmarkStartBody).XOrganizationId(xOrganizationId).Execute()

Start a benchmark run on a project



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
	name := "name_example" // string |
	var clusterBenchmarkStartBody openapiclient.ClusterBenchmarkStartBody
	if err := json.Unmarshal([]byte("{\"confirmEstimateMicros\":1,\"projectId\":\"text\"}"), &clusterBenchmarkStartBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.StartClusterBenchmarkRun(ctx, id, name).ClusterBenchmarkStartBody(clusterBenchmarkStartBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.StartClusterBenchmarkRun``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StartClusterBenchmarkRun`: ClusterBenchmarkRun
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.StartClusterBenchmarkRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**name** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiStartClusterBenchmarkRunRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **clusterBenchmarkStartBody** | [**ClusterBenchmarkStartBody**](ClusterBenchmarkStartBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterBenchmarkRun**](ClusterBenchmarkRun.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StopClusterBenchmarkRun

> ClusterBenchmarkRun StopClusterBenchmarkRun(ctx, id, runId).XOrganizationId(xOrganizationId).Execute()

Stop a benchmark run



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
	runId := "runId_example" // string |
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.StopClusterBenchmarkRun(ctx, id, runId).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.StopClusterBenchmarkRun``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StopClusterBenchmarkRun`: ClusterBenchmarkRun
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.StopClusterBenchmarkRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |
**runId** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiStopClusterBenchmarkRunRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterBenchmarkRun**](ClusterBenchmarkRun.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateCluster

> ClusterRenamed UpdateCluster(ctx, id).ClusterPatchBody(clusterPatchBody).XOrganizationId(xOrganizationId).Execute()

Rename a workspace cluster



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
	var clusterPatchBody openapiclient.ClusterPatchBody
	if err := json.Unmarshal([]byte("{}"), &clusterPatchBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.UpdateCluster(ctx, id).ClusterPatchBody(clusterPatchBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.UpdateCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateCluster`: ClusterRenamed
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.UpdateCluster`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiUpdateClusterRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **clusterPatchBody** | [**ClusterPatchBody**](ClusterPatchBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterRenamed**](ClusterRenamed.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## WriteClusterFiles

> ClusterFilesWritten WriteClusterFiles(ctx, id).ClusterFilesWriteBody(clusterFilesWriteBody).XOrganizationId(xOrganizationId).Execute()

Replace the files of a workspace cluster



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
	var clusterFilesWriteBody openapiclient.ClusterFilesWriteBody
	if err := json.Unmarshal([]byte("{\"baseRevisionId\":\"text\",\"files\":{\"key\":\"text\"}}"), &clusterFilesWriteBody); err != nil {
		panic(err)
	}
	xOrganizationId := os.Getenv("HLIX_WORKSPACE_ID") // string | The workspace (organization) to act in. Omitted, the session's active organization is used. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClustersAPI.WriteClusterFiles(ctx, id).ClusterFilesWriteBody(clusterFilesWriteBody).XOrganizationId(xOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClustersAPI.WriteClusterFiles``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WriteClusterFiles`: ClusterFilesWritten
	fmt.Fprintf(os.Stdout, "Response from `ClustersAPI.WriteClusterFiles`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  |

### Other Parameters

Pass optional parameters through the `apiWriteClusterFilesRequest` request builder.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **clusterFilesWriteBody** | [**ClusterFilesWriteBody**](ClusterFilesWriteBody.md) |  |
 **xOrganizationId** | **string** | The workspace (organization) to act in. Omitted, the session&#39;s active organization is used. |

### Return type

[**ClusterFilesWritten**](ClusterFilesWritten.md)

### Authorization

[apiKey](../README.md#apikey), [sessionCookie](../README.md#sessioncookie)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

