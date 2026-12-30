# ClientPortalUsageReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Activity** | [**[]ClientPortalUsageReportActivityInner**](ClientPortalUsageReportActivityInner.md) |  |
**AgentCharges** | [**NullableClientPortalUsageReportAgentCharges**](ClientPortalUsageReportAgentCharges.md) |  |
**AgentCosts** | [**[]ClientPortalUsageReportAgentCostsInner**](ClientPortalUsageReportAgentCostsInner.md) |  |
**AgentCurrency** | **string** | The currency of each agent run&#39;s charge (activity, cycles, agentCosts and agentCharges amounts). |
**Agents** | [**ClientPortalUsageReportAgents**](ClientPortalUsageReportAgents.md) |  |
**Bank** | [**NullableClientPortalUsageReportBank**](ClientPortalUsageReportBank.md) |  |
**Billing** | [**ClientPortalUsageReportBilling**](ClientPortalUsageReportBilling.md) |  |
**Currency** | **string** | The agreement&#39;s currency: the team&#39;s money and agent hours counted as time. |
**Cycles** | [**[]ClientPortalUsageReportCyclesInner**](ClientPortalUsageReportCyclesInner.md) |  |
**Days** | [**[]ClientPortalUsageReportDaysInner**](ClientPortalUsageReportDaysInner.md) |  |
**FirstWorkOn** | **NullableString** |  |
**Period** | [**ClientPortalUsageReportPeriod**](ClientPortalUsageReportPeriod.md) |  |
**Previous** | [**NullableClientPortalUsageReportPrevious**](ClientPortalUsageReportPrevious.md) |  |
**Projects** | [**[]ClientPortalUsageReportProjectsInner**](ClientPortalUsageReportProjectsInner.md) |  |
**Requests** | [**[]ClientPortalUsageReportRequestsInner**](ClientPortalUsageReportRequestsInner.md) |  |
**Retainer** | [**NullableClientPortalUsageReportRetainer**](ClientPortalUsageReportRetainer.md) |  |
**Team** | [**ClientPortalUsageReportTeam**](ClientPortalUsageReportTeam.md) |  |
**TotalMicros** | **int64** |  |

## Methods

### NewClientPortalUsageReport

`func NewClientPortalUsageReport(activity []ClientPortalUsageReportActivityInner, agentCharges NullableClientPortalUsageReportAgentCharges, agentCosts []ClientPortalUsageReportAgentCostsInner, agentCurrency string, agents ClientPortalUsageReportAgents, bank NullableClientPortalUsageReportBank, billing ClientPortalUsageReportBilling, currency string, cycles []ClientPortalUsageReportCyclesInner, days []ClientPortalUsageReportDaysInner, firstWorkOn NullableString, period ClientPortalUsageReportPeriod, previous NullableClientPortalUsageReportPrevious, projects []ClientPortalUsageReportProjectsInner, requests []ClientPortalUsageReportRequestsInner, retainer NullableClientPortalUsageReportRetainer, team ClientPortalUsageReportTeam, totalMicros int64, ) *ClientPortalUsageReport`

NewClientPortalUsageReport instantiates a new ClientPortalUsageReport object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClientPortalUsageReportWithDefaults

`func NewClientPortalUsageReportWithDefaults() *ClientPortalUsageReport`

NewClientPortalUsageReportWithDefaults instantiates a new ClientPortalUsageReport object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetActivity

`func (o *ClientPortalUsageReport) GetActivity() []ClientPortalUsageReportActivityInner`

GetActivity returns the Activity field if non-nil, zero value otherwise.

### GetActivityOk

`func (o *ClientPortalUsageReport) GetActivityOk() (*[]ClientPortalUsageReportActivityInner, bool)`

GetActivityOk returns a tuple with the Activity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActivity

`func (o *ClientPortalUsageReport) SetActivity(v []ClientPortalUsageReportActivityInner)`

SetActivity sets Activity field to given value.


### GetAgentCharges

`func (o *ClientPortalUsageReport) GetAgentCharges() ClientPortalUsageReportAgentCharges`

GetAgentCharges returns the AgentCharges field if non-nil, zero value otherwise.

### GetAgentChargesOk

`func (o *ClientPortalUsageReport) GetAgentChargesOk() (*ClientPortalUsageReportAgentCharges, bool)`

GetAgentChargesOk returns a tuple with the AgentCharges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentCharges

`func (o *ClientPortalUsageReport) SetAgentCharges(v ClientPortalUsageReportAgentCharges)`

SetAgentCharges sets AgentCharges field to given value.


### SetAgentChargesNil

`func (o *ClientPortalUsageReport) SetAgentChargesNil(b bool)`

 SetAgentChargesNil sets the value for AgentCharges to be an explicit nil

