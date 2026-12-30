# ClockifyTagMatchResponseInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClockifyProjectName** | **NullableString** |  |
**Matches** | [**[]ClockifyTagMatchResponseInnerMatchesInner**](ClockifyTagMatchResponseInnerMatchesInner.md) |  |
**ProjectId** | **string** |  |
**ProjectName** | **string** |  |

## Methods

### NewClockifyTagMatchResponseInner

`func NewClockifyTagMatchResponseInner(clockifyProjectName NullableString, matches []ClockifyTagMatchResponseInnerMatchesInner, projectId string, projectName string, ) *ClockifyTagMatchResponseInner`

NewClockifyTagMatchResponseInner instantiates a new ClockifyTagMatchResponseInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClockifyTagMatchResponseInnerWithDefaults

`func NewClockifyTagMatchResponseInnerWithDefaults() *ClockifyTagMatchResponseInner`

NewClockifyTagMatchResponseInnerWithDefaults instantiates a new ClockifyTagMatchResponseInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetClockifyProjectName

`func (o *ClockifyTagMatchResponseInner) GetClockifyProjectName() string`

GetClockifyProjectName returns the ClockifyProjectName field if non-nil, zero value otherwise.

### GetClockifyProjectNameOk

`func (o *ClockifyTagMatchResponseInner) GetClockifyProjectNameOk() (*string, bool)`

GetClockifyProjectNameOk returns a tuple with the ClockifyProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClockifyProjectName

`func (o *ClockifyTagMatchResponseInner) SetClockifyProjectName(v string)`

SetClockifyProjectName sets ClockifyProjectName field to given value.


### SetClockifyProjectNameNil

`func (o *ClockifyTagMatchResponseInner) SetClockifyProjectNameNil(b bool)`

 SetClockifyProjectNameNil sets the value for ClockifyProjectName to be an explicit nil

### UnsetClockifyProjectName
`func (o *ClockifyTagMatchResponseInner) UnsetClockifyProjectName()`

UnsetClockifyProjectName ensures that no value is present for ClockifyProjectName, not even an explicit nil
### GetMatches

`func (o *ClockifyTagMatchResponseInner) GetMatches() []ClockifyTagMatchResponseInnerMatchesInner`

GetMatches returns the Matches field if non-nil, zero value otherwise.

### GetMatchesOk

`func (o *ClockifyTagMatchResponseInner) GetMatchesOk() (*[]ClockifyTagMatchResponseInnerMatchesInner, bool)`

GetMatchesOk returns a tuple with the Matches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatches

`func (o *ClockifyTagMatchResponseInner) SetMatches(v []ClockifyTagMatchResponseInnerMatchesInner)`

SetMatches sets Matches field to given value.


### GetProjectId

`func (o *ClockifyTagMatchResponseInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClockifyTagMatchResponseInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClockifyTagMatchResponseInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *ClockifyTagMatchResponseInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *ClockifyTagMatchResponseInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *ClockifyTagMatchResponseInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


