# ClusterScoreListScoresInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Agent** | **string** |  |
**ChargedMicros** | **NullableInt64** |  |
**ClusterRevisionId** | **NullableString** |  |
**CreatedAt** | **string** |  |
**CycleId** | **string** |  |
**Id** | **string** |  |
**Label** | **NullableString** |  |
**Passed** | **NullableBool** |  |
**ProjectId** | **string** |  |
**Reason** | **NullableString** |  |
**RunId** | **string** |  |
**Score** | **NullableFloat32** |  |
**Scorer** | **string** |  |
**Status** | **string** |  |
**Trimmed** | **bool** |  |

## Methods

### NewClusterScoreListScoresInner

`func NewClusterScoreListScoresInner(agent string, chargedMicros NullableInt64, clusterRevisionId NullableString, createdAt string, cycleId string, id string, label NullableString, passed NullableBool, projectId string, reason NullableString, runId string, score NullableFloat32, scorer string, status string, trimmed bool, ) *ClusterScoreListScoresInner`

NewClusterScoreListScoresInner instantiates a new ClusterScoreListScoresInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterScoreListScoresInnerWithDefaults

`func NewClusterScoreListScoresInnerWithDefaults() *ClusterScoreListScoresInner`

NewClusterScoreListScoresInnerWithDefaults instantiates a new ClusterScoreListScoresInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgent

`func (o *ClusterScoreListScoresInner) GetAgent() string`

GetAgent returns the Agent field if non-nil, zero value otherwise.

### GetAgentOk

`func (o *ClusterScoreListScoresInner) GetAgentOk() (*string, bool)`

GetAgentOk returns a tuple with the Agent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgent

`func (o *ClusterScoreListScoresInner) SetAgent(v string)`

SetAgent sets Agent field to given value.


### GetChargedMicros

`func (o *ClusterScoreListScoresInner) GetChargedMicros() int64`

GetChargedMicros returns the ChargedMicros field if non-nil, zero value otherwise.

### GetChargedMicrosOk

`func (o *ClusterScoreListScoresInner) GetChargedMicrosOk() (*int64, bool)`

GetChargedMicrosOk returns a tuple with the ChargedMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChargedMicros

`func (o *ClusterScoreListScoresInner) SetChargedMicros(v int64)`

SetChargedMicros sets ChargedMicros field to given value.


### SetChargedMicrosNil

`func (o *ClusterScoreListScoresInner) SetChargedMicrosNil(b bool)`

 SetChargedMicrosNil sets the value for ChargedMicros to be an explicit nil

### UnsetChargedMicros
`func (o *ClusterScoreListScoresInner) UnsetChargedMicros()`

UnsetChargedMicros ensures that no value is present for ChargedMicros, not even an explicit nil
### GetClusterRevisionId

`func (o *ClusterScoreListScoresInner) GetClusterRevisionId() string`

GetClusterRevisionId returns the ClusterRevisionId field if non-nil, zero value otherwise.

### GetClusterRevisionIdOk

`func (o *ClusterScoreListScoresInner) GetClusterRevisionIdOk() (*string, bool)`

GetClusterRevisionIdOk returns a tuple with the ClusterRevisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterRevisionId

`func (o *ClusterScoreListScoresInner) SetClusterRevisionId(v string)`

SetClusterRevisionId sets ClusterRevisionId field to given value.


### SetClusterRevisionIdNil

`func (o *ClusterScoreListScoresInner) SetClusterRevisionIdNil(b bool)`

 SetClusterRevisionIdNil sets the value for ClusterRevisionId to be an explicit nil

### UnsetClusterRevisionId
`func (o *ClusterScoreListScoresInner) UnsetClusterRevisionId()`

UnsetClusterRevisionId ensures that no value is present for ClusterRevisionId, not even an explicit nil
### GetCreatedAt

