# VoiceGiftStanding

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BillingUnreachable** | **bool** | The call that just ended was ended because billing could not be asked for its next minutes, not for lack of credit. |
**Open** | **bool** | A call of theirs still holds the minutes; &#x60;seconds&#x60; is what is left once it has settled. |
**Seconds** | **int32** | Free talking seconds the person would get now. 0 when there are none, or when their own credit pays. |

## Methods

### NewVoiceGiftStanding

`func NewVoiceGiftStanding(billingUnreachable bool, open bool, seconds int32, ) *VoiceGiftStanding`

NewVoiceGiftStanding instantiates a new VoiceGiftStanding object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewVoiceGiftStandingWithDefaults

`func NewVoiceGiftStandingWithDefaults() *VoiceGiftStanding`

NewVoiceGiftStandingWithDefaults instantiates a new VoiceGiftStanding object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBillingUnreachable

`func (o *VoiceGiftStanding) GetBillingUnreachable() bool`

GetBillingUnreachable returns the BillingUnreachable field if non-nil, zero value otherwise.

### GetBillingUnreachableOk

`func (o *VoiceGiftStanding) GetBillingUnreachableOk() (*bool, bool)`

GetBillingUnreachableOk returns a tuple with the BillingUnreachable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillingUnreachable

`func (o *VoiceGiftStanding) SetBillingUnreachable(v bool)`

SetBillingUnreachable sets BillingUnreachable field to given value.


### GetOpen

`func (o *VoiceGiftStanding) GetOpen() bool`

GetOpen returns the Open field if non-nil, zero value otherwise.

### GetOpenOk

`func (o *VoiceGiftStanding) GetOpenOk() (*bool, bool)`

GetOpenOk returns a tuple with the Open field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpen

`func (o *VoiceGiftStanding) SetOpen(v bool)`

SetOpen sets Open field to given value.


### GetSeconds

`func (o *VoiceGiftStanding) GetSeconds() int32`

GetSeconds returns the Seconds field if non-nil, zero value otherwise.

### GetSecondsOk

`func (o *VoiceGiftStanding) GetSecondsOk() (*int32, bool)`

GetSecondsOk returns a tuple with the Seconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeconds

`func (o *VoiceGiftStanding) SetSeconds(v int32)`

SetSeconds sets Seconds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


