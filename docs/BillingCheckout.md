# BillingCheckout

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConfirmCharge** | Pointer to **bool** | The buyer&#39;s yes to a plan change that charges the saved card at once. Without it such a change is refused with &#x60;confirm_charge&#x60;. | [optional]
**Plan** | **string** |  |
**ReturnUrl** | Pointer to **string** |  | [optional]
**SuccessUrl** | Pointer to **string** |  | [optional]

## Methods

### NewBillingCheckout

`func NewBillingCheckout(plan string, ) *BillingCheckout`

NewBillingCheckout instantiates a new BillingCheckout object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewBillingCheckoutWithDefaults

`func NewBillingCheckoutWithDefaults() *BillingCheckout`

NewBillingCheckoutWithDefaults instantiates a new BillingCheckout object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetConfirmCharge

`func (o *BillingCheckout) GetConfirmCharge() bool`

GetConfirmCharge returns the ConfirmCharge field if non-nil, zero value otherwise.

### GetConfirmChargeOk

`func (o *BillingCheckout) GetConfirmChargeOk() (*bool, bool)`

GetConfirmChargeOk returns a tuple with the ConfirmCharge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfirmCharge

`func (o *BillingCheckout) SetConfirmCharge(v bool)`

SetConfirmCharge sets ConfirmCharge field to given value.

### HasConfirmCharge

`func (o *BillingCheckout) HasConfirmCharge() bool`

HasConfirmCharge returns a boolean if a field has been set.

### GetPlan

`func (o *BillingCheckout) GetPlan() string`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *BillingCheckout) GetPlanOk() (*string, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *BillingCheckout) SetPlan(v string)`

SetPlan sets Plan field to given value.


### GetReturnUrl

`func (o *BillingCheckout) GetReturnUrl() string`

GetReturnUrl returns the ReturnUrl field if non-nil, zero value otherwise.

### GetReturnUrlOk

`func (o *BillingCheckout) GetReturnUrlOk() (*string, bool)`

GetReturnUrlOk returns a tuple with the ReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReturnUrl

`func (o *BillingCheckout) SetReturnUrl(v string)`

SetReturnUrl sets ReturnUrl field to given value.

### HasReturnUrl

`func (o *BillingCheckout) HasReturnUrl() bool`

HasReturnUrl returns a boolean if a field has been set.

### GetSuccessUrl

`func (o *BillingCheckout) GetSuccessUrl() string`

GetSuccessUrl returns the SuccessUrl field if non-nil, zero value otherwise.

### GetSuccessUrlOk

`func (o *BillingCheckout) GetSuccessUrlOk() (*string, bool)`

GetSuccessUrlOk returns a tuple with the SuccessUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessUrl

`func (o *BillingCheckout) SetSuccessUrl(v string)`

SetSuccessUrl sets SuccessUrl field to given value.

### HasSuccessUrl

`func (o *BillingCheckout) HasSuccessUrl() bool`

HasSuccessUrl returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


