# DesignDetailRevision

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApprovedDirection** | Pointer to **NullableString** |  | [optional]
**BuildRequestedAt** | **NullableString** |  |
**ContentHash** | **string** |  |
**Context** | [**DesignDetailRevisionContext**](DesignDetailRevisionContext.md) |  |
**CreatedAt** | **string** |  |
**DecidedAt** | **NullableString** |  |
**DecidedBy** | **NullableString** |  |
**DecisionComment** | **NullableString** |  |
**DesignId** | **string** |  |
**Evidence** | [**[]DesignDetailRevisionEvidenceInner**](DesignDetailRevisionEvidenceInner.md) |  |
**Flows** | [**[]DesignDetailRevisionFlowsInner**](DesignDetailRevisionFlowsInner.md) |  |
**Frames** | [**[]DesignDetailRevisionFramesInner**](DesignDetailRevisionFramesInner.md) |  |
**Html** | **string** |  |
**Id** | **string** |  |
**Number** | **float32** |  |
**SourcePath** | **NullableString** |  |
**SourceTaskId** | **NullableString** |  |
**Status** | **string** |  |

## Methods

### NewDesignDetailRevision

`func NewDesignDetailRevision(buildRequestedAt NullableString, contentHash string, context DesignDetailRevisionContext, createdAt string, decidedAt NullableString, decidedBy NullableString, decisionComment NullableString, designId string, evidence []DesignDetailRevisionEvidenceInner, flows []DesignDetailRevisionFlowsInner, frames []DesignDetailRevisionFramesInner, html string, id string, number float32, sourcePath NullableString, sourceTaskId NullableString, status string, ) *DesignDetailRevision`

NewDesignDetailRevision instantiates a new DesignDetailRevision object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewDesignDetailRevisionWithDefaults

`func NewDesignDetailRevisionWithDefaults() *DesignDetailRevision`

NewDesignDetailRevisionWithDefaults instantiates a new DesignDetailRevision object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetApprovedDirection

`func (o *DesignDetailRevision) GetApprovedDirection() string`

GetApprovedDirection returns the ApprovedDirection field if non-nil, zero value otherwise.

### GetApprovedDirectionOk

`func (o *DesignDetailRevision) GetApprovedDirectionOk() (*string, bool)`

GetApprovedDirectionOk returns a tuple with the ApprovedDirection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovedDirection

`func (o *DesignDetailRevision) SetApprovedDirection(v string)`

SetApprovedDirection sets ApprovedDirection field to given value.

### HasApprovedDirection

`func (o *DesignDetailRevision) HasApprovedDirection() bool`

HasApprovedDirection returns a boolean if a field has been set.

### SetApprovedDirectionNil

`func (o *DesignDetailRevision) SetApprovedDirectionNil(b bool)`

 SetApprovedDirectionNil sets the value for ApprovedDirection to be an explicit nil

### UnsetApprovedDirection
`func (o *DesignDetailRevision) UnsetApprovedDirection()`

UnsetApprovedDirection ensures that no value is present for ApprovedDirection, not even an explicit nil
### GetBuildRequestedAt

`func (o *DesignDetailRevision) GetBuildRequestedAt() string`

GetBuildRequestedAt returns the BuildRequestedAt field if non-nil, zero value otherwise.

### GetBuildRequestedAtOk

`func (o *DesignDetailRevision) GetBuildRequestedAtOk() (*string, bool)`

GetBuildRequestedAtOk returns a tuple with the BuildRequestedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildRequestedAt

`func (o *DesignDetailRevision) SetBuildRequestedAt(v string)`

SetBuildRequestedAt sets BuildRequestedAt field to given value.


### SetBuildRequestedAtNil

`func (o *DesignDetailRevision) SetBuildRequestedAtNil(b bool)`

 SetBuildRequestedAtNil sets the value for BuildRequestedAt to be an explicit nil

### UnsetBuildRequestedAt
`func (o *DesignDetailRevision) UnsetBuildRequestedAt()`

UnsetBuildRequestedAt ensures that no value is present for BuildRequestedAt, not even an explicit nil
### GetContentHash

`func (o *DesignDetailRevision) GetContentHash() string`

