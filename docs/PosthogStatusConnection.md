# PosthogStatusConnection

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

### NewPosthogStatusConnection

`func NewPosthogStatusConnection(connectionId string, posthogProjectId string, region string, webhookUrl string, ) *PosthogStatusConnection`

NewPosthogStatusConnection instantiates a new PosthogStatusConnection object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPosthogStatusConnectionWithDefaults

`func NewPosthogStatusConnectionWithDefaults() *PosthogStatusConnection`

NewPosthogStatusConnectionWithDefaults instantiates a new PosthogStatusConnection object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAuthorizationId

`func (o *PosthogStatusConnection) GetAuthorizationId() string`

GetAuthorizationId returns the AuthorizationId field if non-nil, zero value otherwise.

### GetAuthorizationIdOk

`func (o *PosthogStatusConnection) GetAuthorizationIdOk() (*string, bool)`

GetAuthorizationIdOk returns a tuple with the AuthorizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorizationId

`func (o *PosthogStatusConnection) SetAuthorizationId(v string)`

SetAuthorizationId sets AuthorizationId field to given value.

### HasAuthorizationId

`func (o *PosthogStatusConnection) HasAuthorizationId() bool`

HasAuthorizationId returns a boolean if a field has been set.

### GetConnectionId

`func (o *PosthogStatusConnection) GetConnectionId() string`

GetConnectionId returns the ConnectionId field if non-nil, zero value otherwise.

### GetConnectionIdOk

`func (o *PosthogStatusConnection) GetConnectionIdOk() (*string, bool)`

GetConnectionIdOk returns a tuple with the ConnectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionId

`func (o *PosthogStatusConnection) SetConnectionId(v string)`

SetConnectionId sets ConnectionId field to given value.


### GetPosthogProjectId

`func (o *PosthogStatusConnection) GetPosthogProjectId() string`

GetPosthogProjectId returns the PosthogProjectId field if non-nil, zero value otherwise.

### GetPosthogProjectIdOk

`func (o *PosthogStatusConnection) GetPosthogProjectIdOk() (*string, bool)`

GetPosthogProjectIdOk returns a tuple with the PosthogProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosthogProjectId

`func (o *PosthogStatusConnection) SetPosthogProjectId(v string)`

SetPosthogProjectId sets PosthogProjectId field to given value.


### GetPosthogProjectName

`func (o *PosthogStatusConnection) GetPosthogProjectName() string`

GetPosthogProjectName returns the PosthogProjectName field if non-nil, zero value otherwise.

### GetPosthogProjectNameOk

`func (o *PosthogStatusConnection) GetPosthogProjectNameOk() (*string, bool)`

GetPosthogProjectNameOk returns a tuple with the PosthogProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosthogProjectName

`func (o *PosthogStatusConnection) SetPosthogProjectName(v string)`

SetPosthogProjectName sets PosthogProjectName field to given value.

### HasPosthogProjectName

`func (o *PosthogStatusConnection) HasPosthogProjectName() bool`

HasPosthogProjectName returns a boolean if a field has been set.

### GetRegion

`func (o *PosthogStatusConnection) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *PosthogStatusConnection) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *PosthogStatusConnection) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetWebhookUrl

`func (o *PosthogStatusConnection) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *PosthogStatusConnection) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *PosthogStatusConnection) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