### UnsetAgentCharges
`func (o *ClientPortalUsageReport) UnsetAgentCharges()`

UnsetAgentCharges ensures that no value is present for AgentCharges, not even an explicit nil
### GetAgentCosts

`func (o *ClientPortalUsageReport) GetAgentCosts() []ClientPortalUsageReportAgentCostsInner`

GetAgentCosts returns the AgentCosts field if non-nil, zero value otherwise.

### GetAgentCostsOk

`func (o *ClientPortalUsageReport) GetAgentCostsOk() (*[]ClientPortalUsageReportAgentCostsInner, bool)`

GetAgentCostsOk returns a tuple with the AgentCosts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentCosts

`func (o *ClientPortalUsageReport) SetAgentCosts(v []ClientPortalUsageReportAgentCostsInner)`

SetAgentCosts sets AgentCosts field to given value.


### GetAgentCurrency

`func (o *ClientPortalUsageReport) GetAgentCurrency() string`

GetAgentCurrency returns the AgentCurrency field if non-nil, zero value otherwise.

### GetAgentCurrencyOk

`func (o *ClientPortalUsageReport) GetAgentCurrencyOk() (*string, bool)`

GetAgentCurrencyOk returns a tuple with the AgentCurrency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentCurrency

`func (o *ClientPortalUsageReport) SetAgentCurrency(v string)`

SetAgentCurrency sets AgentCurrency field to given value.


### GetAgents

`func (o *ClientPortalUsageReport) GetAgents() ClientPortalUsageReportAgents`

GetAgents returns the Agents field if non-nil, zero value otherwise.

### GetAgentsOk

`func (o *ClientPortalUsageReport) GetAgentsOk() (*ClientPortalUsageReportAgents, bool)`

GetAgentsOk returns a tuple with the Agents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgents

`func (o *ClientPortalUsageReport) SetAgents(v ClientPortalUsageReportAgents)`

SetAgents sets Agents field to given value.


### GetBank

`func (o *ClientPortalUsageReport) GetBank() ClientPortalUsageReportBank`

GetBank returns the Bank field if non-nil, zero value otherwise.

### GetBankOk

`func (o *ClientPortalUsageReport) GetBankOk() (*ClientPortalUsageReportBank, bool)`

GetBankOk returns a tuple with the Bank field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBank

`func (o *ClientPortalUsageReport) SetBank(v ClientPortalUsageReportBank)`

SetBank sets Bank field to given value.


### SetBankNil

`func (o *ClientPortalUsageReport) SetBankNil(b bool)`

 SetBankNil sets the value for Bank to be an explicit nil

### UnsetBank
`func (o *ClientPortalUsageReport) UnsetBank()`

UnsetBank ensures that no value is present for Bank, not even an explicit nil
### GetBilling

`func (o *ClientPortalUsageReport) GetBilling() ClientPortalUsageReportBilling`

GetBilling returns the Billing field if non-nil, zero value otherwise.

### GetBillingOk

`func (o *ClientPortalUsageReport) GetBillingOk() (*ClientPortalUsageReportBilling, bool)`

GetBillingOk returns a tuple with the Billing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBilling

`func (o *ClientPortalUsageReport) SetBilling(v ClientPortalUsageReportBilling)`

SetBilling sets Billing field to given value.


### GetCurrency

`func (o *ClientPortalUsageReport) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *ClientPortalUsageReport) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *ClientPortalUsageReport) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetCycles

`func (o *ClientPortalUsageReport) GetCycles() []ClientPortalUsageReportCyclesInner`

GetCycles returns the Cycles field if non-nil, zero value otherwise.

### GetCyclesOk

`func (o *ClientPortalUsageReport) GetCyclesOk() (*[]ClientPortalUsageReportCyclesInner, bool)`

GetCyclesOk returns a tuple with the Cycles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycles

`func (o *ClientPortalUsageReport) SetCycles(v []ClientPortalUsageReportCyclesInner)`

SetCycles sets Cycles field to given value.


### GetDays

`func (o *ClientPortalUsageReport) GetDays() []ClientPortalUsageReportDaysInner`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *ClientPortalUsageReport) GetDaysOk() (*[]ClientPortalUsageReportDaysInner, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *ClientPortalUsageReport) SetDays(v []ClientPortalUsageReportDaysInner)`

SetDays sets Days field to given value.


### GetFirstWorkOn

`func (o *ClientPortalUsageReport) GetFirstWorkOn() string`

GetFirstWorkOn returns the FirstWorkOn field if non-nil, zero value otherwise.

### GetFirstWorkOnOk

`func (o *ClientPortalUsageReport) GetFirstWorkOnOk() (*string, bool)`

GetFirstWorkOnOk returns a tuple with the FirstWorkOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstWorkOn

`func (o *ClientPortalUsageReport) SetFirstWorkOn(v string)`

