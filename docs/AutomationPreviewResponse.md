# AutomationPreviewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Issues** | [**[]AutomationDraftResponseIssuesInner**](AutomationDraftResponseIssuesInner.md) |  |
**Matched** | **bool** |  |
**Steps** | [**[]AutomationPreviewResponseStepsInner**](AutomationPreviewResponseStepsInner.md) |  |
**Valid** | **bool** |  |

## Methods

### NewAutomationPreviewResponse

`func NewAutomationPreviewResponse(issues []AutomationDraftResponseIssuesInner, matched bool, steps []AutomationPreviewResponseStepsInner, valid bool, ) *AutomationPreviewResponse`

NewAutomationPreviewResponse instantiates a new AutomationPreviewResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationPreviewResponseWithDefaults

`func NewAutomationPreviewResponseWithDefaults() *AutomationPreviewResponse`

NewAutomationPreviewResponseWithDefaults instantiates a new AutomationPreviewResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetIssues

`func (o *AutomationPreviewResponse) GetIssues() []AutomationDraftResponseIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *AutomationPreviewResponse) GetIssuesOk() (*[]AutomationDraftResponseIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *AutomationPreviewResponse) SetIssues(v []AutomationDraftResponseIssuesInner)`

SetIssues sets Issues field to given value.


### GetMatched

`func (o *AutomationPreviewResponse) GetMatched() bool`

GetMatched returns the Matched field if non-nil, zero value otherwise.

### GetMatchedOk

`func (o *AutomationPreviewResponse) GetMatchedOk() (*bool, bool)`

GetMatchedOk returns a tuple with the Matched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatched

`func (o *AutomationPreviewResponse) SetMatched(v bool)`

SetMatched sets Matched field to given value.


### GetSteps

`func (o *AutomationPreviewResponse) GetSteps() []AutomationPreviewResponseStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *AutomationPreviewResponse) GetStepsOk() (*[]AutomationPreviewResponseStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *AutomationPreviewResponse) SetSteps(v []AutomationPreviewResponseStepsInner)`

SetSteps sets Steps field to given value.


### GetValid

`func (o *AutomationPreviewResponse) GetValid() bool`

GetValid returns the Valid field if non-nil, zero value otherwise.

### GetValidOk

`func (o *AutomationPreviewResponse) GetValidOk() (*bool, bool)`

GetValidOk returns a tuple with the Valid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValid

`func (o *AutomationPreviewResponse) SetValid(v bool)`

SetValid sets Valid field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


