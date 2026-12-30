# PosthogConnectedConnection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthorizationId** | Pointer to **string** |  | [optional]
**ConnectionId** | **string** |  |
**PosthogProjectId** | **string** |  |
**PosthogProjectName** | Pointer to **string** |  | [optional]
**Region** | **string** |  |
**WebhookUrl** | **string** |  |

## Methods

### NewPosthogConnectedConnection

`func NewPosthogConnectedConnection(connectionId string, posthogProjectId string, region string, webhookUrl string, ) *PosthogConnectedConnection`

NewPosthogConnectedConnection instantiates a new PosthogConnectedConnection object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPosthogConnectedConnectionWithDefaults

`func NewPosthogConnectedConnectionWithDefaults() *PosthogConnectedConnection`

NewPosthogConnectedConnectionWithDefaults instantiates a new PosthogConnectedConnection object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAuthorizationId

`func (o *PosthogConnectedConnection) GetAuthorizationId() string`

GetAuthorizationId returns the AuthorizationId field if non-nil, zero value otherwise.

### GetAuthorizationIdOk

`func (o *PosthogConnectedConnection) GetAuthorizationIdOk() (*string, bool)`

GetAuthorizationIdOk returns a tuple with the AuthorizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorizationId

`func (o *PosthogConnectedConnection) SetAuthorizationId(v string)`

SetAuthorizationId sets AuthorizationId field to given value.

### HasAuthorizationId

`func (o *PosthogConnectedConnection) HasAuthorizationId() bool`

HasAuthorizationId returns a boolean if a field has been set.

### GetConnectionId

`func (o *PosthogConnectedConnection) GetConnectionId() string`

GetConnectionId returns the ConnectionId field if non-nil, zero value otherwise.

### GetConnectionIdOk

`func (o *PosthogConnectedConnection) GetConnectionIdOk() (*string, bool)`

GetConnectionIdOk returns a tuple with the ConnectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionId

`func (o *PosthogConnectedConnection) SetConnectionId(v string)`

SetConnectionId sets ConnectionId field to given value.


### GetPosthogProjectId

`func (o *PosthogConnectedConnection) GetPosthogProjectId() string`

GetPosthogProjectId returns the PosthogProjectId field if non-nil, zero value otherwise.

### GetPosthogProjectIdOk

`func (o *PosthogConnectedConnection) GetPosthogProjectIdOk() (*string, bool)`

GetPosthogProjectIdOk returns a tuple with the PosthogProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosthogProjectId

`func (o *PosthogConnectedConnection) SetPosthogProjectId(v string)`

SetPosthogProjectId sets PosthogProjectId field to given value.


### GetPosthogProjectName

`func (o *PosthogConnectedConnection) GetPosthogProjectName() string`

GetPosthogProjectName returns the PosthogProjectName field if non-nil, zero value otherwise.

### GetPosthogProjectNameOk

`func (o *PosthogConnectedConnection) GetPosthogProjectNameOk() (*string, bool)`

GetPosthogProjectNameOk returns a tuple with the PosthogProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosthogProjectName

`func (o *PosthogConnectedConnection) SetPosthogProjectName(v string)`

SetPosthogProjectName sets PosthogProjectName field to given value.

### HasPosthogProjectName

`func (o *PosthogConnectedConnection) HasPosthogProjectName() bool`

HasPosthogProjectName returns a boolean if a field has been set.

### GetRegion

`func (o *PosthogConnectedConnection) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *PosthogConnectedConnection) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *PosthogConnectedConnection) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetWebhookUrl

`func (o *PosthogConnectedConnection) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *PosthogConnectedConnection) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *PosthogConnectedConnection) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


