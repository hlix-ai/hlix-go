# PosthogDisconnected

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CleanupRequired** | Pointer to **bool** |  | [optional]
**Disconnected** | **bool** |  | [default to true]

## Methods

### NewPosthogDisconnected

`func NewPosthogDisconnected(disconnected bool, ) *PosthogDisconnected`

NewPosthogDisconnected instantiates a new PosthogDisconnected object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPosthogDisconnectedWithDefaults

`func NewPosthogDisconnectedWithDefaults() *PosthogDisconnected`

NewPosthogDisconnectedWithDefaults instantiates a new PosthogDisconnected object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCleanupRequired

`func (o *PosthogDisconnected) GetCleanupRequired() bool`

GetCleanupRequired returns the CleanupRequired field if non-nil, zero value otherwise.

### GetCleanupRequiredOk

`func (o *PosthogDisconnected) GetCleanupRequiredOk() (*bool, bool)`

GetCleanupRequiredOk returns a tuple with the CleanupRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCleanupRequired

`func (o *PosthogDisconnected) SetCleanupRequired(v bool)`

SetCleanupRequired sets CleanupRequired field to given value.

### HasCleanupRequired

`func (o *PosthogDisconnected) HasCleanupRequired() bool`

HasCleanupRequired returns a boolean if a field has been set.

### GetDisconnected

`func (o *PosthogDisconnected) GetDisconnected() bool`

GetDisconnected returns the Disconnected field if non-nil, zero value otherwise.

### GetDisconnectedOk

`func (o *PosthogDisconnected) GetDisconnectedOk() (*bool, bool)`

GetDisconnectedOk returns a tuple with the Disconnected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisconnected

`func (o *PosthogDisconnected) SetDisconnected(v bool)`

SetDisconnected sets Disconnected field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