GetContentHash returns the ContentHash field if non-nil, zero value otherwise.

### GetContentHashOk

`func (o *DesignDetailRevision) GetContentHashOk() (*string, bool)`

GetContentHashOk returns a tuple with the ContentHash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentHash

`func (o *DesignDetailRevision) SetContentHash(v string)`

SetContentHash sets ContentHash field to given value.


### GetContext

`func (o *DesignDetailRevision) GetContext() DesignDetailRevisionContext`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *DesignDetailRevision) GetContextOk() (*DesignDetailRevisionContext, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *DesignDetailRevision) SetContext(v DesignDetailRevisionContext)`

SetContext sets Context field to given value.


### GetCreatedAt

`func (o *DesignDetailRevision) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *DesignDetailRevision) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *DesignDetailRevision) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetDecidedAt

`func (o *DesignDetailRevision) GetDecidedAt() string`

GetDecidedAt returns the DecidedAt field if non-nil, zero value otherwise.

### GetDecidedAtOk

`func (o *DesignDetailRevision) GetDecidedAtOk() (*string, bool)`

GetDecidedAtOk returns a tuple with the DecidedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecidedAt

`func (o *DesignDetailRevision) SetDecidedAt(v string)`

SetDecidedAt sets DecidedAt field to given value.


### SetDecidedAtNil

`func (o *DesignDetailRevision) SetDecidedAtNil(b bool)`

 SetDecidedAtNil sets the value for DecidedAt to be an explicit nil

### UnsetDecidedAt
`func (o *DesignDetailRevision) UnsetDecidedAt()`

UnsetDecidedAt ensures that no value is present for DecidedAt, not even an explicit nil
### GetDecidedBy

`func (o *DesignDetailRevision) GetDecidedBy() string`

GetDecidedBy returns the DecidedBy field if non-nil, zero value otherwise.

### GetDecidedByOk

`func (o *DesignDetailRevision) GetDecidedByOk() (*string, bool)`

GetDecidedByOk returns a tuple with the DecidedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecidedBy

`func (o *DesignDetailRevision) SetDecidedBy(v string)`

SetDecidedBy sets DecidedBy field to given value.


### SetDecidedByNil

`func (o *DesignDetailRevision) SetDecidedByNil(b bool)`

 SetDecidedByNil sets the value for DecidedBy to be an explicit nil

### UnsetDecidedBy
`func (o *DesignDetailRevision) UnsetDecidedBy()`

UnsetDecidedBy ensures that no value is present for DecidedBy, not even an explicit nil
### GetDecisionComment

`func (o *DesignDetailRevision) GetDecisionComment() string`

GetDecisionComment returns the DecisionComment field if non-nil, zero value otherwise.

### GetDecisionCommentOk

`func (o *DesignDetailRevision) GetDecisionCommentOk() (*string, bool)`

GetDecisionCommentOk returns a tuple with the DecisionComment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecisionComment

`func (o *DesignDetailRevision) SetDecisionComment(v string)`

SetDecisionComment sets DecisionComment field to given value.


### SetDecisionCommentNil

`func (o *DesignDetailRevision) SetDecisionCommentNil(b bool)`

 SetDecisionCommentNil sets the value for DecisionComment to be an explicit nil

### UnsetDecisionComment
`func (o *DesignDetailRevision) UnsetDecisionComment()`

UnsetDecisionComment ensures that no value is present for DecisionComment, not even an explicit nil
### GetDesignId

`func (o *DesignDetailRevision) GetDesignId() string`

GetDesignId returns the DesignId field if non-nil, zero value otherwise.

### GetDesignIdOk

`func (o *DesignDetailRevision) GetDesignIdOk() (*string, bool)`

GetDesignIdOk returns a tuple with the DesignId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesignId

`func (o *DesignDetailRevision) SetDesignId(v string)`

SetDesignId sets DesignId field to given value.


### GetEvidence

`func (o *DesignDetailRevision) GetEvidence() []DesignDetailRevisionEvidenceInner`

GetEvidence returns the Evidence field if non-nil, zero value otherwise.

### GetEvidenceOk

`func (o *DesignDetailRevision) GetEvidenceOk() (*[]DesignDetailRevisionEvidenceInner, bool)`

