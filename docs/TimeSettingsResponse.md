# TimeSettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutoApprove** | **bool** |  |
**DefaultAgentBilling** | [**SingleProjectBillingContractResponseContractAgentBilling**](SingleProjectBillingContractResponseContractAgentBilling.md) |  |
**DefaultRateTiers** | [**NullableTimeSettingsResponseDefaultRateTiers**](TimeSettingsResponseDefaultRateTiers.md) |  |
**Tracking** | [**PersonalTimeSettingsResponseTracking**](PersonalTimeSettingsResponseTracking.md) |  |
**TrackingEnabled** | **bool** |  |

## Methods

### NewTimeSettingsResponse

`func NewTimeSettingsResponse(autoApprove bool, defaultAgentBilling SingleProjectBillingContractResponseContractAgentBilling, defaultRateTiers NullableTimeSettingsResponseDefaultRateTiers, tracking PersonalTimeSettingsResponseTracking, trackingEnabled bool, ) *TimeSettingsResponse`

NewTimeSettingsResponse instantiates a new TimeSettingsResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTimeSettingsResponseWithDefaults

`func NewTimeSettingsResponseWithDefaults() *TimeSettingsResponse`

NewTimeSettingsResponseWithDefaults instantiates a new TimeSettingsResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutoApprove

`func (o *TimeSettingsResponse) GetAutoApprove() bool`

GetAutoApprove returns the AutoApprove field if non-nil, zero value otherwise.

### GetAutoApproveOk

`func (o *TimeSettingsResponse) GetAutoApproveOk() (*bool, bool)`

GetAutoApproveOk returns a tuple with the AutoApprove field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoApprove

`func (o *TimeSettingsResponse) SetAutoApprove(v bool)`

SetAutoApprove sets AutoApprove field to given value.


### GetDefaultAgentBilling

`func (o *TimeSettingsResponse) GetDefaultAgentBilling() SingleProjectBillingContractResponseContractAgentBilling`

GetDefaultAgentBilling returns the DefaultAgentBilling field if non-nil, zero value otherwise.

### GetDefaultAgentBillingOk

`func (o *TimeSettingsResponse) GetDefaultAgentBillingOk() (*SingleProjectBillingContractResponseContractAgentBilling, bool)`

GetDefaultAgentBillingOk returns a tuple with the DefaultAgentBilling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultAgentBilling

`func (o *TimeSettingsResponse) SetDefaultAgentBilling(v SingleProjectBillingContractResponseContractAgentBilling)`

SetDefaultAgentBilling sets DefaultAgentBilling field to given value.


### GetDefaultRateTiers

`func (o *TimeSettingsResponse) GetDefaultRateTiers() TimeSettingsResponseDefaultRateTiers`

GetDefaultRateTiers returns the DefaultRateTiers field if non-nil, zero value otherwise.

### GetDefaultRateTiersOk

`func (o *TimeSettingsResponse) GetDefaultRateTiersOk() (*TimeSettingsResponseDefaultRateTiers, bool)`

GetDefaultRateTiersOk returns a tuple with the DefaultRateTiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultRateTiers

`func (o *TimeSettingsResponse) SetDefaultRateTiers(v TimeSettingsResponseDefaultRateTiers)`

SetDefaultRateTiers sets DefaultRateTiers field to given value.


### SetDefaultRateTiersNil

`func (o *TimeSettingsResponse) SetDefaultRateTiersNil(b bool)`

 SetDefaultRateTiersNil sets the value for DefaultRateTiers to be an explicit nil

### UnsetDefaultRateTiers
`func (o *TimeSettingsResponse) UnsetDefaultRateTiers()`

UnsetDefaultRateTiers ensures that no value is present for DefaultRateTiers, not even an explicit nil
### GetTracking

`func (o *TimeSettingsResponse) GetTracking() PersonalTimeSettingsResponseTracking`

GetTracking returns the Tracking field if non-nil, zero value otherwise.

### GetTrackingOk

`func (o *TimeSettingsResponse) GetTrackingOk() (*PersonalTimeSettingsResponseTracking, bool)`

GetTrackingOk returns a tuple with the Tracking field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTracking

`func (o *TimeSettingsResponse) SetTracking(v PersonalTimeSettingsResponseTracking)`

SetTracking sets Tracking field to given value.


### GetTrackingEnabled

`func (o *TimeSettingsResponse) GetTrackingEnabled() bool`

GetTrackingEnabled returns the TrackingEnabled field if non-nil, zero value otherwise.

### GetTrackingEnabledOk

`func (o *TimeSettingsResponse) GetTrackingEnabledOk() (*bool, bool)`

GetTrackingEnabledOk returns a tuple with the TrackingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrackingEnabled

`func (o *TimeSettingsResponse) SetTrackingEnabled(v bool)`

SetTrackingEnabled sets TrackingEnabled field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


