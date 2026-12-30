# LocalMirrorDetailResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Entries** | [**[]LocalMirrorDetailResponseEntriesInner**](LocalMirrorDetailResponseEntriesInner.md) |  |
**Mirror** | [**LocalMirrorDetailResponseMirror**](LocalMirrorDetailResponseMirror.md) |  |
**Steers** | [**[]LocalMirrorDetailResponseSteersInner**](LocalMirrorDetailResponseSteersInner.md) |  |

## Methods

### NewLocalMirrorDetailResponse

`func NewLocalMirrorDetailResponse(entries []LocalMirrorDetailResponseEntriesInner, mirror LocalMirrorDetailResponseMirror, steers []LocalMirrorDetailResponseSteersInner, ) *LocalMirrorDetailResponse`

NewLocalMirrorDetailResponse instantiates a new LocalMirrorDetailResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewLocalMirrorDetailResponseWithDefaults

`func NewLocalMirrorDetailResponseWithDefaults() *LocalMirrorDetailResponse`

NewLocalMirrorDetailResponseWithDefaults instantiates a new LocalMirrorDetailResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetEntries

`func (o *LocalMirrorDetailResponse) GetEntries() []LocalMirrorDetailResponseEntriesInner`

GetEntries returns the Entries field if non-nil, zero value otherwise.

### GetEntriesOk

`func (o *LocalMirrorDetailResponse) GetEntriesOk() (*[]LocalMirrorDetailResponseEntriesInner, bool)`

GetEntriesOk returns a tuple with the Entries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntries

`func (o *LocalMirrorDetailResponse) SetEntries(v []LocalMirrorDetailResponseEntriesInner)`

SetEntries sets Entries field to given value.


### GetMirror

`func (o *LocalMirrorDetailResponse) GetMirror() LocalMirrorDetailResponseMirror`

GetMirror returns the Mirror field if non-nil, zero value otherwise.

### GetMirrorOk

`func (o *LocalMirrorDetailResponse) GetMirrorOk() (*LocalMirrorDetailResponseMirror, bool)`

GetMirrorOk returns a tuple with the Mirror field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMirror

`func (o *LocalMirrorDetailResponse) SetMirror(v LocalMirrorDetailResponseMirror)`

SetMirror sets Mirror field to given value.


### GetSteers

`func (o *LocalMirrorDetailResponse) GetSteers() []LocalMirrorDetailResponseSteersInner`

GetSteers returns the Steers field if non-nil, zero value otherwise.

### GetSteersOk

`func (o *LocalMirrorDetailResponse) GetSteersOk() (*[]LocalMirrorDetailResponseSteersInner, bool)`

GetSteersOk returns a tuple with the Steers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteers

`func (o *LocalMirrorDetailResponse) SetSteers(v []LocalMirrorDetailResponseSteersInner)`

SetSteers sets Steers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