GetEvidenceOk returns a tuple with the Evidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidence

`func (o *DesignDetailRevision) SetEvidence(v []DesignDetailRevisionEvidenceInner)`

SetEvidence sets Evidence field to given value.


### GetFlows

`func (o *DesignDetailRevision) GetFlows() []DesignDetailRevisionFlowsInner`

GetFlows returns the Flows field if non-nil, zero value otherwise.

### GetFlowsOk

`func (o *DesignDetailRevision) GetFlowsOk() (*[]DesignDetailRevisionFlowsInner, bool)`

GetFlowsOk returns a tuple with the Flows field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlows

`func (o *DesignDetailRevision) SetFlows(v []DesignDetailRevisionFlowsInner)`

SetFlows sets Flows field to given value.


### GetFrames

`func (o *DesignDetailRevision) GetFrames() []DesignDetailRevisionFramesInner`

GetFrames returns the Frames field if non-nil, zero value otherwise.

### GetFramesOk

`func (o *DesignDetailRevision) GetFramesOk() (*[]DesignDetailRevisionFramesInner, bool)`

GetFramesOk returns a tuple with the Frames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrames

`func (o *DesignDetailRevision) SetFrames(v []DesignDetailRevisionFramesInner)`

SetFrames sets Frames field to given value.


### GetHtml

`func (o *DesignDetailRevision) GetHtml() string`

GetHtml returns the Html field if non-nil, zero value otherwise.

### GetHtmlOk

`func (o *DesignDetailRevision) GetHtmlOk() (*string, bool)`

GetHtmlOk returns a tuple with the Html field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHtml

`func (o *DesignDetailRevision) SetHtml(v string)`

SetHtml sets Html field to given value.


### GetId

`func (o *DesignDetailRevision) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *DesignDetailRevision) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *DesignDetailRevision) SetId(v string)`

SetId sets Id field to given value.


### GetNumber

`func (o *DesignDetailRevision) GetNumber() float32`

GetNumber returns the Number field if non-nil, zero value otherwise.

### GetNumberOk

`func (o *DesignDetailRevision) GetNumberOk() (*float32, bool)`

GetNumberOk returns a tuple with the Number field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumber

`func (o *DesignDetailRevision) SetNumber(v float32)`

SetNumber sets Number field to given value.


### GetSourcePath

`func (o *DesignDetailRevision) GetSourcePath() string`

GetSourcePath returns the SourcePath field if non-nil, zero value otherwise.

### GetSourcePathOk

`func (o *DesignDetailRevision) GetSourcePathOk() (*string, bool)`

GetSourcePathOk returns a tuple with the SourcePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePath

`func (o *DesignDetailRevision) SetSourcePath(v string)`

SetSourcePath sets SourcePath field to given value.


### SetSourcePathNil

`func (o *DesignDetailRevision) SetSourcePathNil(b bool)`

 SetSourcePathNil sets the value for SourcePath to be an explicit nil

### UnsetSourcePath
`func (o *DesignDetailRevision) UnsetSourcePath()`

UnsetSourcePath ensures that no value is present for SourcePath, not even an explicit nil
### GetSourceTaskId

`func (o *DesignDetailRevision) GetSourceTaskId() string`

GetSourceTaskId returns the SourceTaskId field if non-nil, zero value otherwise.

### GetSourceTaskIdOk

`func (o *DesignDetailRevision) GetSourceTaskIdOk() (*string, bool)`

GetSourceTaskIdOk returns a tuple with the SourceTaskId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceTaskId

`func (o *DesignDetailRevision) SetSourceTaskId(v string)`

SetSourceTaskId sets SourceTaskId field to given value.


### SetSourceTaskIdNil

`func (o *DesignDetailRevision) SetSourceTaskIdNil(b bool)`

 SetSourceTaskIdNil sets the value for SourceTaskId to be an explicit nil

### UnsetSourceTaskId
`func (o *DesignDetailRevision) UnsetSourceTaskId()`

UnsetSourceTaskId ensures that no value is present for SourceTaskId, not even an explicit nil
### GetStatus

`func (o *DesignDetailRevision) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DesignDetailRevision) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DesignDetailRevision) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


