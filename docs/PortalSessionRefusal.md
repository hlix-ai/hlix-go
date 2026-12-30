# PortalSessionRefusal

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** |  |
**Error** | **string** |  |
**RemovedAt** | Pointer to **string** | With access_removed: when the agency removed this person | [optional]

## Methods

### NewPortalSessionRefusal

`func NewPortalSessionRefusal(code string, error_ string, ) *PortalSessionRefusal`

NewPortalSessionRefusal instantiates a new PortalSessionRefusal object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPortalSessionRefusalWithDefaults

`func NewPortalSessionRefusalWithDefaults() *PortalSessionRefusal`

NewPortalSessionRefusalWithDefaults instantiates a new PortalSessionRefusal object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCode

`func (o *PortalSessionRefusal) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *PortalSessionRefusal) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *PortalSessionRefusal) SetCode(v string)`

SetCode sets Code field to given value.


### GetError

`func (o *PortalSessionRefusal) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *PortalSessionRefusal) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *PortalSessionRefusal) SetError(v string)`

SetError sets Error field to given value.


### GetRemovedAt

`func (o *PortalSessionRefusal) GetRemovedAt() string`

GetRemovedAt returns the RemovedAt field if non-nil, zero value otherwise.

### GetRemovedAtOk

`func (o *PortalSessionRefusal) GetRemovedAtOk() (*string, bool)`

GetRemovedAtOk returns a tuple with the RemovedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemovedAt

`func (o *PortalSessionRefusal) SetRemovedAt(v string)`

SetRemovedAt sets RemovedAt field to given value.

### HasRemovedAt

`func (o *PortalSessionRefusal) HasRemovedAt() bool`

HasRemovedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


