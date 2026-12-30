# AutomationCapabilitiesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Capabilities** | [**[]AutomationCapabilitiesResponseCapabilitiesInner**](AutomationCapabilitiesResponseCapabilitiesInner.md) |  |
**NextCursor** | **NullableString** |  |

## Methods

### NewAutomationCapabilitiesResponse

`func NewAutomationCapabilitiesResponse(capabilities []AutomationCapabilitiesResponseCapabilitiesInner, nextCursor NullableString, ) *AutomationCapabilitiesResponse`

NewAutomationCapabilitiesResponse instantiates a new AutomationCapabilitiesResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationCapabilitiesResponseWithDefaults

`func NewAutomationCapabilitiesResponseWithDefaults() *AutomationCapabilitiesResponse`

NewAutomationCapabilitiesResponseWithDefaults instantiates a new AutomationCapabilitiesResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCapabilities

`func (o *AutomationCapabilitiesResponse) GetCapabilities() []AutomationCapabilitiesResponseCapabilitiesInner`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *AutomationCapabilitiesResponse) GetCapabilitiesOk() (*[]AutomationCapabilitiesResponseCapabilitiesInner, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *AutomationCapabilitiesResponse) SetCapabilities(v []AutomationCapabilitiesResponseCapabilitiesInner)`

SetCapabilities sets Capabilities field to given value.


### GetNextCursor

`func (o *AutomationCapabilitiesResponse) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *AutomationCapabilitiesResponse) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *AutomationCapabilitiesResponse) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.


### SetNextCursorNil

`func (o *AutomationCapabilitiesResponse) SetNextCursorNil(b bool)`

 SetNextCursorNil sets the value for NextCursor to be an explicit nil

### UnsetNextCursor
`func (o *AutomationCapabilitiesResponse) UnsetNextCursor()`

UnsetNextCursor ensures that no value is present for NextCursor, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


