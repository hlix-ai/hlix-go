# FeedbackInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Contactable** | **bool** |  |
**Message** | **string** |  |
**OccurredAt** | Pointer to **time.Time** |  | [optional]
**Rating** | **int32** |  |
**SubmissionId** | Pointer to **string** |  | [optional]

## Methods

### NewFeedbackInput

`func NewFeedbackInput(contactable bool, message string, rating int32, ) *FeedbackInput`

NewFeedbackInput instantiates a new FeedbackInput object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewFeedbackInputWithDefaults

`func NewFeedbackInputWithDefaults() *FeedbackInput`

NewFeedbackInputWithDefaults instantiates a new FeedbackInput object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetContactable

`func (o *FeedbackInput) GetContactable() bool`

GetContactable returns the Contactable field if non-nil, zero value otherwise.

### GetContactableOk

`func (o *FeedbackInput) GetContactableOk() (*bool, bool)`

GetContactableOk returns a tuple with the Contactable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactable

`func (o *FeedbackInput) SetContactable(v bool)`

SetContactable sets Contactable field to given value.


### GetMessage

`func (o *FeedbackInput) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *FeedbackInput) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *FeedbackInput) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetOccurredAt

`func (o *FeedbackInput) GetOccurredAt() time.Time`

GetOccurredAt returns the OccurredAt field if non-nil, zero value otherwise.

### GetOccurredAtOk

`func (o *FeedbackInput) GetOccurredAtOk() (*time.Time, bool)`

GetOccurredAtOk returns a tuple with the OccurredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOccurredAt

`func (o *FeedbackInput) SetOccurredAt(v time.Time)`

SetOccurredAt sets OccurredAt field to given value.

### HasOccurredAt

`func (o *FeedbackInput) HasOccurredAt() bool`

HasOccurredAt returns a boolean if a field has been set.

### GetRating

`func (o *FeedbackInput) GetRating() int32`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *FeedbackInput) GetRatingOk() (*int32, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *FeedbackInput) SetRating(v int32)`

SetRating sets Rating field to given value.


### GetSubmissionId

`func (o *FeedbackInput) GetSubmissionId() string`

GetSubmissionId returns the SubmissionId field if non-nil, zero value otherwise.

### GetSubmissionIdOk

`func (o *FeedbackInput) GetSubmissionIdOk() (*string, bool)`

GetSubmissionIdOk returns a tuple with the SubmissionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubmissionId

`func (o *FeedbackInput) SetSubmissionId(v string)`

SetSubmissionId sets SubmissionId field to given value.

### HasSubmissionId

`func (o *FeedbackInput) HasSubmissionId() bool`

HasSubmissionId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


