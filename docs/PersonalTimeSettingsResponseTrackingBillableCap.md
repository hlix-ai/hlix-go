# PersonalTimeSettingsResponseTrackingBillableCap

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ByProject** | Pointer to [**map[string]PersonalTimeSettingsResponseTrackingBillableCapByProjectValue**](PersonalTimeSettingsResponseTrackingBillableCapByProjectValue.md) |  | [optional]
**DailyHours** | Pointer to **float32** |  | [optional] [default to 8]
**Enabled** | Pointer to **bool** |  | [optional] [default to false]

## Methods

### NewPersonalTimeSettingsResponseTrackingBillableCap

`func NewPersonalTimeSettingsResponseTrackingBillableCap() *PersonalTimeSettingsResponseTrackingBillableCap`

NewPersonalTimeSettingsResponseTrackingBillableCap instantiates a new PersonalTimeSettingsResponseTrackingBillableCap object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPersonalTimeSettingsResponseTrackingBillableCapWithDefaults

`func NewPersonalTimeSettingsResponseTrackingBillableCapWithDefaults() *PersonalTimeSettingsResponseTrackingBillableCap`

NewPersonalTimeSettingsResponseTrackingBillableCapWithDefaults instantiates a new PersonalTimeSettingsResponseTrackingBillableCap object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetByProject

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) GetByProject() map[string]PersonalTimeSettingsResponseTrackingBillableCapByProjectValue`

GetByProject returns the ByProject field if non-nil, zero value otherwise.

### GetByProjectOk

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) GetByProjectOk() (*map[string]PersonalTimeSettingsResponseTrackingBillableCapByProjectValue, bool)`

GetByProjectOk returns a tuple with the ByProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByProject

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) SetByProject(v map[string]PersonalTimeSettingsResponseTrackingBillableCapByProjectValue)`

SetByProject sets ByProject field to given value.

### HasByProject

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) HasByProject() bool`

HasByProject returns a boolean if a field has been set.

### GetDailyHours

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) GetDailyHours() float32`

GetDailyHours returns the DailyHours field if non-nil, zero value otherwise.

### GetDailyHoursOk

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) GetDailyHoursOk() (*float32, bool)`

GetDailyHoursOk returns a tuple with the DailyHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDailyHours

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) SetDailyHours(v float32)`

SetDailyHours sets DailyHours field to given value.

### HasDailyHours

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) HasDailyHours() bool`

HasDailyHours returns a boolean if a field has been set.

### GetEnabled

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *PersonalTimeSettingsResponseTrackingBillableCap) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


