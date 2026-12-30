# PosthogStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Authorization** | [**NullablePosthogStatusAuthorization**](PosthogStatusAuthorization.md) |  |
**BodyTemplate** | [**PosthogStatusBodyTemplate**](PosthogStatusBodyTemplate.md) |  |
**Connection** | [**NullablePosthogStatusConnection**](PosthogStatusConnection.md) |  |
**Deliveries** | [**[]PosthogStatusDeliveriesInner**](PosthogStatusDeliveriesInner.md) |  |
**ProjectName** | **string** |  |

## Methods

### NewPosthogStatus

`func NewPosthogStatus(authorization NullablePosthogStatusAuthorization, bodyTemplate PosthogStatusBodyTemplate, connection NullablePosthogStatusConnection, deliveries []PosthogStatusDeliveriesInner, projectName string, ) *PosthogStatus`

NewPosthogStatus instantiates a new PosthogStatus object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPosthogStatusWithDefaults

`func NewPosthogStatusWithDefaults() *PosthogStatus`

NewPosthogStatusWithDefaults instantiates a new PosthogStatus object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAuthorization

`func (o *PosthogStatus) GetAuthorization() PosthogStatusAuthorization`

GetAuthorization returns the Authorization field if non-nil, zero value otherwise.

### GetAuthorizationOk

`func (o *PosthogStatus) GetAuthorizationOk() (*PosthogStatusAuthorization, bool)`

GetAuthorizationOk returns a tuple with the Authorization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorization

`func (o *PosthogStatus) SetAuthorization(v PosthogStatusAuthorization)`

SetAuthorization sets Authorization field to given value.


### SetAuthorizationNil

`func (o *PosthogStatus) SetAuthorizationNil(b bool)`

 SetAuthorizationNil sets the value for Authorization to be an explicit nil

### UnsetAuthorization
`func (o *PosthogStatus) UnsetAuthorization()`

UnsetAuthorization ensures that no value is present for Authorization, not even an explicit nil
### GetBodyTemplate

`func (o *PosthogStatus) GetBodyTemplate() PosthogStatusBodyTemplate`

GetBodyTemplate returns the BodyTemplate field if non-nil, zero value otherwise.

### GetBodyTemplateOk

`func (o *PosthogStatus) GetBodyTemplateOk() (*PosthogStatusBodyTemplate, bool)`

GetBodyTemplateOk returns a tuple with the BodyTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBodyTemplate

`func (o *PosthogStatus) SetBodyTemplate(v PosthogStatusBodyTemplate)`

SetBodyTemplate sets BodyTemplate field to given value.


### GetConnection

`func (o *PosthogStatus) GetConnection() PosthogStatusConnection`

GetConnection returns the Connection field if non-nil, zero value otherwise.

### GetConnectionOk

`func (o *PosthogStatus) GetConnectionOk() (*PosthogStatusConnection, bool)`

GetConnectionOk returns a tuple with the Connection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnection

`func (o *PosthogStatus) SetConnection(v PosthogStatusConnection)`

SetConnection sets Connection field to given value.


### SetConnectionNil

`func (o *PosthogStatus) SetConnectionNil(b bool)`

 SetConnectionNil sets the value for Connection to be an explicit nil

### UnsetConnection
`func (o *PosthogStatus) UnsetConnection()`

UnsetConnection ensures that no value is present for Connection, not even an explicit nil
### GetDeliveries

`func (o *PosthogStatus) GetDeliveries() []PosthogStatusDeliveriesInner`

GetDeliveries returns the Deliveries field if non-nil, zero value otherwise.

### GetDeliveriesOk

`func (o *PosthogStatus) GetDeliveriesOk() (*[]PosthogStatusDeliveriesInner, bool)`

GetDeliveriesOk returns a tuple with the Deliveries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveries

`func (o *PosthogStatus) SetDeliveries(v []PosthogStatusDeliveriesInner)`

SetDeliveries sets Deliveries field to given value.


### GetProjectName

`func (o *PosthogStatus) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *PosthogStatus) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *PosthogStatus) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