SetFirstWorkOn sets FirstWorkOn field to given value.


### SetFirstWorkOnNil

`func (o *ClientPortalUsageReport) SetFirstWorkOnNil(b bool)`

 SetFirstWorkOnNil sets the value for FirstWorkOn to be an explicit nil

### UnsetFirstWorkOn
`func (o *ClientPortalUsageReport) UnsetFirstWorkOn()`

UnsetFirstWorkOn ensures that no value is present for FirstWorkOn, not even an explicit nil
### GetPeriod

`func (o *ClientPortalUsageReport) GetPeriod() ClientPortalUsageReportPeriod`

GetPeriod returns the Period field if non-nil, zero value otherwise.

### GetPeriodOk

`func (o *ClientPortalUsageReport) GetPeriodOk() (*ClientPortalUsageReportPeriod, bool)`

GetPeriodOk returns a tuple with the Period field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriod

`func (o *ClientPortalUsageReport) SetPeriod(v ClientPortalUsageReportPeriod)`

SetPeriod sets Period field to given value.


### GetPrevious

`func (o *ClientPortalUsageReport) GetPrevious() ClientPortalUsageReportPrevious`

GetPrevious returns the Previous field if non-nil, zero value otherwise.

### GetPreviousOk

`func (o *ClientPortalUsageReport) GetPreviousOk() (*ClientPortalUsageReportPrevious, bool)`

GetPreviousOk returns a tuple with the Previous field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrevious

`func (o *ClientPortalUsageReport) SetPrevious(v ClientPortalUsageReportPrevious)`

SetPrevious sets Previous field to given value.


### SetPreviousNil

`func (o *ClientPortalUsageReport) SetPreviousNil(b bool)`

 SetPreviousNil sets the value for Previous to be an explicit nil

### UnsetPrevious
`func (o *ClientPortalUsageReport) UnsetPrevious()`

UnsetPrevious ensures that no value is present for Previous, not even an explicit nil
### GetProjects

`func (o *ClientPortalUsageReport) GetProjects() []ClientPortalUsageReportProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ClientPortalUsageReport) GetProjectsOk() (*[]ClientPortalUsageReportProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ClientPortalUsageReport) SetProjects(v []ClientPortalUsageReportProjectsInner)`

SetProjects sets Projects field to given value.


### GetRequests

`func (o *ClientPortalUsageReport) GetRequests() []ClientPortalUsageReportRequestsInner`

GetRequests returns the Requests field if non-nil, zero value otherwise.

### GetRequestsOk

`func (o *ClientPortalUsageReport) GetRequestsOk() (*[]ClientPortalUsageReportRequestsInner, bool)`

GetRequestsOk returns a tuple with the Requests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequests

`func (o *ClientPortalUsageReport) SetRequests(v []ClientPortalUsageReportRequestsInner)`

SetRequests sets Requests field to given value.


### GetRetainer

`func (o *ClientPortalUsageReport) GetRetainer() ClientPortalUsageReportRetainer`

GetRetainer returns the Retainer field if non-nil, zero value otherwise.

### GetRetainerOk

`func (o *ClientPortalUsageReport) GetRetainerOk() (*ClientPortalUsageReportRetainer, bool)`

GetRetainerOk returns a tuple with the Retainer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetainer

`func (o *ClientPortalUsageReport) SetRetainer(v ClientPortalUsageReportRetainer)`

SetRetainer sets Retainer field to given value.


### SetRetainerNil

`func (o *ClientPortalUsageReport) SetRetainerNil(b bool)`

 SetRetainerNil sets the value for Retainer to be an explicit nil

### UnsetRetainer
`func (o *ClientPortalUsageReport) UnsetRetainer()`

UnsetRetainer ensures that no value is present for Retainer, not even an explicit nil
### GetTeam

`func (o *ClientPortalUsageReport) GetTeam() ClientPortalUsageReportTeam`

GetTeam returns the Team field if non-nil, zero value otherwise.

### GetTeamOk

`func (o *ClientPortalUsageReport) GetTeamOk() (*ClientPortalUsageReportTeam, bool)`

GetTeamOk returns a tuple with the Team field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeam

`func (o *ClientPortalUsageReport) SetTeam(v ClientPortalUsageReportTeam)`

SetTeam sets Team field to given value.


### GetTotalMicros

`func (o *ClientPortalUsageReport) GetTotalMicros() int64`

GetTotalMicros returns the TotalMicros field if non-nil, zero value otherwise.

### GetTotalMicrosOk

`func (o *ClientPortalUsageReport) GetTotalMicrosOk() (*int64, bool)`

GetTotalMicrosOk returns a tuple with the TotalMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalMicros

`func (o *ClientPortalUsageReport) SetTotalMicros(v int64)`

SetTotalMicros sets TotalMicros field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


