# ResolveIdlePeriod

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Action** | **string** |  |
**ConfirmDrop** | Pointer to **bool** |  | [optional] [default to false]
**IdlePeriodId** | **string** |  |
**MinSplitSegmentSec** | Pointer to **int32** |  | [optional]
**Preview** | Pointer to **bool** |  | [optional] [default to false]

## Methods

### NewResolveIdlePeriod

`func NewResolveIdlePeriod(action string, idlePeriodId string, ) *ResolveIdlePeriod`

NewResolveIdlePeriod instantiates a new ResolveIdlePeriod object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewResolveIdlePeriodWithDefaults

`func NewResolveIdlePeriodWithDefaults() *ResolveIdlePeriod`

NewResolveIdlePeriodWithDefaults instantiates a new ResolveIdlePeriod object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAction

`func (o *ResolveIdlePeriod) GetAction() string`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *ResolveIdlePeriod) GetActionOk() (*string, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *ResolveIdlePeriod) SetAction(v string)`

SetAction sets Action field to given value.


### GetConfirmDrop

`func (o *ResolveIdlePeriod) GetConfirmDrop() bool`

GetConfirmDrop returns the ConfirmDrop field if non-nil, zero value otherwise.

### GetConfirmDropOk

`func (o *ResolveIdlePeriod) GetConfirmDropOk() (*bool, bool)`

GetConfirmDropOk returns a tuple with the ConfirmDrop field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfirmDrop

`func (o *ResolveIdlePeriod) SetConfirmDrop(v bool)`

SetConfirmDrop sets ConfirmDrop field to given value.

### HasConfirmDrop

`func (o *ResolveIdlePeriod) HasConfirmDrop() bool`

HasConfirmDrop returns a boolean if a field has been set.

### GetIdlePeriodId

`func (o *ResolveIdlePeriod) GetIdlePeriodId() string`

GetIdlePeriodId returns the IdlePeriodId field if non-nil, zero value otherwise.

### GetIdlePeriodIdOk

`func (o *ResolveIdlePeriod) GetIdlePeriodIdOk() (*string, bool)`

GetIdlePeriodIdOk returns a tuple with the IdlePeriodId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdlePeriodId

`func (o *ResolveIdlePeriod) SetIdlePeriodId(v string)`

SetIdlePeriodId sets IdlePeriodId field to given value.


### GetMinSplitSegmentSec

`func (o *ResolveIdlePeriod) GetMinSplitSegmentSec() int32`

GetMinSplitSegmentSec returns the MinSplitSegmentSec field if non-nil, zero value otherwise.

### GetMinSplitSegmentSecOk

`func (o *ResolveIdlePeriod) GetMinSplitSegmentSecOk() (*int32, bool)`

GetMinSplitSegmentSecOk returns a tuple with the MinSplitSegmentSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinSplitSegmentSec

`func (o *ResolveIdlePeriod) SetMinSplitSegmentSec(v int32)`

SetMinSplitSegmentSec sets MinSplitSegmentSec field to given value.

### HasMinSplitSegmentSec

`func (o *ResolveIdlePeriod) HasMinSplitSegmentSec() bool`

HasMinSplitSegmentSec returns a boolean if a field has been set.

### GetPreview

`func (o *ResolveIdlePeriod) GetPreview() bool`

GetPreview returns the Preview field if non-nil, zero value otherwise.

### GetPreviewOk

`func (o *ResolveIdlePeriod) GetPreviewOk() (*bool, bool)`

GetPreviewOk returns a tuple with the Preview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreview

`func (o *ResolveIdlePeriod) SetPreview(v bool)`

SetPreview sets Preview field to given value.

### HasPreview

`func (o *ResolveIdlePeriod) HasPreview() bool`

HasPreview returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


