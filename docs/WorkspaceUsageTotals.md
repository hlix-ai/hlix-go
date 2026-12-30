# WorkspaceUsageTotals

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CostMicros** | **int64** | The price in micros of the usage (cost plus markup). It is what the workspace is charged and what the meter is sent, in micros of Hlix Dollars (H$ 1 &#x3D; US$ 1). Requests on the workspace&#39;s own key or login are in no total. A request with no price yet adds nothing: totals.unpricedRuns counts them. |
**IncompleteUsageRuns** | **float32** |  |
**Runs** | **float32** |  |
**TokensIn** | **float32** |  |
**TokensOut** | **float32** |  |
**UnpricedRuns** | **int32** | Model requests in the window that have no price yet (still running, or their cost is not reported yet). They are in no amount. |

## Methods

### NewWorkspaceUsageTotals

`func NewWorkspaceUsageTotals(costMicros int64, incompleteUsageRuns float32, runs float32, tokensIn float32, tokensOut float32, unpricedRuns int32, ) *WorkspaceUsageTotals`

NewWorkspaceUsageTotals instantiates a new WorkspaceUsageTotals object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewWorkspaceUsageTotalsWithDefaults

`func NewWorkspaceUsageTotalsWithDefaults() *WorkspaceUsageTotals`

NewWorkspaceUsageTotalsWithDefaults instantiates a new WorkspaceUsageTotals object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCostMicros

`func (o *WorkspaceUsageTotals) GetCostMicros() int64`

GetCostMicros returns the CostMicros field if non-nil, zero value otherwise.

### GetCostMicrosOk

`func (o *WorkspaceUsageTotals) GetCostMicrosOk() (*int64, bool)`

GetCostMicrosOk returns a tuple with the CostMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostMicros

`func (o *WorkspaceUsageTotals) SetCostMicros(v int64)`

SetCostMicros sets CostMicros field to given value.


### GetIncompleteUsageRuns

`func (o *WorkspaceUsageTotals) GetIncompleteUsageRuns() float32`

GetIncompleteUsageRuns returns the IncompleteUsageRuns field if non-nil, zero value otherwise.

### GetIncompleteUsageRunsOk

`func (o *WorkspaceUsageTotals) GetIncompleteUsageRunsOk() (*float32, bool)`

GetIncompleteUsageRunsOk returns a tuple with the IncompleteUsageRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncompleteUsageRuns

`func (o *WorkspaceUsageTotals) SetIncompleteUsageRuns(v float32)`

SetIncompleteUsageRuns sets IncompleteUsageRuns field to given value.


### GetRuns

`func (o *WorkspaceUsageTotals) GetRuns() float32`

GetRuns returns the Runs field if non-nil, zero value otherwise.

### GetRunsOk

`func (o *WorkspaceUsageTotals) GetRunsOk() (*float32, bool)`

GetRunsOk returns a tuple with the Runs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuns

`func (o *WorkspaceUsageTotals) SetRuns(v float32)`

SetRuns sets Runs field to given value.


### GetTokensIn

`func (o *WorkspaceUsageTotals) GetTokensIn() float32`

GetTokensIn returns the TokensIn field if non-nil, zero value otherwise.

### GetTokensInOk

`func (o *WorkspaceUsageTotals) GetTokensInOk() (*float32, bool)`

GetTokensInOk returns a tuple with the TokensIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokensIn

`func (o *WorkspaceUsageTotals) SetTokensIn(v float32)`

SetTokensIn sets TokensIn field to given value.


### GetTokensOut

`func (o *WorkspaceUsageTotals) GetTokensOut() float32`

GetTokensOut returns the TokensOut field if non-nil, zero value otherwise.

### GetTokensOutOk

`func (o *WorkspaceUsageTotals) GetTokensOutOk() (*float32, bool)`

GetTokensOutOk returns a tuple with the TokensOut field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokensOut

`func (o *WorkspaceUsageTotals) SetTokensOut(v float32)`

SetTokensOut sets TokensOut field to given value.


### GetUnpricedRuns

`func (o *WorkspaceUsageTotals) GetUnpricedRuns() int32`

GetUnpricedRuns returns the UnpricedRuns field if non-nil, zero value otherwise.

### GetUnpricedRunsOk

`func (o *WorkspaceUsageTotals) GetUnpricedRunsOk() (*int32, bool)`

GetUnpricedRunsOk returns a tuple with the UnpricedRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnpricedRuns

`func (o *WorkspaceUsageTotals) SetUnpricedRuns(v int32)`

SetUnpricedRuns sets UnpricedRuns field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


