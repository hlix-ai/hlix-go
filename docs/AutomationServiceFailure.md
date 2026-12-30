# AutomationServiceFailure

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** |  |
**Error** | **string** |  |
**Issues** | Pointer to [**[]AutomationDraftResponseIssuesInner**](AutomationDraftResponseIssuesInner.md) |  | [optional]

## Methods

### NewAutomationServiceFailure

`func NewAutomationServiceFailure(code string, error_ string, ) *AutomationServiceFailure`

NewAutomationServiceFailure instantiates a new AutomationServiceFailure object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationServiceFailureWithDefaults

`func NewAutomationServiceFailureWithDefaults() *AutomationServiceFailure`

NewAutomationServiceFailureWithDefaults instantiates a new AutomationServiceFailure object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCode

`func (o *AutomationServiceFailure) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *AutomationServiceFailure) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *AutomationServiceFailure) SetCode(v string)`

SetCode sets Code field to given value.


### GetError

`func (o *AutomationServiceFailure) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *AutomationServiceFailure) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *AutomationServiceFailure) SetError(v string)`

SetError sets Error field to given value.


### GetIssues

`func (o *AutomationServiceFailure) GetIssues() []AutomationDraftResponseIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *AutomationServiceFailure) GetIssuesOk() (*[]AutomationDraftResponseIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *AutomationServiceFailure) SetIssues(v []AutomationDraftResponseIssuesInner)`

SetIssues sets Issues field to given value.

### HasIssues

`func (o *AutomationServiceFailure) HasIssues() bool`

HasIssues returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


