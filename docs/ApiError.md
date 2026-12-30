# ApiError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | The stable reason of the refusal, for a program to act on; the &#x60;error&#x60; sentence beside it may change. A refusal with a reason of its own sends that (named on the operation that sends it, e.g. &#x60;crm_unknown_stage&#x60;); any other sends the code of its HTTP status: &#x60;bad_request&#x60; (400), &#x60;unauthorized&#x60; (401), &#x60;payment_required&#x60; (402), &#x60;forbidden&#x60; (403), &#x60;not_found&#x60; (404), &#x60;method_not_allowed&#x60; (405), &#x60;request_timeout&#x60; (408), &#x60;conflict&#x60; (409), &#x60;gone&#x60; (410), &#x60;precondition_failed&#x60; (412), &#x60;too_large&#x60; (413), &#x60;unsupported_media_type&#x60; (415), &#x60;unprocessable&#x60; (422), &#x60;locked&#x60; (423), &#x60;failed_dependency&#x60; (424), &#x60;precondition_required&#x60; (428), &#x60;rate_limited&#x60; (429), &#x60;internal_error&#x60; (500), &#x60;not_implemented&#x60; (501), &#x60;upstream_failed&#x60; (502), &#x60;unavailable&#x60; (503), &#x60;upstream_timeout&#x60; (504); an unlisted status sends &#x60;http_&lt;status&gt;&#x60;. |
**Error** | **string** |  |

## Methods

### NewApiError

`func NewApiError(code string, error_ string, ) *ApiError`

NewApiError instantiates a new ApiError object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewApiErrorWithDefaults

`func NewApiErrorWithDefaults() *ApiError`

NewApiErrorWithDefaults instantiates a new ApiError object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCode

`func (o *ApiError) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ApiError) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ApiError) SetCode(v string)`

SetCode sets Code field to given value.


### GetError

`func (o *ApiError) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ApiError) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ApiError) SetError(v string)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


