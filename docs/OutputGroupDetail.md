# OutputGroupDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BilledMicros** | **NullableInt64** | What the request&#39;s media calls were billed, in micros. |
**Count** | **int32** |  |
**CycleId** | **NullableString** |  |
**FirstAt** | **int32** |  |
**Key** | **string** | &#x60;&lt;request kind&gt;:&lt;ref&gt;&#x60;, the segment of the detail route. |
**Kinds** | **map[string]int32** |  |
**LastAt** | **int32** |  |
**Ref** | **string** |  |
**RequestKind** | **string** |  |
**RoundCount** | **int32** | Versions of a tool request, deliveries of a service request. |
**Rounds** | [**[]OutputGroupDetailRoundsInner**](OutputGroupDetailRoundsInner.md) |  |
**SourceName** | **NullableString** |  |
**State** | **string** |  |
**Title** | **string** |  |

## Methods

### NewOutputGroupDetail

`func NewOutputGroupDetail(billedMicros NullableInt64, count int32, cycleId NullableString, firstAt int32, key string, kinds map[string]int32, lastAt int32, ref string, requestKind string, roundCount int32, rounds []OutputGroupDetailRoundsInner, sourceName NullableString, state string, title string, ) *OutputGroupDetail`

NewOutputGroupDetail instantiates a new OutputGroupDetail object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOutputGroupDetailWithDefaults

`func NewOutputGroupDetailWithDefaults() *OutputGroupDetail`

NewOutputGroupDetailWithDefaults instantiates a new OutputGroupDetail object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBilledMicros

`func (o *OutputGroupDetail) GetBilledMicros() int64`

GetBilledMicros returns the BilledMicros field if non-nil, zero value otherwise.

### GetBilledMicrosOk

`func (o *OutputGroupDetail) GetBilledMicrosOk() (*int64, bool)`

GetBilledMicrosOk returns a tuple with the BilledMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBilledMicros

`func (o *OutputGroupDetail) SetBilledMicros(v int64)`

SetBilledMicros sets BilledMicros field to given value.


### SetBilledMicrosNil

`func (o *OutputGroupDetail) SetBilledMicrosNil(b bool)`

 SetBilledMicrosNil sets the value for BilledMicros to be an explicit nil

### UnsetBilledMicros
`func (o *OutputGroupDetail) UnsetBilledMicros()`

UnsetBilledMicros ensures that no value is present for BilledMicros, not even an explicit nil
### GetCount

`func (o *OutputGroupDetail) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *OutputGroupDetail) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *OutputGroupDetail) SetCount(v int32)`

SetCount sets Count field to given value.


### GetCycleId

`func (o *OutputGroupDetail) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *OutputGroupDetail) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *OutputGroupDetail) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *OutputGroupDetail) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *OutputGroupDetail) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetFirstAt

`func (o *OutputGroupDetail) GetFirstAt() int32`

GetFirstAt returns the FirstAt field if non-nil, zero value otherwise.

### GetFirstAtOk

`func (o *OutputGroupDetail) GetFirstAtOk() (*int32, bool)`

GetFirstAtOk returns a tuple with the FirstAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstAt

`func (o *OutputGroupDetail) SetFirstAt(v int32)`

SetFirstAt sets FirstAt field to given value.


### GetKey

`func (o *OutputGroupDetail) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *OutputGroupDetail) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *OutputGroupDetail) SetKey(v string)`

SetKey sets Key field to given value.


### GetKinds

`func (o *OutputGroupDetail) GetKinds() map[string]int32`

GetKinds returns the Kinds field if non-nil, zero value otherwise.

### GetKindsOk

`func (o *OutputGroupDetail) GetKindsOk() (*map[string]int32, bool)`

GetKindsOk returns a tuple with the Kinds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKinds

`func (o *OutputGroupDetail) SetKinds(v map[string]int32)`

SetKinds sets Kinds field to given value.


### GetLastAt

`func (o *OutputGroupDetail) GetLastAt() int32`

GetLastAt returns the LastAt field if non-nil, zero value otherwise.

### GetLastAtOk

`func (o *OutputGroupDetail) GetLastAtOk() (*int32, bool)`

GetLastAtOk returns a tuple with the LastAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastAt

`func (o *OutputGroupDetail) SetLastAt(v int32)`

SetLastAt sets LastAt field to given value.


### GetRef

`func (o *OutputGroupDetail) GetRef() string`

GetRef returns the Ref field if non-nil, zero value otherwise.

### GetRefOk

`func (o *OutputGroupDetail) GetRefOk() (*string, bool)`

GetRefOk returns a tuple with the Ref field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRef

`func (o *OutputGroupDetail) SetRef(v string)`

SetRef sets Ref field to given value.


### GetRequestKind

`func (o *OutputGroupDetail) GetRequestKind() string`

GetRequestKind returns the RequestKind field if non-nil, zero value otherwise.

### GetRequestKindOk

`func (o *OutputGroupDetail) GetRequestKindOk() (*string, bool)`

GetRequestKindOk returns a tuple with the RequestKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestKind

`func (o *OutputGroupDetail) SetRequestKind(v string)`

SetRequestKind sets RequestKind field to given value.


### GetRoundCount

`func (o *OutputGroupDetail) GetRoundCount() int32`

GetRoundCount returns the RoundCount field if non-nil, zero value otherwise.

### GetRoundCountOk

`func (o *OutputGroupDetail) GetRoundCountOk() (*int32, bool)`

GetRoundCountOk returns a tuple with the RoundCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundCount

`func (o *OutputGroupDetail) SetRoundCount(v int32)`

SetRoundCount sets RoundCount field to given value.


### GetRounds

`func (o *OutputGroupDetail) GetRounds() []OutputGroupDetailRoundsInner`

GetRounds returns the Rounds field if non-nil, zero value otherwise.

### GetRoundsOk

`func (o *OutputGroupDetail) GetRoundsOk() (*[]OutputGroupDetailRoundsInner, bool)`

GetRoundsOk returns a tuple with the Rounds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRounds

`func (o *OutputGroupDetail) SetRounds(v []OutputGroupDetailRoundsInner)`

SetRounds sets Rounds field to given value.


### GetSourceName

`func (o *OutputGroupDetail) GetSourceName() string`

GetSourceName returns the SourceName field if non-nil, zero value otherwise.

### GetSourceNameOk

`func (o *OutputGroupDetail) GetSourceNameOk() (*string, bool)`

GetSourceNameOk returns a tuple with the SourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceName

`func (o *OutputGroupDetail) SetSourceName(v string)`

SetSourceName sets SourceName field to given value.


### SetSourceNameNil

`func (o *OutputGroupDetail) SetSourceNameNil(b bool)`

 SetSourceNameNil sets the value for SourceName to be an explicit nil

### UnsetSourceName
`func (o *OutputGroupDetail) UnsetSourceName()`

UnsetSourceName ensures that no value is present for SourceName, not even an explicit nil
### GetState

`func (o *OutputGroupDetail) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *OutputGroupDetail) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *OutputGroupDetail) SetState(v string)`

SetState sets State field to given value.


### GetTitle

`func (o *OutputGroupDetail) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *OutputGroupDetail) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *OutputGroupDetail) SetTitle(v string)`

SetTitle sets Title field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


