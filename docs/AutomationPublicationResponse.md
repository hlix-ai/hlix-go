# AutomationPublicationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Automation** | [**AutomationDetailResponseAutomation**](AutomationDetailResponseAutomation.md) |  |
**Published** | [**NullableAutomationDetailResponsePublished**](AutomationDetailResponsePublished.md) |  |

## Methods

### NewAutomationPublicationResponse

`func NewAutomationPublicationResponse(automation AutomationDetailResponseAutomation, published NullableAutomationDetailResponsePublished, ) *AutomationPublicationResponse`

NewAutomationPublicationResponse instantiates a new AutomationPublicationResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationPublicationResponseWithDefaults

`func NewAutomationPublicationResponseWithDefaults() *AutomationPublicationResponse`

NewAutomationPublicationResponseWithDefaults instantiates a new AutomationPublicationResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutomation

`func (o *AutomationPublicationResponse) GetAutomation() AutomationDetailResponseAutomation`

GetAutomation returns the Automation field if non-nil, zero value otherwise.

### GetAutomationOk

`func (o *AutomationPublicationResponse) GetAutomationOk() (*AutomationDetailResponseAutomation, bool)`

GetAutomationOk returns a tuple with the Automation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomation

`func (o *AutomationPublicationResponse) SetAutomation(v AutomationDetailResponseAutomation)`

SetAutomation sets Automation field to given value.


### GetPublished

`func (o *AutomationPublicationResponse) GetPublished() AutomationDetailResponsePublished`

GetPublished returns the Published field if non-nil, zero value otherwise.

### GetPublishedOk

`func (o *AutomationPublicationResponse) GetPublishedOk() (*AutomationDetailResponsePublished, bool)`

GetPublishedOk returns a tuple with the Published field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublished

`func (o *AutomationPublicationResponse) SetPublished(v AutomationDetailResponsePublished)`

SetPublished sets Published field to given value.


### SetPublishedNil

`func (o *AutomationPublicationResponse) SetPublishedNil(b bool)`

 SetPublishedNil sets the value for Published to be an explicit nil

### UnsetPublished
`func (o *AutomationPublicationResponse) UnsetPublished()`

UnsetPublished ensures that no value is present for Published, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


