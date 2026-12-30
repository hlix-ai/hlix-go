# PartnerAppApp

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **float32** |  |
**Description** | **NullableString** |  |
**Id** | **string** |  |
**LiveApplication** | [**NullablePartnerAppAppLiveApplication**](PartnerAppAppLiveApplication.md) |  |
**LiveReviewNote** | **NullableString** |  |
**LiveReviewedAt** | **NullableFloat32** |  |
**LiveStatus** | **string** |  |
**Modes** | [**PartnerAppAppModes**](PartnerAppAppModes.md) |  |
**Name** | **string** |  |
**Type** | **string** |  |

## Methods

### NewPartnerAppApp

`func NewPartnerAppApp(createdAt float32, description NullableString, id string, liveApplication NullablePartnerAppAppLiveApplication, liveReviewNote NullableString, liveReviewedAt NullableFloat32, liveStatus string, modes PartnerAppAppModes, name string, type_ string, ) *PartnerAppApp`

NewPartnerAppApp instantiates a new PartnerAppApp object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPartnerAppAppWithDefaults

`func NewPartnerAppAppWithDefaults() *PartnerAppApp`

NewPartnerAppAppWithDefaults instantiates a new PartnerAppApp object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetCreatedAt

`func (o *PartnerAppApp) GetCreatedAt() float32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *PartnerAppApp) GetCreatedAtOk() (*float32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *PartnerAppApp) SetCreatedAt(v float32)`

SetCreatedAt sets CreatedAt field to given value.


### GetDescription

`func (o *PartnerAppApp) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PartnerAppApp) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PartnerAppApp) SetDescription(v string)`

SetDescription sets Description field to given value.


### SetDescriptionNil

`func (o *PartnerAppApp) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *PartnerAppApp) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetId

`func (o *PartnerAppApp) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PartnerAppApp) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PartnerAppApp) SetId(v string)`

SetId sets Id field to given value.


### GetLiveApplication

`func (o *PartnerAppApp) GetLiveApplication() PartnerAppAppLiveApplication`

GetLiveApplication returns the LiveApplication field if non-nil, zero value otherwise.

### GetLiveApplicationOk

`func (o *PartnerAppApp) GetLiveApplicationOk() (*PartnerAppAppLiveApplication, bool)`

GetLiveApplicationOk returns a tuple with the LiveApplication field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiveApplication

`func (o *PartnerAppApp) SetLiveApplication(v PartnerAppAppLiveApplication)`

SetLiveApplication sets LiveApplication field to given value.


### SetLiveApplicationNil

`func (o *PartnerAppApp) SetLiveApplicationNil(b bool)`

 SetLiveApplicationNil sets the value for LiveApplication to be an explicit nil

### UnsetLiveApplication
`func (o *PartnerAppApp) UnsetLiveApplication()`

UnsetLiveApplication ensures that no value is present for LiveApplication, not even an explicit nil
### GetLiveReviewNote

`func (o *PartnerAppApp) GetLiveReviewNote() string`

GetLiveReviewNote returns the LiveReviewNote field if non-nil, zero value otherwise.

### GetLiveReviewNoteOk

`func (o *PartnerAppApp) GetLiveReviewNoteOk() (*string, bool)`

GetLiveReviewNoteOk returns a tuple with the LiveReviewNote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiveReviewNote

`func (o *PartnerAppApp) SetLiveReviewNote(v string)`

SetLiveReviewNote sets LiveReviewNote field to given value.


### SetLiveReviewNoteNil

`func (o *PartnerAppApp) SetLiveReviewNoteNil(b bool)`

 SetLiveReviewNoteNil sets the value for LiveReviewNote to be an explicit nil

### UnsetLiveReviewNote
`func (o *PartnerAppApp) UnsetLiveReviewNote()`

UnsetLiveReviewNote ensures that no value is present for LiveReviewNote, not even an explicit nil
### GetLiveReviewedAt

`func (o *PartnerAppApp) GetLiveReviewedAt() float32`

GetLiveReviewedAt returns the LiveReviewedAt field if non-nil, zero value otherwise.

### GetLiveReviewedAtOk

`func (o *PartnerAppApp) GetLiveReviewedAtOk() (*float32, bool)`

GetLiveReviewedAtOk returns a tuple with the LiveReviewedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiveReviewedAt

`func (o *PartnerAppApp) SetLiveReviewedAt(v float32)`

SetLiveReviewedAt sets LiveReviewedAt field to given value.


### SetLiveReviewedAtNil

`func (o *PartnerAppApp) SetLiveReviewedAtNil(b bool)`

 SetLiveReviewedAtNil sets the value for LiveReviewedAt to be an explicit nil

### UnsetLiveReviewedAt
`func (o *PartnerAppApp) UnsetLiveReviewedAt()`

UnsetLiveReviewedAt ensures that no value is present for LiveReviewedAt, not even an explicit nil
### GetLiveStatus

`func (o *PartnerAppApp) GetLiveStatus() string`

GetLiveStatus returns the LiveStatus field if non-nil, zero value otherwise.

### GetLiveStatusOk

`func (o *PartnerAppApp) GetLiveStatusOk() (*string, bool)`

GetLiveStatusOk returns a tuple with the LiveStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiveStatus

`func (o *PartnerAppApp) SetLiveStatus(v string)`

SetLiveStatus sets LiveStatus field to given value.


### GetModes

`func (o *PartnerAppApp) GetModes() PartnerAppAppModes`

GetModes returns the Modes field if non-nil, zero value otherwise.

### GetModesOk

`func (o *PartnerAppApp) GetModesOk() (*PartnerAppAppModes, bool)`

GetModesOk returns a tuple with the Modes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModes

`func (o *PartnerAppApp) SetModes(v PartnerAppAppModes)`

SetModes sets Modes field to given value.


### GetName

`func (o *PartnerAppApp) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PartnerAppApp) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PartnerAppApp) SetName(v string)`

SetName sets Name field to given value.


### GetType

`func (o *PartnerAppApp) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PartnerAppApp) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PartnerAppApp) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


