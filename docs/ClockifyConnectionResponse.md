# ClockifyConnectionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Connected** | **bool** |  |
**Settings** | [**NullableClockifyConnectionResponseSettings**](ClockifyConnectionResponseSettings.md) |  |

## Methods

### NewClockifyConnectionResponse

`func NewClockifyConnectionResponse(connected bool, settings NullableClockifyConnectionResponseSettings, ) *ClockifyConnectionResponse`

NewClockifyConnectionResponse instantiates a new ClockifyConnectionResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClockifyConnectionResponseWithDefaults

`func NewClockifyConnectionResponseWithDefaults() *ClockifyConnectionResponse`

NewClockifyConnectionResponseWithDefaults instantiates a new ClockifyConnectionResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetConnected

`func (o *ClockifyConnectionResponse) GetConnected() bool`

GetConnected returns the Connected field if non-nil, zero value otherwise.

### GetConnectedOk

`func (o *ClockifyConnectionResponse) GetConnectedOk() (*bool, bool)`

GetConnectedOk returns a tuple with the Connected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnected

`func (o *ClockifyConnectionResponse) SetConnected(v bool)`

SetConnected sets Connected field to given value.


### GetSettings

`func (o *ClockifyConnectionResponse) GetSettings() ClockifyConnectionResponseSettings`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *ClockifyConnectionResponse) GetSettingsOk() (*ClockifyConnectionResponseSettings, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *ClockifyConnectionResponse) SetSettings(v ClockifyConnectionResponseSettings)`

SetSettings sets Settings field to given value.


### SetSettingsNil

`func (o *ClockifyConnectionResponse) SetSettingsNil(b bool)`

 SetSettingsNil sets the value for Settings to be an explicit nil

### UnsetSettings
`func (o *ClockifyConnectionResponse) UnsetSettings()`

UnsetSettings ensures that no value is present for Settings, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


