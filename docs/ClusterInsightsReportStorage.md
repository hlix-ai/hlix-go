# ClusterInsightsReportStorage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ByProject** | [**[]ClusterInsightsReportStorageByProjectInner**](ClusterInsightsReportStorageByProjectInner.md) |  |
**ClusterProjectsMicros** | **NullableInt64** |  |
**TotalMicros** | **int64** |  |

## Methods

### NewClusterInsightsReportStorage

`func NewClusterInsightsReportStorage(byProject []ClusterInsightsReportStorageByProjectInner, clusterProjectsMicros NullableInt64, totalMicros int64, ) *ClusterInsightsReportStorage`

NewClusterInsightsReportStorage instantiates a new ClusterInsightsReportStorage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterInsightsReportStorageWithDefaults

`func NewClusterInsightsReportStorageWithDefaults() *ClusterInsightsReportStorage`

NewClusterInsightsReportStorageWithDefaults instantiates a new ClusterInsightsReportStorage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetByProject

`func (o *ClusterInsightsReportStorage) GetByProject() []ClusterInsightsReportStorageByProjectInner`

GetByProject returns the ByProject field if non-nil, zero value otherwise.

### GetByProjectOk

`func (o *ClusterInsightsReportStorage) GetByProjectOk() (*[]ClusterInsightsReportStorageByProjectInner, bool)`

GetByProjectOk returns a tuple with the ByProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByProject

`func (o *ClusterInsightsReportStorage) SetByProject(v []ClusterInsightsReportStorageByProjectInner)`

SetByProject sets ByProject field to given value.


### GetClusterProjectsMicros

`func (o *ClusterInsightsReportStorage) GetClusterProjectsMicros() int64`

GetClusterProjectsMicros returns the ClusterProjectsMicros field if non-nil, zero value otherwise.

### GetClusterProjectsMicrosOk

`func (o *ClusterInsightsReportStorage) GetClusterProjectsMicrosOk() (*int64, bool)`

GetClusterProjectsMicrosOk returns a tuple with the ClusterProjectsMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterProjectsMicros

`func (o *ClusterInsightsReportStorage) SetClusterProjectsMicros(v int64)`

SetClusterProjectsMicros sets ClusterProjectsMicros field to given value.


### SetClusterProjectsMicrosNil

`func (o *ClusterInsightsReportStorage) SetClusterProjectsMicrosNil(b bool)`

 SetClusterProjectsMicrosNil sets the value for ClusterProjectsMicros to be an explicit nil

### UnsetClusterProjectsMicros
`func (o *ClusterInsightsReportStorage) UnsetClusterProjectsMicros()`

UnsetClusterProjectsMicros ensures that no value is present for ClusterProjectsMicros, not even an explicit nil
### GetTotalMicros

`func (o *ClusterInsightsReportStorage) GetTotalMicros() int64`

GetTotalMicros returns the TotalMicros field if non-nil, zero value otherwise.

### GetTotalMicrosOk

`func (o *ClusterInsightsReportStorage) GetTotalMicrosOk() (*int64, bool)`

GetTotalMicrosOk returns a tuple with the TotalMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalMicros

`func (o *ClusterInsightsReportStorage) SetTotalMicros(v int64)`

SetTotalMicros sets TotalMicros field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


