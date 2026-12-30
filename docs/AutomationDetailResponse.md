# AutomationDetailResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Automation** | [**AutomationDetailResponseAutomation**](AutomationDetailResponseAutomation.md) |  |
**Draft** | [**AutomationDetailResponseDraft**](AutomationDetailResponseDraft.md) |  |
**Published** | [**NullableAutomationDetailResponsePublished**](AutomationDetailResponsePublished.md) |  |

## Methods

### NewAutomationDetailResponse

`func NewAutomationDetailResponse(automation AutomationDetailResponseAutomation, draft AutomationDetailResponseDraft, published NullableAutomationDetailResponsePublished, ) *AutomationDetailResponse`

NewAutomationDetailResponse instantiates a new AutomationDetailResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDetailResponseWithDefaults

`func NewAutomationDetailResponseWithDefaults() *AutomationDetailResponse`

NewAutomationDetailResponseWithDefaults instantiates a new AutomationDetailResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutomation

`func (o *AutomationDetailResponse) GetAutomation() AutomationDetailResponseAutomation`

GetAutomation returns the Automation field if non-nil, zero value otherwise.

### GetAutomationOk

`func (o *AutomationDetailResponse) GetAutomationOk() (*AutomationDetailResponseAutomation, bool)`

GetAutomationOk returns a tuple with the Automation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomation

`func (o *AutomationDetailResponse) SetAutomation(v AutomationDetailResponseAutomation)`

SetAutomation sets Automation field to given value.


### GetDraft

`func (o *AutomationDetailResponse) GetDraft() AutomationDetailResponseDraft`

GetDraft returns the Draft field if non-nil, zero value otherwise.

### GetDraftOk

`func (o *AutomationDetailResponse) GetDraftOk() (*AutomationDetailResponseDraft, bool)`

GetDraftOk returns a tuple with the Draft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraft

`func (o *AutomationDetailResponse) SetDraft(v AutomationDetailResponseDraft)`

SetDraft sets Draft field to given value.


### GetPublished

`func (o *AutomationDetailResponse) GetPublished() AutomationDetailResponsePublished`

GetPublished returns the Published field if non-nil, zero value otherwise.

### GetPublishedOk

`func (o *AutomationDetailResponse) GetPublishedOk() (*AutomationDetailResponsePublished, bool)`

GetPublishedOk returns a tuple with the Published field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublished

`func (o *AutomationDetailResponse) SetPublished(v AutomationDetailResponsePublished)`

SetPublished sets Published field to given value.


### SetPublishedNil

`func (o *AutomationDetailResponse) SetPublishedNil(b bool)`

 SetPublishedNil sets the value for Published to be an explicit nil

### UnsetPublished
`func (o *AutomationDetailResponse) UnsetPublished()`

UnsetPublished ensures that no value is present for Published, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


