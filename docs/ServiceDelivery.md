# ServiceDelivery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **string** |  |
**Parts** | [**[]ServiceDeliveryPartsInner**](ServiceDeliveryPartsInner.md) |  |

## Methods

### NewServiceDelivery

`func NewServiceDelivery(message string, parts []ServiceDeliveryPartsInner, ) *ServiceDelivery`

NewServiceDelivery instantiates a new ServiceDelivery object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewServiceDeliveryWithDefaults

`func NewServiceDeliveryWithDefaults() *ServiceDelivery`

NewServiceDeliveryWithDefaults instantiates a new ServiceDelivery object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetMessage

`func (o *ServiceDelivery) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ServiceDelivery) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ServiceDelivery) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetParts

`func (o *ServiceDelivery) GetParts() []ServiceDeliveryPartsInner`

GetParts returns the Parts field if non-nil, zero value otherwise.

### GetPartsOk

`func (o *ServiceDelivery) GetPartsOk() (*[]ServiceDeliveryPartsInner, bool)`

GetPartsOk returns a tuple with the Parts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParts

`func (o *ServiceDelivery) SetParts(v []ServiceDeliveryPartsInner)`

SetParts sets Parts field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


