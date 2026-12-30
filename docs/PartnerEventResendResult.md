# PartnerEventResendResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DurationMs** | **int32** |  |
**Error** | **NullableString** |  |
**Ok** | **bool** |  |
**StatusCode** | **NullableInt32** |  |

## Methods

### NewPartnerEventResendResult

`func NewPartnerEventResendResult(durationMs int32, error_ NullableString, ok bool, statusCode NullableInt32, ) *PartnerEventResendResult`

NewPartnerEventResendResult instantiates a new PartnerEventResendResult object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerEventResendResultWithDefaults

`func NewPartnerEventResendResultWithDefaults() *PartnerEventResendResult`

NewPartnerEventResendResultWithDefaults instantiates a new PartnerEventResendResult object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetDurationMs

`func (o *PartnerEventResendResult) GetDurationMs() int32`

GetDurationMs returns the DurationMs field if non-nil, zero value otherwise.

### GetDurationMsOk

`func (o *PartnerEventResendResult) GetDurationMsOk() (*int32, bool)`

GetDurationMsOk returns a tuple with the DurationMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMs

`func (o *PartnerEventResendResult) SetDurationMs(v int32)`

SetDurationMs sets DurationMs field to given value.


### GetError

`func (o *PartnerEventResendResult) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *PartnerEventResendResult) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *PartnerEventResendResult) SetError(v string)`

SetError sets Error field to given value.


### SetErrorNil

`func (o *PartnerEventResendResult) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *PartnerEventResendResult) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil
### GetOk

`func (o *PartnerEventResendResult) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *PartnerEventResendResult) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *PartnerEventResendResult) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetStatusCode

`func (o *PartnerEventResendResult) GetStatusCode() int32`

GetStatusCode returns the StatusCode field if non-nil, zero value otherwise.

### GetStatusCodeOk

`func (o *PartnerEventResendResult) GetStatusCodeOk() (*int32, bool)`

GetStatusCodeOk returns a tuple with the StatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusCode

`func (o *PartnerEventResendResult) SetStatusCode(v int32)`

SetStatusCode sets StatusCode field to given value.


### SetStatusCodeNil

`func (o *PartnerEventResendResult) SetStatusCodeNil(b bool)`

 SetStatusCodeNil sets the value for StatusCode to be an explicit nil

### UnsetStatusCode
`func (o *PartnerEventResendResult) UnsetStatusCode()`

UnsetStatusCode ensures that no value is present for StatusCode, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


