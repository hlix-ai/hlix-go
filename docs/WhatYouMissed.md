# WhatYouMissed

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Projects** | [**[]WhatYouMissedProjectsInner**](WhatYouMissedProjectsInner.md) | The caller&#39;s 20 most recently seen projects. A project the caller never opened is absent. |

## Methods

### NewWhatYouMissed

`func NewWhatYouMissed(projects []WhatYouMissedProjectsInner, ) *WhatYouMissed`

NewWhatYouMissed instantiates a new WhatYouMissed object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWhatYouMissedWithDefaults

`func NewWhatYouMissedWithDefaults() *WhatYouMissed`

NewWhatYouMissedWithDefaults instantiates a new WhatYouMissed object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetProjects

`func (o *WhatYouMissed) GetProjects() []WhatYouMissedProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *WhatYouMissed) GetProjectsOk() (*[]WhatYouMissedProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *WhatYouMissed) SetProjects(v []WhatYouMissedProjectsInner)`

SetProjects sets Projects field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


