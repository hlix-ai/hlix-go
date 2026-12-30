# ClusterDraft

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Files** | [**[]ClusterCheckBodyAnyOfFilesInner**](ClusterCheckBodyAnyOfFilesInner.md) |  |
**Issues** | [**[]ClusterCheckIssuesInner**](ClusterCheckIssuesInner.md) |  |
**Name** | **string** |  |
**Origin** | **string** |  |
**Reply** | **NullableString** |  |
**Summary** | [**ClusterDraftSummary**](ClusterDraftSummary.md) |  |

## Methods

### NewClusterDraft

`func NewClusterDraft(files []ClusterCheckBodyAnyOfFilesInner, issues []ClusterCheckIssuesInner, name string, origin string, reply NullableString, summary ClusterDraftSummary, ) *ClusterDraft`

NewClusterDraft instantiates a new ClusterDraft object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterDraftWithDefaults

`func NewClusterDraftWithDefaults() *ClusterDraft`

NewClusterDraftWithDefaults instantiates a new ClusterDraft object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetFiles

`func (o *ClusterDraft) GetFiles() []ClusterCheckBodyAnyOfFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *ClusterDraft) GetFilesOk() (*[]ClusterCheckBodyAnyOfFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *ClusterDraft) SetFiles(v []ClusterCheckBodyAnyOfFilesInner)`

SetFiles sets Files field to given value.


### GetIssues

`func (o *ClusterDraft) GetIssues() []ClusterCheckIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *ClusterDraft) GetIssuesOk() (*[]ClusterCheckIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *ClusterDraft) SetIssues(v []ClusterCheckIssuesInner)`

SetIssues sets Issues field to given value.


### GetName

`func (o *ClusterDraft) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterDraft) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterDraft) SetName(v string)`

SetName sets Name field to given value.


### GetOrigin

`func (o *ClusterDraft) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *ClusterDraft) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *ClusterDraft) SetOrigin(v string)`

SetOrigin sets Origin field to given value.


### GetReply

`func (o *ClusterDraft) GetReply() string`

GetReply returns the Reply field if non-nil, zero value otherwise.

### GetReplyOk

`func (o *ClusterDraft) GetReplyOk() (*string, bool)`

GetReplyOk returns a tuple with the Reply field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReply

`func (o *ClusterDraft) SetReply(v string)`

SetReply sets Reply field to given value.


### SetReplyNil

`func (o *ClusterDraft) SetReplyNil(b bool)`

 SetReplyNil sets the value for Reply to be an explicit nil

### UnsetReply
`func (o *ClusterDraft) UnsetReply()`

UnsetReply ensures that no value is present for Reply, not even an explicit nil
### GetSummary

`func (o *ClusterDraft) GetSummary() ClusterDraftSummary`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *ClusterDraft) GetSummaryOk() (*ClusterDraftSummary, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *ClusterDraft) SetSummary(v ClusterDraftSummary)`

SetSummary sets Summary field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


