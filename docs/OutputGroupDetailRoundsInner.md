# OutputGroupDetailRoundsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**At** | **int32** |  |
**BilledMicros** | **NullableInt64** | What this version&#39;s media calls were billed. |
**Parts** | [**[]OutputGroupDetailRoundsInnerPartsInner**](OutputGroupDetailRoundsInnerPartsInner.md) |  |
**Round** | **int32** |  |

## Methods

### NewOutputGroupDetailRoundsInner

`func NewOutputGroupDetailRoundsInner(at int32, billedMicros NullableInt64, parts []OutputGroupDetailRoundsInnerPartsInner, round int32, ) *OutputGroupDetailRoundsInner`

NewOutputGroupDetailRoundsInner instantiates a new OutputGroupDetailRoundsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOutputGroupDetailRoundsInnerWithDefaults

`func NewOutputGroupDetailRoundsInnerWithDefaults() *OutputGroupDetailRoundsInner`

NewOutputGroupDetailRoundsInnerWithDefaults instantiates a new OutputGroupDetailRoundsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAt

`func (o *OutputGroupDetailRoundsInner) GetAt() int32`

GetAt returns the At field if non-nil, zero value otherwise.

### GetAtOk

`func (o *OutputGroupDetailRoundsInner) GetAtOk() (*int32, bool)`

GetAtOk returns a tuple with the At field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAt

`func (o *OutputGroupDetailRoundsInner) SetAt(v int32)`

SetAt sets At field to given value.


### GetBilledMicros

`func (o *OutputGroupDetailRoundsInner) GetBilledMicros() int64`

GetBilledMicros returns the BilledMicros field if non-nil, zero value otherwise.

### GetBilledMicrosOk

`func (o *OutputGroupDetailRoundsInner) GetBilledMicrosOk() (*int64, bool)`

GetBilledMicrosOk returns a tuple with the BilledMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBilledMicros

`func (o *OutputGroupDetailRoundsInner) SetBilledMicros(v int64)`

SetBilledMicros sets BilledMicros field to given value.


### SetBilledMicrosNil

`func (o *OutputGroupDetailRoundsInner) SetBilledMicrosNil(b bool)`

 SetBilledMicrosNil sets the value for BilledMicros to be an explicit nil

### UnsetBilledMicros
`func (o *OutputGroupDetailRoundsInner) UnsetBilledMicros()`

UnsetBilledMicros ensures that no value is present for BilledMicros, not even an explicit nil
### GetParts

`func (o *OutputGroupDetailRoundsInner) GetParts() []OutputGroupDetailRoundsInnerPartsInner`

GetParts returns the Parts field if non-nil, zero value otherwise.

### GetPartsOk

`func (o *OutputGroupDetailRoundsInner) GetPartsOk() (*[]OutputGroupDetailRoundsInnerPartsInner, bool)`

GetPartsOk returns a tuple with the Parts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParts

`func (o *OutputGroupDetailRoundsInner) SetParts(v []OutputGroupDetailRoundsInnerPartsInner)`

SetParts sets Parts field to given value.


### GetRound

`func (o *OutputGroupDetailRoundsInner) GetRound() int32`

GetRound returns the Round field if non-nil, zero value otherwise.

### GetRoundOk

`func (o *OutputGroupDetailRoundsInner) GetRoundOk() (*int32, bool)`

GetRoundOk returns a tuple with the Round field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRound

`func (o *OutputGroupDetailRoundsInner) SetRound(v int32)`

SetRound sets Round field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


