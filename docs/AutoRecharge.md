# AutoRecharge

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AmountMicros** | **int64** |  |
**Available** | **bool** |  |
**BelowMicros** | **int64** |  |
**ChargedThisMonthMicros** | **int64** |  |
**ChargesOnEnable** | **bool** | True when turning auto recharge on now would charge the saved card at once. |
**Enabled** | **bool** |  |
**LastFailure** | [**NullableAutoRechargeLastFailure**](AutoRechargeLastFailure.md) |  |
**MonthlyLimitMicros** | **int64** |  |
**MonthlyLimitSetting** | **NullableInt32** |  |

## Methods

### NewAutoRecharge

`func NewAutoRecharge(amountMicros int64, available bool, belowMicros int64, chargedThisMonthMicros int64, chargesOnEnable bool, enabled bool, lastFailure NullableAutoRechargeLastFailure, monthlyLimitMicros int64, monthlyLimitSetting NullableInt32, ) *AutoRecharge`

NewAutoRecharge instantiates a new AutoRecharge object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutoRechargeWithDefaults

`func NewAutoRechargeWithDefaults() *AutoRecharge`

NewAutoRechargeWithDefaults instantiates a new AutoRecharge object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAmountMicros

`func (o *AutoRecharge) GetAmountMicros() int64`

GetAmountMicros returns the AmountMicros field if non-nil, zero value otherwise.

### GetAmountMicrosOk

`func (o *AutoRecharge) GetAmountMicrosOk() (*int64, bool)`

GetAmountMicrosOk returns a tuple with the AmountMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmountMicros

`func (o *AutoRecharge) SetAmountMicros(v int64)`

SetAmountMicros sets AmountMicros field to given value.


### GetAvailable

`func (o *AutoRecharge) GetAvailable() bool`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *AutoRecharge) GetAvailableOk() (*bool, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *AutoRecharge) SetAvailable(v bool)`

SetAvailable sets Available field to given value.


### GetBelowMicros

`func (o *AutoRecharge) GetBelowMicros() int64`

GetBelowMicros returns the BelowMicros field if non-nil, zero value otherwise.

### GetBelowMicrosOk

`func (o *AutoRecharge) GetBelowMicrosOk() (*int64, bool)`

GetBelowMicrosOk returns a tuple with the BelowMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBelowMicros

`func (o *AutoRecharge) SetBelowMicros(v int64)`

SetBelowMicros sets BelowMicros field to given value.


### GetChargedThisMonthMicros

`func (o *AutoRecharge) GetChargedThisMonthMicros() int64`

GetChargedThisMonthMicros returns the ChargedThisMonthMicros field if non-nil, zero value otherwise.

### GetChargedThisMonthMicrosOk

`func (o *AutoRecharge) GetChargedThisMonthMicrosOk() (*int64, bool)`

GetChargedThisMonthMicrosOk returns a tuple with the ChargedThisMonthMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChargedThisMonthMicros

`func (o *AutoRecharge) SetChargedThisMonthMicros(v int64)`

SetChargedThisMonthMicros sets ChargedThisMonthMicros field to given value.


### GetChargesOnEnable

`func (o *AutoRecharge) GetChargesOnEnable() bool`

GetChargesOnEnable returns the ChargesOnEnable field if non-nil, zero value otherwise.

### GetChargesOnEnableOk

`func (o *AutoRecharge) GetChargesOnEnableOk() (*bool, bool)`

GetChargesOnEnableOk returns a tuple with the ChargesOnEnable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChargesOnEnable

`func (o *AutoRecharge) SetChargesOnEnable(v bool)`

SetChargesOnEnable sets ChargesOnEnable field to given value.


### GetEnabled

`func (o *AutoRecharge) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AutoRecharge) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AutoRecharge) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetLastFailure

`func (o *AutoRecharge) GetLastFailure() AutoRechargeLastFailure`

GetLastFailure returns the LastFailure field if non-nil, zero value otherwise.

### GetLastFailureOk

`func (o *AutoRecharge) GetLastFailureOk() (*AutoRechargeLastFailure, bool)`

GetLastFailureOk returns a tuple with the LastFailure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastFailure

`func (o *AutoRecharge) SetLastFailure(v AutoRechargeLastFailure)`

SetLastFailure sets LastFailure field to given value.


### SetLastFailureNil

`func (o *AutoRecharge) SetLastFailureNil(b bool)`

 SetLastFailureNil sets the value for LastFailure to be an explicit nil

### UnsetLastFailure
`func (o *AutoRecharge) UnsetLastFailure()`

UnsetLastFailure ensures that no value is present for LastFailure, not even an explicit nil
### GetMonthlyLimitMicros

`func (o *AutoRecharge) GetMonthlyLimitMicros() int64`

GetMonthlyLimitMicros returns the MonthlyLimitMicros field if non-nil, zero value otherwise.

### GetMonthlyLimitMicrosOk

`func (o *AutoRecharge) GetMonthlyLimitMicrosOk() (*int64, bool)`

GetMonthlyLimitMicrosOk returns a tuple with the MonthlyLimitMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyLimitMicros

`func (o *AutoRecharge) SetMonthlyLimitMicros(v int64)`

SetMonthlyLimitMicros sets MonthlyLimitMicros field to given value.


### GetMonthlyLimitSetting

`func (o *AutoRecharge) GetMonthlyLimitSetting() int32`

GetMonthlyLimitSetting returns the MonthlyLimitSetting field if non-nil, zero value otherwise.

### GetMonthlyLimitSettingOk

`func (o *AutoRecharge) GetMonthlyLimitSettingOk() (*int32, bool)`

GetMonthlyLimitSettingOk returns a tuple with the MonthlyLimitSetting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthlyLimitSetting

`func (o *AutoRecharge) SetMonthlyLimitSetting(v int32)`

SetMonthlyLimitSetting sets MonthlyLimitSetting field to given value.


### SetMonthlyLimitSettingNil

`func (o *AutoRecharge) SetMonthlyLimitSettingNil(b bool)`

 SetMonthlyLimitSettingNil sets the value for MonthlyLimitSetting to be an explicit nil

### UnsetMonthlyLimitSetting
`func (o *AutoRecharge) UnsetMonthlyLimitSetting()`

UnsetMonthlyLimitSetting ensures that no value is present for MonthlyLimitSetting, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


