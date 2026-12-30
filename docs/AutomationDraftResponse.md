# AutomationDraftResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Automation** | [**AutomationDetailResponseAutomation**](AutomationDetailResponseAutomation.md) |  |
**Draft** | [**NullableAutomationDetailResponsePublished**](AutomationDetailResponsePublished.md) |  |
**Issues** | [**[]AutomationDraftResponseIssuesInner**](AutomationDraftResponseIssuesInner.md) |  |
**Webhook** | Pointer to [**AutomationDraftResponseWebhook**](AutomationDraftResponseWebhook.md) |  | [optional]

## Methods

### NewAutomationDraftResponse

`func NewAutomationDraftResponse(automation AutomationDetailResponseAutomation, draft NullableAutomationDetailResponsePublished, issues []AutomationDraftResponseIssuesInner, ) *AutomationDraftResponse`

NewAutomationDraftResponse instantiates a new AutomationDraftResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDraftResponseWithDefaults

`func NewAutomationDraftResponseWithDefaults() *AutomationDraftResponse`

NewAutomationDraftResponseWithDefaults instantiates a new AutomationDraftResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutomation

`func (o *AutomationDraftResponse) GetAutomation() AutomationDetailResponseAutomation`

GetAutomation returns the Automation field if non-nil, zero value otherwise.

### GetAutomationOk

`func (o *AutomationDraftResponse) GetAutomationOk() (*AutomationDetailResponseAutomation, bool)`

GetAutomationOk returns a tuple with the Automation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomation

`func (o *AutomationDraftResponse) SetAutomation(v AutomationDetailResponseAutomation)`

SetAutomation sets Automation field to given value.


### GetDraft

`func (o *AutomationDraftResponse) GetDraft() AutomationDetailResponsePublished`

GetDraft returns the Draft field if non-nil, zero value otherwise.

### GetDraftOk

`func (o *AutomationDraftResponse) GetDraftOk() (*AutomationDetailResponsePublished, bool)`

GetDraftOk returns a tuple with the Draft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraft

`func (o *AutomationDraftResponse) SetDraft(v AutomationDetailResponsePublished)`

SetDraft sets Draft field to given value.


### SetDraftNil

`func (o *AutomationDraftResponse) SetDraftNil(b bool)`

 SetDraftNil sets the value for Draft to be an explicit nil

### UnsetDraft
`func (o *AutomationDraftResponse) UnsetDraft()`

UnsetDraft ensures that no value is present for Draft, not even an explicit nil
### GetIssues

`func (o *AutomationDraftResponse) GetIssues() []AutomationDraftResponseIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *AutomationDraftResponse) GetIssuesOk() (*[]AutomationDraftResponseIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *AutomationDraftResponse) SetIssues(v []AutomationDraftResponseIssuesInner)`

SetIssues sets Issues field to given value.


### GetWebhook

`func (o *AutomationDraftResponse) GetWebhook() AutomationDraftResponseWebhook`

GetWebhook returns the Webhook field if non-nil, zero value otherwise.

### GetWebhookOk

`func (o *AutomationDraftResponse) GetWebhookOk() (*AutomationDraftResponseWebhook, bool)`

GetWebhookOk returns a tuple with the Webhook field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhook

`func (o *AutomationDraftResponse) SetWebhook(v AutomationDraftResponseWebhook)`

SetWebhook sets Webhook field to given value.

### HasWebhook

`func (o *AutomationDraftResponse) HasWebhook() bool`

HasWebhook returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


