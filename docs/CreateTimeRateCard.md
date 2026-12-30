# CreateTimeRateCard

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BillRateMicros** | Pointer to **int64** |  | [optional] [default to 0]
**CostRateMicros** | Pointer to **int64** |  | [optional] [default to 0]
**Currency** | Pointer to **string** |  | [optional] [default to "USD"]
**EffectiveFromMs** | Pointer to **int32** |  | [optional] [default to 0]
**ProjectId** | Pointer to **NullableString** |  | [optional]
**Scope** | **string** |  |
**UserId** | Pointer to **NullableString** |  | [optional]

## Methods

### NewCreateTimeRateCard

`func NewCreateTimeRateCard(scope string, ) *CreateTimeRateCard`

NewCreateTimeRateCard instantiates a new CreateTimeRateCard object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewCreateTimeRateCardWithDefaults

`func NewCreateTimeRateCardWithDefaults() *CreateTimeRateCard`

NewCreateTimeRateCardWithDefaults instantiates a new CreateTimeRateCard object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBillRateMicros

`func (o *CreateTimeRateCard) GetBillRateMicros() int64`

GetBillRateMicros returns the BillRateMicros field if non-nil, zero value otherwise.

### GetBillRateMicrosOk

`func (o *CreateTimeRateCard) GetBillRateMicrosOk() (*int64, bool)`

GetBillRateMicrosOk returns a tuple with the BillRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillRateMicros

`func (o *CreateTimeRateCard) SetBillRateMicros(v int64)`

SetBillRateMicros sets BillRateMicros field to given value.

### HasBillRateMicros

`func (o *CreateTimeRateCard) HasBillRateMicros() bool`

HasBillRateMicros returns a boolean if a field has been set.

### GetCostRateMicros

`func (o *CreateTimeRateCard) GetCostRateMicros() int64`

GetCostRateMicros returns the CostRateMicros field if non-nil, zero value otherwise.

### GetCostRateMicrosOk

`func (o *CreateTimeRateCard) GetCostRateMicrosOk() (*int64, bool)`

GetCostRateMicrosOk returns a tuple with the CostRateMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostRateMicros

`func (o *CreateTimeRateCard) SetCostRateMicros(v int64)`

SetCostRateMicros sets CostRateMicros field to given value.

### HasCostRateMicros

`func (o *CreateTimeRateCard) HasCostRateMicros() bool`

HasCostRateMicros returns a boolean if a field has been set.

### GetCurrency

`func (o *CreateTimeRateCard) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *CreateTimeRateCard) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *CreateTimeRateCard) SetCurrency(v string)`

SetCurrency sets Currency field to given value.

### HasCurrency

`func (o *CreateTimeRateCard) HasCurrency() bool`

HasCurrency returns a boolean if a field has been set.

### GetEffectiveFromMs

`func (o *CreateTimeRateCard) GetEffectiveFromMs() int32`

GetEffectiveFromMs returns the EffectiveFromMs field if non-nil, zero value otherwise.

### GetEffectiveFromMsOk

`func (o *CreateTimeRateCard) GetEffectiveFromMsOk() (*int32, bool)`

GetEffectiveFromMsOk returns a tuple with the EffectiveFromMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveFromMs

`func (o *CreateTimeRateCard) SetEffectiveFromMs(v int32)`

SetEffectiveFromMs sets EffectiveFromMs field to given value.

### HasEffectiveFromMs

`func (o *CreateTimeRateCard) HasEffectiveFromMs() bool`

HasEffectiveFromMs returns a boolean if a field has been set.

### GetProjectId

`func (o *CreateTimeRateCard) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *CreateTimeRateCard) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *CreateTimeRateCard) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *CreateTimeRateCard) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### SetProjectIdNil

`func (o *CreateTimeRateCard) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *CreateTimeRateCard) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetScope

`func (o *CreateTimeRateCard) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *CreateTimeRateCard) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *CreateTimeRateCard) SetScope(v string)`

SetScope sets Scope field to given value.


### GetUserId

`func (o *CreateTimeRateCard) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *CreateTimeRateCard) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *CreateTimeRateCard) SetUserId(v string)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *CreateTimeRateCard) HasUserId() bool`

HasUserId returns a boolean if a field has been set.

### SetUserIdNil

`func (o *CreateTimeRateCard) SetUserIdNil(b bool)`

 SetUserIdNil sets the value for UserId to be an explicit nil

### UnsetUserId
`func (o *CreateTimeRateCard) UnsetUserId()`

UnsetUserId ensures that no value is present for UserId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


