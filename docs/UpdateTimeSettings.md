# UpdateTimeSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutoApprove** | Pointer to **bool** |  | [optional]
**DefaultAgentBilling** | Pointer to [**UpdateTimeSettingsDefaultAgentBilling**](UpdateTimeSettingsDefaultAgentBilling.md) |  | [optional]
**DefaultRateTiers** | Pointer to [**NullableUpdateTimeSettingsDefaultRateTiers**](UpdateTimeSettingsDefaultRateTiers.md) |  | [optional]
**Tracking** | Pointer to [**UpdateTimeSettingsTracking**](UpdateTimeSettingsTracking.md) |  | [optional]
**TrackingEnabled** | Pointer to **bool** |  | [optional]

## Methods

### NewUpdateTimeSettings

`func NewUpdateTimeSettings() *UpdateTimeSettings`

NewUpdateTimeSettings instantiates a new UpdateTimeSettings object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewUpdateTimeSettingsWithDefaults

`func NewUpdateTimeSettingsWithDefaults() *UpdateTimeSettings`

NewUpdateTimeSettingsWithDefaults instantiates a new UpdateTimeSettings object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutoApprove

`func (o *UpdateTimeSettings) GetAutoApprove() bool`

GetAutoApprove returns the AutoApprove field if non-nil, zero value otherwise.

### GetAutoApproveOk

`func (o *UpdateTimeSettings) GetAutoApproveOk() (*bool, bool)`

GetAutoApproveOk returns a tuple with the AutoApprove field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoApprove

`func (o *UpdateTimeSettings) SetAutoApprove(v bool)`

SetAutoApprove sets AutoApprove field to given value.

### HasAutoApprove

`func (o *UpdateTimeSettings) HasAutoApprove() bool`

HasAutoApprove returns a boolean if a field has been set.

### GetDefaultAgentBilling

`func (o *UpdateTimeSettings) GetDefaultAgentBilling() UpdateTimeSettingsDefaultAgentBilling`

GetDefaultAgentBilling returns the DefaultAgentBilling field if non-nil, zero value otherwise.

### GetDefaultAgentBillingOk

`func (o *UpdateTimeSettings) GetDefaultAgentBillingOk() (*UpdateTimeSettingsDefaultAgentBilling, bool)`

GetDefaultAgentBillingOk returns a tuple with the DefaultAgentBilling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultAgentBilling

`func (o *UpdateTimeSettings) SetDefaultAgentBilling(v UpdateTimeSettingsDefaultAgentBilling)`

SetDefaultAgentBilling sets DefaultAgentBilling field to given value.

### HasDefaultAgentBilling

`func (o *UpdateTimeSettings) HasDefaultAgentBilling() bool`

HasDefaultAgentBilling returns a boolean if a field has been set.

### GetDefaultRateTiers

`func (o *UpdateTimeSettings) GetDefaultRateTiers() UpdateTimeSettingsDefaultRateTiers`

GetDefaultRateTiers returns the DefaultRateTiers field if non-nil, zero value otherwise.

### GetDefaultRateTiersOk

`func (o *UpdateTimeSettings) GetDefaultRateTiersOk() (*UpdateTimeSettingsDefaultRateTiers, bool)`

GetDefaultRateTiersOk returns a tuple with the DefaultRateTiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultRateTiers

`func (o *UpdateTimeSettings) SetDefaultRateTiers(v UpdateTimeSettingsDefaultRateTiers)`

SetDefaultRateTiers sets DefaultRateTiers field to given value.

### HasDefaultRateTiers

`func (o *UpdateTimeSettings) HasDefaultRateTiers() bool`

HasDefaultRateTiers returns a boolean if a field has been set.

### SetDefaultRateTiersNil

`func (o *UpdateTimeSettings) SetDefaultRateTiersNil(b bool)`

 SetDefaultRateTiersNil sets the value for DefaultRateTiers to be an explicit nil

### UnsetDefaultRateTiers
`func (o *UpdateTimeSettings) UnsetDefaultRateTiers()`

UnsetDefaultRateTiers ensures that no value is present for DefaultRateTiers, not even an explicit nil
### GetTracking

`func (o *UpdateTimeSettings) GetTracking() UpdateTimeSettingsTracking`

GetTracking returns the Tracking field if non-nil, zero value otherwise.

### GetTrackingOk

`func (o *UpdateTimeSettings) GetTrackingOk() (*UpdateTimeSettingsTracking, bool)`

GetTrackingOk returns a tuple with the Tracking field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTracking

`func (o *UpdateTimeSettings) SetTracking(v UpdateTimeSettingsTracking)`

SetTracking sets Tracking field to given value.

### HasTracking

`func (o *UpdateTimeSettings) HasTracking() bool`

HasTracking returns a boolean if a field has been set.

### GetTrackingEnabled

`func (o *UpdateTimeSettings) GetTrackingEnabled() bool`

GetTrackingEnabled returns the TrackingEnabled field if non-nil, zero value otherwise.

### GetTrackingEnabledOk

`func (o *UpdateTimeSettings) GetTrackingEnabledOk() (*bool, bool)`

GetTrackingEnabledOk returns a tuple with the TrackingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrackingEnabled

`func (o *UpdateTimeSettings) SetTrackingEnabled(v bool)`

SetTrackingEnabled sets TrackingEnabled field to given value.

### HasTrackingEnabled

`func (o *UpdateTimeSettings) HasTrackingEnabled() bool`

HasTrackingEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


