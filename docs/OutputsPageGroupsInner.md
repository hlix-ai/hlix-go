# OutputsPageGroupsInner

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
**SourceName** | **NullableString** |  |
**State** | **string** |  |
**Tiles** | [**[]OutputGroupDetailRoundsInnerPartsInner**](OutputGroupDetailRoundsInnerPartsInner.md) |  |
**Title** | **string** |  |

## Methods

### NewOutputsPageGroupsInner

`func NewOutputsPageGroupsInner(billedMicros NullableInt64, count int32, cycleId NullableString, firstAt int32, key string, kinds map[string]int32, lastAt int32, ref string, requestKind string, roundCount int32, sourceName NullableString, state string, tiles []OutputGroupDetailRoundsInnerPartsInner, title string, ) *OutputsPageGroupsInner`

NewOutputsPageGroupsInner instantiates a new OutputsPageGroupsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewOutputsPageGroupsInnerWithDefaults

`func NewOutputsPageGroupsInnerWithDefaults() *OutputsPageGroupsInner`

NewOutputsPageGroupsInnerWithDefaults instantiates a new OutputsPageGroupsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBilledMicros

`func (o *OutputsPageGroupsInner) GetBilledMicros() int64`

GetBilledMicros returns the BilledMicros field if non-nil, zero value otherwise.

### GetBilledMicrosOk

`func (o *OutputsPageGroupsInner) GetBilledMicrosOk() (*int64, bool)`

GetBilledMicrosOk returns a tuple with the BilledMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBilledMicros

`func (o *OutputsPageGroupsInner) SetBilledMicros(v int64)`

SetBilledMicros sets BilledMicros field to given value.


### SetBilledMicrosNil

`func (o *OutputsPageGroupsInner) SetBilledMicrosNil(b bool)`

 SetBilledMicrosNil sets the value for BilledMicros to be an explicit nil

### UnsetBilledMicros
`func (o *OutputsPageGroupsInner) UnsetBilledMicros()`

UnsetBilledMicros ensures that no value is present for BilledMicros, not even an explicit nil
### GetCount

`func (o *OutputsPageGroupsInner) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *OutputsPageGroupsInner) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *OutputsPageGroupsInner) SetCount(v int32)`

SetCount sets Count field to given value.


### GetCycleId

`func (o *OutputsPageGroupsInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *OutputsPageGroupsInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *OutputsPageGroupsInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *OutputsPageGroupsInner) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *OutputsPageGroupsInner) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetFirstAt

`func (o *OutputsPageGroupsInner) GetFirstAt() int32`

GetFirstAt returns the FirstAt field if non-nil, zero value otherwise.

### GetFirstAtOk

`func (o *OutputsPageGroupsInner) GetFirstAtOk() (*int32, bool)`

GetFirstAtOk returns a tuple with the FirstAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstAt

`func (o *OutputsPageGroupsInner) SetFirstAt(v int32)`

SetFirstAt sets FirstAt field to given value.


### GetKey

`func (o *OutputsPageGroupsInner) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *OutputsPageGroupsInner) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *OutputsPageGroupsInner) SetKey(v string)`

SetKey sets Key field to given value.


### GetKinds

`func (o *OutputsPageGroupsInner) GetKinds() map[string]int32`

GetKinds returns the Kinds field if non-nil, zero value otherwise.

### GetKindsOk

`func (o *OutputsPageGroupsInner) GetKindsOk() (*map[string]int32, bool)`

GetKindsOk returns a tuple with the Kinds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKinds

`func (o *OutputsPageGroupsInner) SetKinds(v map[string]int32)`

SetKinds sets Kinds field to given value.


### GetLastAt

`func (o *OutputsPageGroupsInner) GetLastAt() int32`

GetLastAt returns the LastAt field if non-nil, zero value otherwise.

### GetLastAtOk

`func (o *OutputsPageGroupsInner) GetLastAtOk() (*int32, bool)`

GetLastAtOk returns a tuple with the LastAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastAt

`func (o *OutputsPageGroupsInner) SetLastAt(v int32)`

SetLastAt sets LastAt field to given value.


### GetRef

`func (o *OutputsPageGroupsInner) GetRef() string`

GetRef returns the Ref field if non-nil, zero value otherwise.

### GetRefOk

`func (o *OutputsPageGroupsInner) GetRefOk() (*string, bool)`

GetRefOk returns a tuple with the Ref field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRef

`func (o *OutputsPageGroupsInner) SetRef(v string)`

SetRef sets Ref field to given value.


### GetRequestKind

`func (o *OutputsPageGroupsInner) GetRequestKind() string`

GetRequestKind returns the RequestKind field if non-nil, zero value otherwise.

### GetRequestKindOk

`func (o *OutputsPageGroupsInner) GetRequestKindOk() (*string, bool)`

GetRequestKindOk returns a tuple with the RequestKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestKind

`func (o *OutputsPageGroupsInner) SetRequestKind(v string)`

SetRequestKind sets RequestKind field to given value.


### GetRoundCount

`func (o *OutputsPageGroupsInner) GetRoundCount() int32`

GetRoundCount returns the RoundCount field if non-nil, zero value otherwise.

### GetRoundCountOk

`func (o *OutputsPageGroupsInner) GetRoundCountOk() (*int32, bool)`

GetRoundCountOk returns a tuple with the RoundCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoundCount

`func (o *OutputsPageGroupsInner) SetRoundCount(v int32)`

SetRoundCount sets RoundCount field to given value.


### GetSourceName

`func (o *OutputsPageGroupsInner) GetSourceName() string`

GetSourceName returns the SourceName field if non-nil, zero value otherwise.

### GetSourceNameOk

`func (o *OutputsPageGroupsInner) GetSourceNameOk() (*string, bool)`

GetSourceNameOk returns a tuple with the SourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceName

`func (o *OutputsPageGroupsInner) SetSourceName(v string)`

SetSourceName sets SourceName field to given value.


### SetSourceNameNil

`func (o *OutputsPageGroupsInner) SetSourceNameNil(b bool)`

 SetSourceNameNil sets the value for SourceName to be an explicit nil

### UnsetSourceName
`func (o *OutputsPageGroupsInner) UnsetSourceName()`

UnsetSourceName ensures that no value is present for SourceName, not even an explicit nil
### GetState

`func (o *OutputsPageGroupsInner) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *OutputsPageGroupsInner) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *OutputsPageGroupsInner) SetState(v string)`

SetState sets State field to given value.


### GetTiles

`func (o *OutputsPageGroupsInner) GetTiles() []OutputGroupDetailRoundsInnerPartsInner`

GetTiles returns the Tiles field if non-nil, zero value otherwise.

### GetTilesOk

`func (o *OutputsPageGroupsInner) GetTilesOk() (*[]OutputGroupDetailRoundsInnerPartsInner, bool)`

GetTilesOk returns a tuple with the Tiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTiles

`func (o *OutputsPageGroupsInner) SetTiles(v []OutputGroupDetailRoundsInnerPartsInner)`

SetTiles sets Tiles field to given value.


### GetTitle

`func (o *OutputsPageGroupsInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *OutputsPageGroupsInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *OutputsPageGroupsInner) SetTitle(v string)`

SetTitle sets Title field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


