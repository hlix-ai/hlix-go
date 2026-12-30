# SubmissionPage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Next** | **NullableString** |  |
**Submissions** | [**[]SubmissionPageSubmissionsInner**](SubmissionPageSubmissionsInner.md) |  |

## Methods

### NewSubmissionPage

`func NewSubmissionPage(next NullableString, submissions []SubmissionPageSubmissionsInner, ) *SubmissionPage`

NewSubmissionPage instantiates a new SubmissionPage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewSubmissionPageWithDefaults

`func NewSubmissionPageWithDefaults() *SubmissionPage`

NewSubmissionPageWithDefaults instantiates a new SubmissionPage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetNext

`func (o *SubmissionPage) GetNext() string`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *SubmissionPage) GetNextOk() (*string, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *SubmissionPage) SetNext(v string)`

SetNext sets Next field to given value.


### SetNextNil

`func (o *SubmissionPage) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *SubmissionPage) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil
### GetSubmissions

`func (o *SubmissionPage) GetSubmissions() []SubmissionPageSubmissionsInner`

GetSubmissions returns the Submissions field if non-nil, zero value otherwise.

### GetSubmissionsOk

`func (o *SubmissionPage) GetSubmissionsOk() (*[]SubmissionPageSubmissionsInner, bool)`

GetSubmissionsOk returns a tuple with the Submissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubmissions

`func (o *SubmissionPage) SetSubmissions(v []SubmissionPageSubmissionsInner)`

SetSubmissions sets Submissions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


