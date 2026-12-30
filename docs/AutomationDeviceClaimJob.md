# AutomationDeviceClaimJob

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentId** | **string** |  |
**ExpiresAt** | **time.Time** |  |
**Id** | **string** |  |
**Lease** | **string** |  |
**LeaseUntil** | **time.Time** |  |
**Prompt** | **string** |  |

## Methods

### NewAutomationDeviceClaimJob

`func NewAutomationDeviceClaimJob(agentId string, expiresAt time.Time, id string, lease string, leaseUntil time.Time, prompt string, ) *AutomationDeviceClaimJob`

NewAutomationDeviceClaimJob instantiates a new AutomationDeviceClaimJob object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewAutomationDeviceClaimJobWithDefaults

`func NewAutomationDeviceClaimJobWithDefaults() *AutomationDeviceClaimJob`

NewAutomationDeviceClaimJobWithDefaults instantiates a new AutomationDeviceClaimJob object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAgentId

`func (o *AutomationDeviceClaimJob) GetAgentId() string`

GetAgentId returns the AgentId field if non-nil, zero value otherwise.

### GetAgentIdOk

`func (o *AutomationDeviceClaimJob) GetAgentIdOk() (*string, bool)`

GetAgentIdOk returns a tuple with the AgentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentId

`func (o *AutomationDeviceClaimJob) SetAgentId(v string)`

SetAgentId sets AgentId field to given value.


### GetExpiresAt

`func (o *AutomationDeviceClaimJob) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *AutomationDeviceClaimJob) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *AutomationDeviceClaimJob) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.


### GetId

`func (o *AutomationDeviceClaimJob) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AutomationDeviceClaimJob) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AutomationDeviceClaimJob) SetId(v string)`

SetId sets Id field to given value.


### GetLease

`func (o *AutomationDeviceClaimJob) GetLease() string`

GetLease returns the Lease field if non-nil, zero value otherwise.

### GetLeaseOk

`func (o *AutomationDeviceClaimJob) GetLeaseOk() (*string, bool)`

GetLeaseOk returns a tuple with the Lease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLease

`func (o *AutomationDeviceClaimJob) SetLease(v string)`

SetLease sets Lease field to given value.


### GetLeaseUntil

`func (o *AutomationDeviceClaimJob) GetLeaseUntil() time.Time`

GetLeaseUntil returns the LeaseUntil field if non-nil, zero value otherwise.

### GetLeaseUntilOk

`func (o *AutomationDeviceClaimJob) GetLeaseUntilOk() (*time.Time, bool)`

GetLeaseUntilOk returns a tuple with the LeaseUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeaseUntil

`func (o *AutomationDeviceClaimJob) SetLeaseUntil(v time.Time)`

SetLeaseUntil sets LeaseUntil field to given value.


### GetPrompt

`func (o *AutomationDeviceClaimJob) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *AutomationDeviceClaimJob) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *AutomationDeviceClaimJob) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


