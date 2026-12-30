# PartnerPortalConnections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Connected** | **float32** |  |
**Connections** | [**[]PartnerPortalConnectionsConnectionsInner**](PartnerPortalConnectionsConnectionsInner.md) |  |
**Next** | **NullableString** |  |

## Methods

### NewPartnerPortalConnections

`func NewPartnerPortalConnections(connected float32, connections []PartnerPortalConnectionsConnectionsInner, next NullableString, ) *PartnerPortalConnections`

NewPartnerPortalConnections instantiates a new PartnerPortalConnections object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerPortalConnectionsWithDefaults

`func NewPartnerPortalConnectionsWithDefaults() *PartnerPortalConnections`

NewPartnerPortalConnectionsWithDefaults instantiates a new PartnerPortalConnections object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetConnected

`func (o *PartnerPortalConnections) GetConnected() float32`

GetConnected returns the Connected field if non-nil, zero value otherwise.

### GetConnectedOk

`func (o *PartnerPortalConnections) GetConnectedOk() (*float32, bool)`

GetConnectedOk returns a tuple with the Connected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnected

`func (o *PartnerPortalConnections) SetConnected(v float32)`

SetConnected sets Connected field to given value.


### GetConnections

`func (o *PartnerPortalConnections) GetConnections() []PartnerPortalConnectionsConnectionsInner`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *PartnerPortalConnections) GetConnectionsOk() (*[]PartnerPortalConnectionsConnectionsInner, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *PartnerPortalConnections) SetConnections(v []PartnerPortalConnectionsConnectionsInner)`

SetConnections sets Connections field to given value.


### GetNext

`func (o *PartnerPortalConnections) GetNext() string`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *PartnerPortalConnections) GetNextOk() (*string, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *PartnerPortalConnections) SetNext(v string)`

SetNext sets Next field to given value.


### SetNextNil

`func (o *PartnerPortalConnections) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *PartnerPortalConnections) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


