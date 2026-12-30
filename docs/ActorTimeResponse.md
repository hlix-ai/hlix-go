# ActorTimeResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Days** | [**[]ActorTimeResponseDaysInner**](ActorTimeResponseDaysInner.md) |  |
**People** | [**[]ActorTimeResponsePeopleInner**](ActorTimeResponsePeopleInner.md) |  |
**PersonHasMore** | **bool** |  |
**ProjectHasMore** | **bool** |  |
**Projects** | [**[]ActorTimeResponseProjectsInner**](ActorTimeResponseProjectsInner.md) |  |
**Total** | [**ActorTimeResponseTotal**](ActorTimeResponseTotal.md) |  |

## Methods

### NewActorTimeResponse

`func NewActorTimeResponse(days []ActorTimeResponseDaysInner, people []ActorTimeResponsePeopleInner, personHasMore bool, projectHasMore bool, projects []ActorTimeResponseProjectsInner, total ActorTimeResponseTotal, ) *ActorTimeResponse`

NewActorTimeResponse instantiates a new ActorTimeResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewActorTimeResponseWithDefaults

`func NewActorTimeResponseWithDefaults() *ActorTimeResponse`

NewActorTimeResponseWithDefaults instantiates a new ActorTimeResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDays

`func (o *ActorTimeResponse) GetDays() []ActorTimeResponseDaysInner`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *ActorTimeResponse) GetDaysOk() (*[]ActorTimeResponseDaysInner, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *ActorTimeResponse) SetDays(v []ActorTimeResponseDaysInner)`

SetDays sets Days field to given value.


### GetPeople

`func (o *ActorTimeResponse) GetPeople() []ActorTimeResponsePeopleInner`

GetPeople returns the People field if non-nil, zero value otherwise.

### GetPeopleOk

`func (o *ActorTimeResponse) GetPeopleOk() (*[]ActorTimeResponsePeopleInner, bool)`

GetPeopleOk returns a tuple with the People field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeople

`func (o *ActorTimeResponse) SetPeople(v []ActorTimeResponsePeopleInner)`

SetPeople sets People field to given value.


### GetPersonHasMore

`func (o *ActorTimeResponse) GetPersonHasMore() bool`

GetPersonHasMore returns the PersonHasMore field if non-nil, zero value otherwise.

### GetPersonHasMoreOk

`func (o *ActorTimeResponse) GetPersonHasMoreOk() (*bool, bool)`

GetPersonHasMoreOk returns a tuple with the PersonHasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonHasMore

`func (o *ActorTimeResponse) SetPersonHasMore(v bool)`

SetPersonHasMore sets PersonHasMore field to given value.


### GetProjectHasMore

`func (o *ActorTimeResponse) GetProjectHasMore() bool`

GetProjectHasMore returns the ProjectHasMore field if non-nil, zero value otherwise.

### GetProjectHasMoreOk

`func (o *ActorTimeResponse) GetProjectHasMoreOk() (*bool, bool)`

GetProjectHasMoreOk returns a tuple with the ProjectHasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectHasMore

`func (o *ActorTimeResponse) SetProjectHasMore(v bool)`

SetProjectHasMore sets ProjectHasMore field to given value.


### GetProjects

`func (o *ActorTimeResponse) GetProjects() []ActorTimeResponseProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ActorTimeResponse) GetProjectsOk() (*[]ActorTimeResponseProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ActorTimeResponse) SetProjects(v []ActorTimeResponseProjectsInner)`

SetProjects sets Projects field to given value.


### GetTotal

`func (o *ActorTimeResponse) GetTotal() ActorTimeResponseTotal`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *ActorTimeResponse) GetTotalOk() (*ActorTimeResponseTotal, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *ActorTimeResponse) SetTotal(v ActorTimeResponseTotal)`

SetTotal sets Total field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


