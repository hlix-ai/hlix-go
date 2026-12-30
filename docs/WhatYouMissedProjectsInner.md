# WhatYouMissedProjectsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LastSeenAt** | **string** | When the caller last looked at this project&#39;s chat (ISO). |
**ProjectId** | **string** |  |
**ProjectName** | **string** |  |
**Rows** | [**[]WhatYouMissedProjectsInnerRowsInner**](WhatYouMissedProjectsInnerRowsInner.md) | Newest first, at most 20: what happened since that mattered. |

## Methods

### NewWhatYouMissedProjectsInner

`func NewWhatYouMissedProjectsInner(lastSeenAt string, projectId string, projectName string, rows []WhatYouMissedProjectsInnerRowsInner, ) *WhatYouMissedProjectsInner`

NewWhatYouMissedProjectsInner instantiates a new WhatYouMissedProjectsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWhatYouMissedProjectsInnerWithDefaults

`func NewWhatYouMissedProjectsInnerWithDefaults() *WhatYouMissedProjectsInner`

NewWhatYouMissedProjectsInnerWithDefaults instantiates a new WhatYouMissedProjectsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetLastSeenAt

`func (o *WhatYouMissedProjectsInner) GetLastSeenAt() string`

GetLastSeenAt returns the LastSeenAt field if non-nil, zero value otherwise.

### GetLastSeenAtOk

`func (o *WhatYouMissedProjectsInner) GetLastSeenAtOk() (*string, bool)`

GetLastSeenAtOk returns a tuple with the LastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeenAt

`func (o *WhatYouMissedProjectsInner) SetLastSeenAt(v string)`

SetLastSeenAt sets LastSeenAt field to given value.


### GetProjectId

`func (o *WhatYouMissedProjectsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *WhatYouMissedProjectsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *WhatYouMissedProjectsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *WhatYouMissedProjectsInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *WhatYouMissedProjectsInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *WhatYouMissedProjectsInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetRows

`func (o *WhatYouMissedProjectsInner) GetRows() []WhatYouMissedProjectsInnerRowsInner`

GetRows returns the Rows field if non-nil, zero value otherwise.

### GetRowsOk

`func (o *WhatYouMissedProjectsInner) GetRowsOk() (*[]WhatYouMissedProjectsInnerRowsInner, bool)`

GetRowsOk returns a tuple with the Rows field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRows

`func (o *WhatYouMissedProjectsInner) SetRows(v []WhatYouMissedProjectsInnerRowsInner)`

SetRows sets Rows field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


