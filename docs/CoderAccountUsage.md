# CoderAccountUsage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CapturedAt** | **NullableString** |  |
**Credits** | Pointer to [**CoderAccountUsageCredits**](CoderAccountUsageCredits.md) |  | [optional]
**Error** | Pointer to [**CoderAccountUsageError**](CoderAccountUsageError.md) |  | [optional]
**LimitReached** | Pointer to **string** |  | [optional]
**Plan** | Pointer to **string** |  | [optional]
**Source** | Pointer to **string** |  | [optional]
**Windows** | [**[]CoderAccountUsageWindowsInner**](CoderAccountUsageWindowsInner.md) |  |

## Methods

### NewCoderAccountUsage

`func NewCoderAccountUsage(capturedAt NullableString, windows []CoderAccountUsageWindowsInner, ) *CoderAccountUsage`

NewCoderAccountUsage instantiates a new CoderAccountUsage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCoderAccountUsageWithDefaults

`func NewCoderAccountUsageWithDefaults() *CoderAccountUsage`

NewCoderAccountUsageWithDefaults instantiates a new CoderAccountUsage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCapturedAt

`func (o *CoderAccountUsage) GetCapturedAt() string`

GetCapturedAt returns the CapturedAt field if non-nil, zero value otherwise.

### GetCapturedAtOk

`func (o *CoderAccountUsage) GetCapturedAtOk() (*string, bool)`

GetCapturedAtOk returns a tuple with the CapturedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapturedAt

`func (o *CoderAccountUsage) SetCapturedAt(v string)`

SetCapturedAt sets CapturedAt field to given value.


### SetCapturedAtNil

`func (o *CoderAccountUsage) SetCapturedAtNil(b bool)`

 SetCapturedAtNil sets the value for CapturedAt to be an explicit nil

### UnsetCapturedAt
`func (o *CoderAccountUsage) UnsetCapturedAt()`

UnsetCapturedAt ensures that no value is present for CapturedAt, not even an explicit nil
### GetCredits

`func (o *CoderAccountUsage) GetCredits() CoderAccountUsageCredits`

GetCredits returns the Credits field if non-nil, zero value otherwise.

### GetCreditsOk

`func (o *CoderAccountUsage) GetCreditsOk() (*CoderAccountUsageCredits, bool)`

GetCreditsOk returns a tuple with the Credits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredits

`func (o *CoderAccountUsage) SetCredits(v CoderAccountUsageCredits)`

SetCredits sets Credits field to given value.

### HasCredits

`func (o *CoderAccountUsage) HasCredits() bool`

HasCredits returns a boolean if a field has been set.

### GetError

`func (o *CoderAccountUsage) GetError() CoderAccountUsageError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *CoderAccountUsage) GetErrorOk() (*CoderAccountUsageError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *CoderAccountUsage) SetError(v CoderAccountUsageError)`

SetError sets Error field to given value.

### HasError

`func (o *CoderAccountUsage) HasError() bool`

HasError returns a boolean if a field has been set.

### GetLimitReached

`func (o *CoderAccountUsage) GetLimitReached() string`

GetLimitReached returns the LimitReached field if non-nil, zero value otherwise.

### GetLimitReachedOk

`func (o *CoderAccountUsage) GetLimitReachedOk() (*string, bool)`

GetLimitReachedOk returns a tuple with the LimitReached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimitReached

`func (o *CoderAccountUsage) SetLimitReached(v string)`

SetLimitReached sets LimitReached field to given value.

### HasLimitReached

`func (o *CoderAccountUsage) HasLimitReached() bool`

HasLimitReached returns a boolean if a field has been set.

### GetPlan

`func (o *CoderAccountUsage) GetPlan() string`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *CoderAccountUsage) GetPlanOk() (*string, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *CoderAccountUsage) SetPlan(v string)`

SetPlan sets Plan field to given value.

### HasPlan

`func (o *CoderAccountUsage) HasPlan() bool`

HasPlan returns a boolean if a field has been set.

### GetSource

`func (o *CoderAccountUsage) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *CoderAccountUsage) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *CoderAccountUsage) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *CoderAccountUsage) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetWindows

`func (o *CoderAccountUsage) GetWindows() []CoderAccountUsageWindowsInner`

GetWindows returns the Windows field if non-nil, zero value otherwise.

### GetWindowsOk

`func (o *CoderAccountUsage) GetWindowsOk() (*[]CoderAccountUsageWindowsInner, bool)`

GetWindowsOk returns a tuple with the Windows field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindows

`func (o *CoderAccountUsage) SetWindows(v []CoderAccountUsageWindowsInner)`

SetWindows sets Windows field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


