# AutopilotControlResultCyclesInnerTakeoverSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Answered** | Pointer to **bool** |  | [optional]
**Completed** | **[]string** |  |
**Done** | **int32** |  |
**Next** | **[]string** |  |
**Note** | **NullableString** |  |
**Saved** | Pointer to [**AutopilotControlResultCyclesInnerTakeoverSummarySaved**](AutopilotControlResultCyclesInnerTakeoverSummarySaved.md) |  | [optional]
**Stage** | **string** |  |
**Total** | **int32** |  |
**Unchanged** | Pointer to **bool** |  | [optional]
**Unpublished** | Pointer to **bool** |  | [optional]

## Methods

### NewAutopilotControlResultCyclesInnerTakeoverSummary

`func NewAutopilotControlResultCyclesInnerTakeoverSummary(completed []string, done int32, next []string, note NullableString, stage string, total int32, ) *AutopilotControlResultCyclesInnerTakeoverSummary`

NewAutopilotControlResultCyclesInnerTakeoverSummary instantiates a new AutopilotControlResultCyclesInnerTakeoverSummary object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutopilotControlResultCyclesInnerTakeoverSummaryWithDefaults

`func NewAutopilotControlResultCyclesInnerTakeoverSummaryWithDefaults() *AutopilotControlResultCyclesInnerTakeoverSummary`

NewAutopilotControlResultCyclesInnerTakeoverSummaryWithDefaults instantiates a new AutopilotControlResultCyclesInnerTakeoverSummary object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAnswered

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetAnswered() bool`

GetAnswered returns the Answered field if non-nil, zero value otherwise.

### GetAnsweredOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetAnsweredOk() (*bool, bool)`

GetAnsweredOk returns a tuple with the Answered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswered

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetAnswered(v bool)`

SetAnswered sets Answered field to given value.

### HasAnswered

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) HasAnswered() bool`

HasAnswered returns a boolean if a field has been set.

### GetCompleted

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetCompleted() []string`

GetCompleted returns the Completed field if non-nil, zero value otherwise.

### GetCompletedOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetCompletedOk() (*[]string, bool)`

GetCompletedOk returns a tuple with the Completed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompleted

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetCompleted(v []string)`

SetCompleted sets Completed field to given value.


### GetDone

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetDone() int32`

GetDone returns the Done field if non-nil, zero value otherwise.

### GetDoneOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetDoneOk() (*int32, bool)`

GetDoneOk returns a tuple with the Done field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDone

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetDone(v int32)`

SetDone sets Done field to given value.


### GetNext

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetNext() []string`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetNextOk() (*[]string, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetNext(v []string)`

SetNext sets Next field to given value.


### GetNote

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetNote(v string)`

SetNote sets Note field to given value.


### SetNoteNil

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetNoteNil(b bool)`

 SetNoteNil sets the value for Note to be an explicit nil

### UnsetNote
`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) UnsetNote()`

UnsetNote ensures that no value is present for Note, not even an explicit nil
### GetSaved

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetSaved() AutopilotControlResultCyclesInnerTakeoverSummarySaved`

GetSaved returns the Saved field if non-nil, zero value otherwise.

### GetSavedOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetSavedOk() (*AutopilotControlResultCyclesInnerTakeoverSummarySaved, bool)`

GetSavedOk returns a tuple with the Saved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSaved

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetSaved(v AutopilotControlResultCyclesInnerTakeoverSummarySaved)`

SetSaved sets Saved field to given value.

### HasSaved

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) HasSaved() bool`

HasSaved returns a boolean if a field has been set.

### GetStage

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetStage(v string)`

SetStage sets Stage field to given value.


### GetTotal

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetTotal(v int32)`

SetTotal sets Total field to given value.


### GetUnchanged

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetUnchanged() bool`

GetUnchanged returns the Unchanged field if non-nil, zero value otherwise.

### GetUnchangedOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetUnchangedOk() (*bool, bool)`

GetUnchangedOk returns a tuple with the Unchanged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnchanged

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetUnchanged(v bool)`

SetUnchanged sets Unchanged field to given value.

### HasUnchanged

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) HasUnchanged() bool`

HasUnchanged returns a boolean if a field has been set.

### GetUnpublished

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetUnpublished() bool`

GetUnpublished returns the Unpublished field if non-nil, zero value otherwise.

### GetUnpublishedOk

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) GetUnpublishedOk() (*bool, bool)`

GetUnpublishedOk returns a tuple with the Unpublished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnpublished

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) SetUnpublished(v bool)`

SetUnpublished sets Unpublished field to given value.

### HasUnpublished

`func (o *AutopilotControlResultCyclesInnerTakeoverSummary) HasUnpublished() bool`

HasUnpublished returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