`func (o *ClusterScoreListScoresInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClusterScoreListScoresInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClusterScoreListScoresInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCycleId

`func (o *ClusterScoreListScoresInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *ClusterScoreListScoresInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *ClusterScoreListScoresInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### GetId

`func (o *ClusterScoreListScoresInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterScoreListScoresInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterScoreListScoresInner) SetId(v string)`

SetId sets Id field to given value.


### GetLabel

`func (o *ClusterScoreListScoresInner) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *ClusterScoreListScoresInner) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *ClusterScoreListScoresInner) SetLabel(v string)`

SetLabel sets Label field to given value.


### SetLabelNil

`func (o *ClusterScoreListScoresInner) SetLabelNil(b bool)`

 SetLabelNil sets the value for Label to be an explicit nil

### UnsetLabel
`func (o *ClusterScoreListScoresInner) UnsetLabel()`

UnsetLabel ensures that no value is present for Label, not even an explicit nil
### GetPassed

`func (o *ClusterScoreListScoresInner) GetPassed() bool`

GetPassed returns the Passed field if non-nil, zero value otherwise.

### GetPassedOk

`func (o *ClusterScoreListScoresInner) GetPassedOk() (*bool, bool)`

GetPassedOk returns a tuple with the Passed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassed

`func (o *ClusterScoreListScoresInner) SetPassed(v bool)`

SetPassed sets Passed field to given value.


### SetPassedNil

`func (o *ClusterScoreListScoresInner) SetPassedNil(b bool)`

 SetPassedNil sets the value for Passed to be an explicit nil

### UnsetPassed
`func (o *ClusterScoreListScoresInner) UnsetPassed()`

UnsetPassed ensures that no value is present for Passed, not even an explicit nil
### GetProjectId

`func (o *ClusterScoreListScoresInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterScoreListScoresInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterScoreListScoresInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetReason

`func (o *ClusterScoreListScoresInner) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ClusterScoreListScoresInner) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ClusterScoreListScoresInner) SetReason(v string)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *ClusterScoreListScoresInner) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *ClusterScoreListScoresInner) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil
### GetRunId

`func (o *ClusterScoreListScoresInner) GetRunId() string`

GetRunId returns the RunId field if non-nil, zero value otherwise.

### GetRunIdOk

`func (o *ClusterScoreListScoresInner) GetRunIdOk() (*string, bool)`

GetRunIdOk returns a tuple with the RunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunId

`func (o *ClusterScoreListScoresInner) SetRunId(v string)`

SetRunId sets RunId field to given value.


### GetScore

`func (o *ClusterScoreListScoresInner) GetScore() float32`

GetScore returns the Score field if non-nil, zero value otherwise.

### GetScoreOk

`func (o *ClusterScoreListScoresInner) GetScoreOk() (*float32, bool)`

GetScoreOk returns a tuple with the Score field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScore

`func (o *ClusterScoreListScoresInner) SetScore(v float32)`

SetScore sets Score field to given value.


### SetScoreNil

`func (o *ClusterScoreListScoresInner) SetScoreNil(b bool)`

 SetScoreNil sets the value for Score to be an explicit nil

### UnsetScore
`func (o *ClusterScoreListScoresInner) UnsetScore()`

UnsetScore ensures that no value is present for Score, not even an explicit nil
### GetScorer

`func (o *ClusterScoreListScoresInner) GetScorer() string`

GetScorer returns the Scorer field if non-nil, zero value otherwise.

### GetScorerOk

`func (o *ClusterScoreListScoresInner) GetScorerOk() (*string, bool)`

GetScorerOk returns a tuple with the Scorer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScorer

`func (o *ClusterScoreListScoresInner) SetScorer(v string)`

SetScorer sets Scorer field to given value.


### GetStatus

`func (o *ClusterScoreListScoresInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterScoreListScoresInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterScoreListScoresInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTrimmed

`func (o *ClusterScoreListScoresInner) GetTrimmed() bool`

GetTrimmed returns the Trimmed field if non-nil, zero value otherwise.

### GetTrimmedOk

`func (o *ClusterScoreListScoresInner) GetTrimmedOk() (*bool, bool)`

GetTrimmedOk returns a tuple with the Trimmed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrimmed

`func (o *ClusterScoreListScoresInner) SetTrimmed(v bool)`

SetTrimmed sets Trimmed field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


