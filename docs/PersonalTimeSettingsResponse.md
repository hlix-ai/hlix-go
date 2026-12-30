# PersonalTimeSettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**GranularitySource** | **string** |  |
**Tracking** | [**PersonalTimeSettingsResponseTracking**](PersonalTimeSettingsResponseTracking.md) |  |
**TrackingEnabled** | **bool** |  |

## Methods

### NewPersonalTimeSettingsResponse

`func NewPersonalTimeSettingsResponse(granularitySource string, tracking PersonalTimeSettingsResponseTracking, trackingEnabled bool, ) *PersonalTimeSettingsResponse`

NewPersonalTimeSettingsResponse instantiates a new PersonalTimeSettingsResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPersonalTimeSettingsResponseWithDefaults

`func NewPersonalTimeSettingsResponseWithDefaults() *PersonalTimeSettingsResponse`

NewPersonalTimeSettingsResponseWithDefaults instantiates a new PersonalTimeSettingsResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetGranularitySource

`func (o *PersonalTimeSettingsResponse) GetGranularitySource() string`

GetGranularitySource returns the GranularitySource field if non-nil, zero value otherwise.

### GetGranularitySourceOk

`func (o *PersonalTimeSettingsResponse) GetGranularitySourceOk() (*string, bool)`

GetGranularitySourceOk returns a tuple with the GranularitySource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularitySource

`func (o *PersonalTimeSettingsResponse) SetGranularitySource(v string)`

SetGranularitySource sets GranularitySource field to given value.


### GetTracking

`func (o *PersonalTimeSettingsResponse) GetTracking() PersonalTimeSettingsResponseTracking`

GetTracking returns the Tracking field if non-nil, zero value otherwise.

### GetTrackingOk

`func (o *PersonalTimeSettingsResponse) GetTrackingOk() (*PersonalTimeSettingsResponseTracking, bool)`

GetTrackingOk returns a tuple with the Tracking field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTracking

`func (o *PersonalTimeSettingsResponse) SetTracking(v PersonalTimeSettingsResponseTracking)`

SetTracking sets Tracking field to given value.


### GetTrackingEnabled

`func (o *PersonalTimeSettingsResponse) GetTrackingEnabled() bool`

GetTrackingEnabled returns the TrackingEnabled field if non-nil, zero value otherwise.

### GetTrackingEnabledOk

`func (o *PersonalTimeSettingsResponse) GetTrackingEnabledOk() (*bool, bool)`

GetTrackingEnabledOk returns a tuple with the TrackingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrackingEnabled

`func (o *PersonalTimeSettingsResponse) SetTrackingEnabled(v bool)`

SetTrackingEnabled sets TrackingEnabled field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


