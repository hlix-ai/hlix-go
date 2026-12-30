# ClusterInsightsReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterId** | **NullableString** |  |
**Clusters** | [**[]ClusterInsightsReportClustersInner**](ClusterInsightsReportClustersInner.md) |  |
**CostDays** | [**[]ClusterCostDaysDaysInner**](ClusterCostDaysDaysInner.md) |  |
**Cut** | **bool** |  |
**Delivery** | [**ClusterInsightsReportDelivery**](ClusterInsightsReportDelivery.md) |  |
**Flow** | [**ClusterInsightsReportFlow**](ClusterInsightsReportFlow.md) |  |
**GeneratedAt** | **string** |  |
**Period** | [**AgencyBillingReportPeriod**](AgencyBillingReportPeriod.md) |  |
**Project** | [**NullableClusterInsightsReportProject**](ClusterInsightsReportProject.md) |  |
**ProjectId** | **NullableString** |  |
**Projects** | [**[]ClusterInsightsReportProjectsInner**](ClusterInsightsReportProjectsInner.md) |  |
**ScoreDays** | [**[]ClusterInsightsReportScoreDaysInner**](ClusterInsightsReportScoreDaysInner.md) |  |
**Storage** | [**ClusterInsightsReportStorage**](ClusterInsightsReportStorage.md) |  |

## Methods

### NewClusterInsightsReport

`func NewClusterInsightsReport(clusterId NullableString, clusters []ClusterInsightsReportClustersInner, costDays []ClusterCostDaysDaysInner, cut bool, delivery ClusterInsightsReportDelivery, flow ClusterInsightsReportFlow, generatedAt string, period AgencyBillingReportPeriod, project NullableClusterInsightsReportProject, projectId NullableString, projects []ClusterInsightsReportProjectsInner, scoreDays []ClusterInsightsReportScoreDaysInner, storage ClusterInsightsReportStorage, ) *ClusterInsightsReport`

NewClusterInsightsReport instantiates a new ClusterInsightsReport object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterInsightsReportWithDefaults

`func NewClusterInsightsReportWithDefaults() *ClusterInsightsReport`

NewClusterInsightsReportWithDefaults instantiates a new ClusterInsightsReport object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetClusterId

