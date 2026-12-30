# StartAutopilot

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExtendRunId** | Pointer to **string** |  | [optional]
**Handoffs** | Pointer to [**[]StartAutopilotHandoffsInner**](StartAutopilotHandoffsInner.md) | The id and exact takeover time of every selected cycle with a saved handoff. A change returns 409. | [optional]
**RepoId** | Pointer to **string** |  | [optional]
**Scope** | [**StartAutopilotScope**](StartAutopilotScope.md) |  |
**SlugHint** | Pointer to **string** |  | [optional]

## Methods

### NewStartAutopilot

`func NewStartAutopilot(scope StartAutopilotScope, ) *StartAutopilot`

NewStartAutopilot instantiates a new StartAutopilot object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewStartAutopilotWithDefaults

`func NewStartAutopilotWithDefaults() *StartAutopilot`

NewStartAutopilotWithDefaults instantiates a new StartAutopilot object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetExtendRunId

`func (o *StartAutopilot) GetExtendRunId() string`

GetExtendRunId returns the ExtendRunId field if non-nil, zero value otherwise.

### GetExtendRunIdOk

`func (o *StartAutopilot) GetExtendRunIdOk() (*string, bool)`

GetExtendRunIdOk returns a tuple with the ExtendRunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtendRunId

`func (o *StartAutopilot) SetExtendRunId(v string)`

SetExtendRunId sets ExtendRunId field to given value.

### HasExtendRunId

`func (o *StartAutopilot) HasExtendRunId() bool`

HasExtendRunId returns a boolean if a field has been set.

### GetHandoffs

`func (o *StartAutopilot) GetHandoffs() []StartAutopilotHandoffsInner`

GetHandoffs returns the Handoffs field if non-nil, zero value otherwise.

### GetHandoffsOk

`func (o *StartAutopilot) GetHandoffsOk() (*[]StartAutopilotHandoffsInner, bool)`

GetHandoffsOk returns a tuple with the Handoffs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHandoffs

`func (o *StartAutopilot) SetHandoffs(v []StartAutopilotHandoffsInner)`

SetHandoffs sets Handoffs field to given value.

### HasHandoffs

`func (o *StartAutopilot) HasHandoffs() bool`

HasHandoffs returns a boolean if a field has been set.

### GetRepoId

`func (o *StartAutopilot) GetRepoId() string`

GetRepoId returns the RepoId field if non-nil, zero value otherwise.

### GetRepoIdOk

`func (o *StartAutopilot) GetRepoIdOk() (*string, bool)`

GetRepoIdOk returns a tuple with the RepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoId

`func (o *StartAutopilot) SetRepoId(v string)`

SetRepoId sets RepoId field to given value.

### HasRepoId

`func (o *StartAutopilot) HasRepoId() bool`

HasRepoId returns a boolean if a field has been set.

### GetScope

`func (o *StartAutopilot) GetScope() StartAutopilotScope`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *StartAutopilot) GetScopeOk() (*StartAutopilotScope, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *StartAutopilot) SetScope(v StartAutopilotScope)`

SetScope sets Scope field to given value.


### GetSlugHint

`func (o *StartAutopilot) GetSlugHint() string`

GetSlugHint returns the SlugHint field if non-nil, zero value otherwise.

### GetSlugHintOk

`func (o *StartAutopilot) GetSlugHintOk() (*string, bool)`

GetSlugHintOk returns a tuple with the SlugHint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlugHint

`func (o *StartAutopilot) SetSlugHint(v string)`

SetSlugHint sets SlugHint field to given value.

### HasSlugHint

`func (o *StartAutopilot) HasSlugHint() bool`

HasSlugHint returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


