# ToolCallMediaCost

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BilledMicros** | **NullableInt64** | What the workspace was charged for the made media, in H$ micros (nothing for a call that failed or ran on the workspace&#39;s own key); null while pending, never 0 for an unknown price. |
**Model** | **NullableString** | The model that made the result. |
**Status** | **string** | &#x60;final&#x60; once every call behind this one is settled; &#x60;pending&#x60; while one is still running or waits for its price, when no amount is stated. |

## Methods

### NewToolCallMediaCost

`func NewToolCallMediaCost(billedMicros NullableInt64, model NullableString, status string, ) *ToolCallMediaCost`

NewToolCallMediaCost instantiates a new ToolCallMediaCost object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewToolCallMediaCostWithDefaults

`func NewToolCallMediaCostWithDefaults() *ToolCallMediaCost`

NewToolCallMediaCostWithDefaults instantiates a new ToolCallMediaCost object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetBilledMicros

`func (o *ToolCallMediaCost) GetBilledMicros() int64`

GetBilledMicros returns the BilledMicros field if non-nil, zero value otherwise.

### GetBilledMicrosOk

`func (o *ToolCallMediaCost) GetBilledMicrosOk() (*int64, bool)`

GetBilledMicrosOk returns a tuple with the BilledMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBilledMicros

`func (o *ToolCallMediaCost) SetBilledMicros(v int64)`

SetBilledMicros sets BilledMicros field to given value.


### SetBilledMicrosNil

`func (o *ToolCallMediaCost) SetBilledMicrosNil(b bool)`

 SetBilledMicrosNil sets the value for BilledMicros to be an explicit nil

### UnsetBilledMicros
`func (o *ToolCallMediaCost) UnsetBilledMicros()`

UnsetBilledMicros ensures that no value is present for BilledMicros, not even an explicit nil
### GetModel

`func (o *ToolCallMediaCost) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *ToolCallMediaCost) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *ToolCallMediaCost) SetModel(v string)`

SetModel sets Model field to given value.


### SetModelNil

`func (o *ToolCallMediaCost) SetModelNil(b bool)`

 SetModelNil sets the value for Model to be an explicit nil

### UnsetModel
`func (o *ToolCallMediaCost) UnsetModel()`

UnsetModel ensures that no value is present for Model, not even an explicit nil
### GetStatus

`func (o *ToolCallMediaCost) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ToolCallMediaCost) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ToolCallMediaCost) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