`func (o *ClusterInsightsReport) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *ClusterInsightsReport) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *ClusterInsightsReport) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### SetClusterIdNil

`func (o *ClusterInsightsReport) SetClusterIdNil(b bool)`

 SetClusterIdNil sets the value for ClusterId to be an explicit nil

### UnsetClusterId
`func (o *ClusterInsightsReport) UnsetClusterId()`

UnsetClusterId ensures that no value is present for ClusterId, not even an explicit nil
### GetClusters

`func (o *ClusterInsightsReport) GetClusters() []ClusterInsightsReportClustersInner`

GetClusters returns the Clusters field if non-nil, zero value otherwise.

### GetClustersOk

`func (o *ClusterInsightsReport) GetClustersOk() (*[]ClusterInsightsReportClustersInner, bool)`

GetClustersOk returns a tuple with the Clusters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusters

`func (o *ClusterInsightsReport) SetClusters(v []ClusterInsightsReportClustersInner)`

SetClusters sets Clusters field to given value.


### GetCostDays

`func (o *ClusterInsightsReport) GetCostDays() []ClusterCostDaysDaysInner`

GetCostDays returns the CostDays field if non-nil, zero value otherwise.

### GetCostDaysOk

`func (o *ClusterInsightsReport) GetCostDaysOk() (*[]ClusterCostDaysDaysInner, bool)`

GetCostDaysOk returns a tuple with the CostDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostDays

`func (o *ClusterInsightsReport) SetCostDays(v []ClusterCostDaysDaysInner)`

SetCostDays sets CostDays field to given value.


### GetCut

`func (o *ClusterInsightsReport) GetCut() bool`

GetCut returns the Cut field if non-nil, zero value otherwise.

### GetCutOk

`func (o *ClusterInsightsReport) GetCutOk() (*bool, bool)`

GetCutOk returns a tuple with the Cut field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCut

`func (o *ClusterInsightsReport) SetCut(v bool)`

SetCut sets Cut field to given value.


### GetDelivery

`func (o *ClusterInsightsReport) GetDelivery() ClusterInsightsReportDelivery`

GetDelivery returns the Delivery field if non-nil, zero value otherwise.

### GetDeliveryOk

`func (o *ClusterInsightsReport) GetDeliveryOk() (*ClusterInsightsReportDelivery, bool)`

GetDeliveryOk returns a tuple with the Delivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivery

`func (o *ClusterInsightsReport) SetDelivery(v ClusterInsightsReportDelivery)`

SetDelivery sets Delivery field to given value.


### GetFlow

`func (o *ClusterInsightsReport) GetFlow() ClusterInsightsReportFlow`

GetFlow returns the Flow field if non-nil, zero value otherwise.

### GetFlowOk

`func (o *ClusterInsightsReport) GetFlowOk() (*ClusterInsightsReportFlow, bool)`

GetFlowOk returns a tuple with the Flow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlow

`func (o *ClusterInsightsReport) SetFlow(v ClusterInsightsReportFlow)`

SetFlow sets Flow field to given value.


### GetGeneratedAt

`func (o *ClusterInsightsReport) GetGeneratedAt() string`

GetGeneratedAt returns the GeneratedAt field if non-nil, zero value otherwise.

### GetGeneratedAtOk

`func (o *ClusterInsightsReport) GetGeneratedAtOk() (*string, bool)`

GetGeneratedAtOk returns a tuple with the GeneratedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneratedAt

`func (o *ClusterInsightsReport) SetGeneratedAt(v string)`

SetGeneratedAt sets GeneratedAt field to given value.


### GetPeriod

`func (o *ClusterInsightsReport) GetPeriod() AgencyBillingReportPeriod`

GetPeriod returns the Period field if non-nil, zero value otherwise.

### GetPeriodOk

`func (o *ClusterInsightsReport) GetPeriodOk() (*AgencyBillingReportPeriod, bool)`

GetPeriodOk returns a tuple with the Period field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriod

`func (o *ClusterInsightsReport) SetPeriod(v AgencyBillingReportPeriod)`

SetPeriod sets Period field to given value.


### GetProject

`func (o *ClusterInsightsReport) GetProject() ClusterInsightsReportProject`

GetProject returns the Project field if non-nil, zero value otherwise.

### GetProjectOk

`func (o *ClusterInsightsReport) GetProjectOk() (*ClusterInsightsReportProject, bool)`

GetProjectOk returns a tuple with the Project field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProject

`func (o *ClusterInsightsReport) SetProject(v ClusterInsightsReportProject)`

SetProject sets Project field to given value.


### SetProjectNil

`func (o *ClusterInsightsReport) SetProjectNil(b bool)`

 SetProjectNil sets the value for Project to be an explicit nil

### UnsetProject
`func (o *ClusterInsightsReport) UnsetProject()`

UnsetProject ensures that no value is present for Project, not even an explicit nil
### GetProjectId

`func (o *ClusterInsightsReport) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterInsightsReport) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterInsightsReport) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *ClusterInsightsReport) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *ClusterInsightsReport) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetProjects

`func (o *ClusterInsightsReport) GetProjects() []ClusterInsightsReportProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ClusterInsightsReport) GetProjectsOk() (*[]ClusterInsightsReportProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ClusterInsightsReport) SetProjects(v []ClusterInsightsReportProjectsInner)`

SetProjects sets Projects field to given value.


### GetScoreDays

`func (o *ClusterInsightsReport) GetScoreDays() []ClusterInsightsReportScoreDaysInner`

GetScoreDays returns the ScoreDays field if non-nil, zero value otherwise.

### GetScoreDaysOk

`func (o *ClusterInsightsReport) GetScoreDaysOk() (*[]ClusterInsightsReportScoreDaysInner, bool)`

GetScoreDaysOk returns a tuple with the ScoreDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScoreDays

`func (o *ClusterInsightsReport) SetScoreDays(v []ClusterInsightsReportScoreDaysInner)`

SetScoreDays sets ScoreDays field to given value.


### GetStorage

`func (o *ClusterInsightsReport) GetStorage() ClusterInsightsReportStorage`

GetStorage returns the Storage field if non-nil, zero value otherwise.

### GetStorageOk

`func (o *ClusterInsightsReport) GetStorageOk() (*ClusterInsightsReportStorage, bool)`

GetStorageOk returns a tuple with the Storage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorage

`func (o *ClusterInsightsReport) SetStorage(v ClusterInsightsReportStorage)`

SetStorage sets Storage field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


