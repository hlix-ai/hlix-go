# MobileTargetsInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Removed** | Pointer to **[]string** | Ids of targets the person removed. Only these are removed: a target missing from &#x60;targets&#x60; is left as it is. | [optional]
**Targets** | [**[]MobileTargetsInputTargetsInner**](MobileTargetsInputTargetsInner.md) |  |

## Methods

### NewMobileTargetsInput

`func NewMobileTargetsInput(targets []MobileTargetsInputTargetsInner, ) *MobileTargetsInput`

NewMobileTargetsInput instantiates a new MobileTargetsInput object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewMobileTargetsInputWithDefaults

`func NewMobileTargetsInputWithDefaults() *MobileTargetsInput`

NewMobileTargetsInputWithDefaults instantiates a new MobileTargetsInput object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetRemoved

`func (o *MobileTargetsInput) GetRemoved() []string`

GetRemoved returns the Removed field if non-nil, zero value otherwise.

### GetRemovedOk

`func (o *MobileTargetsInput) GetRemovedOk() (*[]string, bool)`

GetRemovedOk returns a tuple with the Removed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemoved

`func (o *MobileTargetsInput) SetRemoved(v []string)`

SetRemoved sets Removed field to given value.

### HasRemoved

`func (o *MobileTargetsInput) HasRemoved() bool`

HasRemoved returns a boolean if a field has been set.

### GetTargets

`func (o *MobileTargetsInput) GetTargets() []MobileTargetsInputTargetsInner`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *MobileTargetsInput) GetTargetsOk() (*[]MobileTargetsInputTargetsInner, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *MobileTargetsInput) SetTargets(v []MobileTargetsInputTargetsInner)`

SetTargets sets Targets field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


