# ClientRequestDetailCurrentPlanPlan

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AcceptanceCriteria** | **[]string** |  |
**Assumptions** | **[]string** |  |
**Design** | Pointer to [**ClientRequestDetailCurrentPlanPlanDesign**](ClientRequestDetailCurrentPlanPlanDesign.md) |  | [optional]
**Scope** | **[]string** |  |
**Steps** | Pointer to [**[]ClientRequestDetailCurrentPlanPlanStepsInner**](ClientRequestDetailCurrentPlanPlanStepsInner.md) |  | [optional]
**Summary** | **string** |  |
**Title** | **string** |  |
**Walkthrough** | Pointer to [**[]ClientRequestDetailCurrentPlanPlanWalkthroughInner**](ClientRequestDetailCurrentPlanPlanWalkthroughInner.md) |  | [optional]

## Methods

### NewClientRequestDetailCurrentPlanPlan

`func NewClientRequestDetailCurrentPlanPlan(acceptanceCriteria []string, assumptions []string, scope []string, summary string, title string, ) *ClientRequestDetailCurrentPlanPlan`

NewClientRequestDetailCurrentPlanPlan instantiates a new ClientRequestDetailCurrentPlanPlan object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientRequestDetailCurrentPlanPlanWithDefaults

`func NewClientRequestDetailCurrentPlanPlanWithDefaults() *ClientRequestDetailCurrentPlanPlan`

NewClientRequestDetailCurrentPlanPlanWithDefaults instantiates a new ClientRequestDetailCurrentPlanPlan object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAcceptanceCriteria

`func (o *ClientRequestDetailCurrentPlanPlan) GetAcceptanceCriteria() []string`

GetAcceptanceCriteria returns the AcceptanceCriteria field if non-nil, zero value otherwise.

### GetAcceptanceCriteriaOk

`func (o *ClientRequestDetailCurrentPlanPlan) GetAcceptanceCriteriaOk() (*[]string, bool)`

GetAcceptanceCriteriaOk returns a tuple with the AcceptanceCriteria field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptanceCriteria

`func (o *ClientRequestDetailCurrentPlanPlan) SetAcceptanceCriteria(v []string)`

SetAcceptanceCriteria sets AcceptanceCriteria field to given value.


### GetAssumptions

`func (o *ClientRequestDetailCurrentPlanPlan) GetAssumptions() []string`

GetAssumptions returns the Assumptions field if non-nil, zero value otherwise.

### GetAssumptionsOk

`func (o *ClientRequestDetailCurrentPlanPlan) GetAssumptionsOk() (*[]string, bool)`

GetAssumptionsOk returns a tuple with the Assumptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssumptions

`func (o *ClientRequestDetailCurrentPlanPlan) SetAssumptions(v []string)`

SetAssumptions sets Assumptions field to given value.


### GetDesign

`func (o *ClientRequestDetailCurrentPlanPlan) GetDesign() ClientRequestDetailCurrentPlanPlanDesign`

GetDesign returns the Design field if non-nil, zero value otherwise.

### GetDesignOk

`func (o *ClientRequestDetailCurrentPlanPlan) GetDesignOk() (*ClientRequestDetailCurrentPlanPlanDesign, bool)`

GetDesignOk returns a tuple with the Design field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesign

`func (o *ClientRequestDetailCurrentPlanPlan) SetDesign(v ClientRequestDetailCurrentPlanPlanDesign)`

SetDesign sets Design field to given value.

### HasDesign

`func (o *ClientRequestDetailCurrentPlanPlan) HasDesign() bool`

HasDesign returns a boolean if a field has been set.

### GetScope

`func (o *ClientRequestDetailCurrentPlanPlan) GetScope() []string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *ClientRequestDetailCurrentPlanPlan) GetScopeOk() (*[]string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *ClientRequestDetailCurrentPlanPlan) SetScope(v []string)`

SetScope sets Scope field to given value.


### GetSteps

`func (o *ClientRequestDetailCurrentPlanPlan) GetSteps() []ClientRequestDetailCurrentPlanPlanStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *ClientRequestDetailCurrentPlanPlan) GetStepsOk() (*[]ClientRequestDetailCurrentPlanPlanStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *ClientRequestDetailCurrentPlanPlan) SetSteps(v []ClientRequestDetailCurrentPlanPlanStepsInner)`

SetSteps sets Steps field to given value.

### HasSteps

`func (o *ClientRequestDetailCurrentPlanPlan) HasSteps() bool`

HasSteps returns a boolean if a field has been set.

### GetSummary

`func (o *ClientRequestDetailCurrentPlanPlan) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *ClientRequestDetailCurrentPlanPlan) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *ClientRequestDetailCurrentPlanPlan) SetSummary(v string)`

SetSummary sets Summary field to given value.


### GetTitle

`func (o *ClientRequestDetailCurrentPlanPlan) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ClientRequestDetailCurrentPlanPlan) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ClientRequestDetailCurrentPlanPlan) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetWalkthrough

`func (o *ClientRequestDetailCurrentPlanPlan) GetWalkthrough() []ClientRequestDetailCurrentPlanPlanWalkthroughInner`

GetWalkthrough returns the Walkthrough field if non-nil, zero value otherwise.

### GetWalkthroughOk

`func (o *ClientRequestDetailCurrentPlanPlan) GetWalkthroughOk() (*[]ClientRequestDetailCurrentPlanPlanWalkthroughInner, bool)`

GetWalkthroughOk returns a tuple with the Walkthrough field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWalkthrough

`func (o *ClientRequestDetailCurrentPlanPlan) SetWalkthrough(v []ClientRequestDetailCurrentPlanPlanWalkthroughInner)`

SetWalkthrough sets Walkthrough field to given value.

### HasWalkthrough

`func (o *ClientRequestDetailCurrentPlanPlan) HasWalkthrough() bool`

HasWalkthrough returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


