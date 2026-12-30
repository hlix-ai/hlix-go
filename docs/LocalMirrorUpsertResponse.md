# LocalMirrorUpsertResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Deleted** | **bool** |  |
**Mirror** | [**NullableLocalMirrorUpsertResponseMirror**](LocalMirrorUpsertResponseMirror.md) |  |

## Methods

### NewLocalMirrorUpsertResponse

`func NewLocalMirrorUpsertResponse(deleted bool, mirror NullableLocalMirrorUpsertResponseMirror, ) *LocalMirrorUpsertResponse`

NewLocalMirrorUpsertResponse instantiates a new LocalMirrorUpsertResponse object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewLocalMirrorUpsertResponseWithDefaults

`func NewLocalMirrorUpsertResponseWithDefaults() *LocalMirrorUpsertResponse`

NewLocalMirrorUpsertResponseWithDefaults instantiates a new LocalMirrorUpsertResponse object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDeleted

`func (o *LocalMirrorUpsertResponse) GetDeleted() bool`

GetDeleted returns the Deleted field if non-nil, zero value otherwise.

### GetDeletedOk

`func (o *LocalMirrorUpsertResponse) GetDeletedOk() (*bool, bool)`

GetDeletedOk returns a tuple with the Deleted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleted

`func (o *LocalMirrorUpsertResponse) SetDeleted(v bool)`

SetDeleted sets Deleted field to given value.


### GetMirror

`func (o *LocalMirrorUpsertResponse) GetMirror() LocalMirrorUpsertResponseMirror`

GetMirror returns the Mirror field if non-nil, zero value otherwise.

### GetMirrorOk

`func (o *LocalMirrorUpsertResponse) GetMirrorOk() (*LocalMirrorUpsertResponseMirror, bool)`

GetMirrorOk returns a tuple with the Mirror field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMirror

`func (o *LocalMirrorUpsertResponse) SetMirror(v LocalMirrorUpsertResponseMirror)`

SetMirror sets Mirror field to given value.


### SetMirrorNil

`func (o *LocalMirrorUpsertResponse) SetMirrorNil(b bool)`

 SetMirrorNil sets the value for Mirror to be an explicit nil

### UnsetMirror
`func (o *LocalMirrorUpsertResponse) UnsetMirror()`

UnsetMirror ensures that no value is present for Mirror, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


