# PersonalTimeSettingsResponseTracking

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutoSegment** | Pointer to **bool** |  | [optional] [default to true]
**BillableCap** | Pointer to [**PersonalTimeSettingsResponseTrackingBillableCap**](PersonalTimeSettingsResponseTrackingBillableCap.md) |  | [optional]
**BreakProjectId** | Pointer to **NullableString** |  | [optional]
**EntryGranularity** | Pointer to **string** |  | [optional] [default to "per-project"]
**GranularityByPerson** | Pointer to **map[string]string** |  | [optional]
**GranularityByProject** | Pointer to **map[string]string** |  | [optional]
**GranularityByRole** | Pointer to **map[string]string** |  | [optional]
**IdleAction** | Pointer to **string** |  | [optional] [default to "exclude"]
**IdleEnabled** | Pointer to **bool** |  | [optional] [default to true]
**IdleThresholdSeconds** | Pointer to **int32** |  | [optional] [default to 600]
**InactivityGapSeconds** | Pointer to **int32** |  | [optional] [default to 600]
**MaxActiveTimerHours** | Pointer to **float32** |  | [optional] [default to 12]
**MaxSegmentSeconds** | Pointer to **int32** |  | [optional] [default to 14400]
**MinEntrySeconds** | Pointer to **int32** |  | [optional] [default to 60]
**Mode** | Pointer to **string** |  | [optional] [default to "auto"]
**Presence** | Pointer to **string** |  | [optional] [default to "input-or-agent"]
**PresenceByRole** | Pointer to **map[string]string** |  | [optional]
**Tags** | Pointer to [**[]PersonalTimeSettingsResponseTrackingTagsInner**](PersonalTimeSettingsResponseTrackingTagsInner.md) |  | [optional]
**TitleFromWork** | Pointer to **bool** |  | [optional] [default to true]
**TrackAgentTime** | Pointer to **bool** |  | [optional] [default to true]

## Methods

### NewPersonalTimeSettingsResponseTracking

`func NewPersonalTimeSettingsResponseTracking() *PersonalTimeSettingsResponseTracking`

NewPersonalTimeSettingsResponseTracking instantiates a new PersonalTimeSettingsResponseTracking object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewPersonalTimeSettingsResponseTrackingWithDefaults

`func NewPersonalTimeSettingsResponseTrackingWithDefaults() *PersonalTimeSettingsResponseTracking`

NewPersonalTimeSettingsResponseTrackingWithDefaults instantiates a new PersonalTimeSettingsResponseTracking object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutoSegment

`func (o *PersonalTimeSettingsResponseTracking) GetAutoSegment() bool`

GetAutoSegment returns the AutoSegment field if non-nil, zero value otherwise.

### GetAutoSegmentOk

`func (o *PersonalTimeSettingsResponseTracking) GetAutoSegmentOk() (*bool, bool)`

GetAutoSegmentOk returns a tuple with the AutoSegment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoSegment

`func (o *PersonalTimeSettingsResponseTracking) SetAutoSegment(v bool)`

SetAutoSegment sets AutoSegment field to given value.

### HasAutoSegment

`func (o *PersonalTimeSettingsResponseTracking) HasAutoSegment() bool`

HasAutoSegment returns a boolean if a field has been set.

### GetBillableCap

`func (o *PersonalTimeSettingsResponseTracking) GetBillableCap() PersonalTimeSettingsResponseTrackingBillableCap`

GetBillableCap returns the BillableCap field if non-nil, zero value otherwise.

### GetBillableCapOk

`func (o *PersonalTimeSettingsResponseTracking) GetBillableCapOk() (*PersonalTimeSettingsResponseTrackingBillableCap, bool)`

GetBillableCapOk returns a tuple with the BillableCap field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillableCap

`func (o *PersonalTimeSettingsResponseTracking) SetBillableCap(v PersonalTimeSettingsResponseTrackingBillableCap)`

SetBillableCap sets BillableCap field to given value.

### HasBillableCap

`func (o *PersonalTimeSettingsResponseTracking) HasBillableCap() bool`

HasBillableCap returns a boolean if a field has been set.

### GetBreakProjectId

`func (o *PersonalTimeSettingsResponseTracking) GetBreakProjectId() string`

GetBreakProjectId returns the BreakProjectId field if non-nil, zero value otherwise.

### GetBreakProjectIdOk

`func (o *PersonalTimeSettingsResponseTracking) GetBreakProjectIdOk() (*string, bool)`

GetBreakProjectIdOk returns a tuple with the BreakProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreakProjectId

`func (o *PersonalTimeSettingsResponseTracking) SetBreakProjectId(v string)`

SetBreakProjectId sets BreakProjectId field to given value.

### HasBreakProjectId

`func (o *PersonalTimeSettingsResponseTracking) HasBreakProjectId() bool`

HasBreakProjectId returns a boolean if a field has been set.

### SetBreakProjectIdNil

`func (o *PersonalTimeSettingsResponseTracking) SetBreakProjectIdNil(b bool)`

 SetBreakProjectIdNil sets the value for BreakProjectId to be an explicit nil

### UnsetBreakProjectId
`func (o *PersonalTimeSettingsResponseTracking) UnsetBreakProjectId()`

UnsetBreakProjectId ensures that no value is present for BreakProjectId, not even an explicit nil
### GetEntryGranularity

`func (o *PersonalTimeSettingsResponseTracking) GetEntryGranularity() string`

GetEntryGranularity returns the EntryGranularity field if non-nil, zero value otherwise.

### GetEntryGranularityOk

`func (o *PersonalTimeSettingsResponseTracking) GetEntryGranularityOk() (*string, bool)`

GetEntryGranularityOk returns a tuple with the EntryGranularity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntryGranularity

`func (o *PersonalTimeSettingsResponseTracking) SetEntryGranularity(v string)`

SetEntryGranularity sets EntryGranularity field to given value.

### HasEntryGranularity

`func (o *PersonalTimeSettingsResponseTracking) HasEntryGranularity() bool`

HasEntryGranularity returns a boolean if a field has been set.

### GetGranularityByPerson

`func (o *PersonalTimeSettingsResponseTracking) GetGranularityByPerson() map[string]string`

GetGranularityByPerson returns the GranularityByPerson field if non-nil, zero value otherwise.

### GetGranularityByPersonOk

`func (o *PersonalTimeSettingsResponseTracking) GetGranularityByPersonOk() (*map[string]string, bool)`

GetGranularityByPersonOk returns a tuple with the GranularityByPerson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularityByPerson

`func (o *PersonalTimeSettingsResponseTracking) SetGranularityByPerson(v map[string]string)`

SetGranularityByPerson sets GranularityByPerson field to given value.

### HasGranularityByPerson

`func (o *PersonalTimeSettingsResponseTracking) HasGranularityByPerson() bool`

HasGranularityByPerson returns a boolean if a field has been set.

### GetGranularityByProject

`func (o *PersonalTimeSettingsResponseTracking) GetGranularityByProject() map[string]string`

GetGranularityByProject returns the GranularityByProject field if non-nil, zero value otherwise.

### GetGranularityByProjectOk

`func (o *PersonalTimeSettingsResponseTracking) GetGranularityByProjectOk() (*map[string]string, bool)`

GetGranularityByProjectOk returns a tuple with the GranularityByProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularityByProject

`func (o *PersonalTimeSettingsResponseTracking) SetGranularityByProject(v map[string]string)`

SetGranularityByProject sets GranularityByProject field to given value.

### HasGranularityByProject

`func (o *PersonalTimeSettingsResponseTracking) HasGranularityByProject() bool`

HasGranularityByProject returns a boolean if a field has been set.

### GetGranularityByRole

`func (o *PersonalTimeSettingsResponseTracking) GetGranularityByRole() map[string]string`

GetGranularityByRole returns the GranularityByRole field if non-nil, zero value otherwise.

### GetGranularityByRoleOk

`func (o *PersonalTimeSettingsResponseTracking) GetGranularityByRoleOk() (*map[string]string, bool)`

GetGranularityByRoleOk returns a tuple with the GranularityByRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularityByRole

`func (o *PersonalTimeSettingsResponseTracking) SetGranularityByRole(v map[string]string)`

SetGranularityByRole sets GranularityByRole field to given value.

### HasGranularityByRole

`func (o *PersonalTimeSettingsResponseTracking) HasGranularityByRole() bool`

HasGranularityByRole returns a boolean if a field has been set.

### GetIdleAction

`func (o *PersonalTimeSettingsResponseTracking) GetIdleAction() string`

GetIdleAction returns the IdleAction field if non-nil, zero value otherwise.

### GetIdleActionOk

`func (o *PersonalTimeSettingsResponseTracking) GetIdleActionOk() (*string, bool)`

GetIdleActionOk returns a tuple with the IdleAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleAction

`func (o *PersonalTimeSettingsResponseTracking) SetIdleAction(v string)`

SetIdleAction sets IdleAction field to given value.

### HasIdleAction

`func (o *PersonalTimeSettingsResponseTracking) HasIdleAction() bool`

HasIdleAction returns a boolean if a field has been set.

### GetIdleEnabled

`func (o *PersonalTimeSettingsResponseTracking) GetIdleEnabled() bool`

GetIdleEnabled returns the IdleEnabled field if non-nil, zero value otherwise.

### GetIdleEnabledOk

`func (o *PersonalTimeSettingsResponseTracking) GetIdleEnabledOk() (*bool, bool)`

GetIdleEnabledOk returns a tuple with the IdleEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleEnabled

`func (o *PersonalTimeSettingsResponseTracking) SetIdleEnabled(v bool)`

SetIdleEnabled sets IdleEnabled field to given value.

### HasIdleEnabled

`func (o *PersonalTimeSettingsResponseTracking) HasIdleEnabled() bool`

HasIdleEnabled returns a boolean if a field has been set.

### GetIdleThresholdSeconds

`func (o *PersonalTimeSettingsResponseTracking) GetIdleThresholdSeconds() int32`

GetIdleThresholdSeconds returns the IdleThresholdSeconds field if non-nil, zero value otherwise.

### GetIdleThresholdSecondsOk

`func (o *PersonalTimeSettingsResponseTracking) GetIdleThresholdSecondsOk() (*int32, bool)`

GetIdleThresholdSecondsOk returns a tuple with the IdleThresholdSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleThresholdSeconds

`func (o *PersonalTimeSettingsResponseTracking) SetIdleThresholdSeconds(v int32)`

SetIdleThresholdSeconds sets IdleThresholdSeconds field to given value.

### HasIdleThresholdSeconds

`func (o *PersonalTimeSettingsResponseTracking) HasIdleThresholdSeconds() bool`

HasIdleThresholdSeconds returns a boolean if a field has been set.

### GetInactivityGapSeconds

`func (o *PersonalTimeSettingsResponseTracking) GetInactivityGapSeconds() int32`

GetInactivityGapSeconds returns the InactivityGapSeconds field if non-nil, zero value otherwise.

### GetInactivityGapSecondsOk

`func (o *PersonalTimeSettingsResponseTracking) GetInactivityGapSecondsOk() (*int32, bool)`

GetInactivityGapSecondsOk returns a tuple with the InactivityGapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInactivityGapSeconds

`func (o *PersonalTimeSettingsResponseTracking) SetInactivityGapSeconds(v int32)`

SetInactivityGapSeconds sets InactivityGapSeconds field to given value.

### HasInactivityGapSeconds

`func (o *PersonalTimeSettingsResponseTracking) HasInactivityGapSeconds() bool`

HasInactivityGapSeconds returns a boolean if a field has been set.

### GetMaxActiveTimerHours

`func (o *PersonalTimeSettingsResponseTracking) GetMaxActiveTimerHours() float32`

GetMaxActiveTimerHours returns the MaxActiveTimerHours field if non-nil, zero value otherwise.

### GetMaxActiveTimerHoursOk

`func (o *PersonalTimeSettingsResponseTracking) GetMaxActiveTimerHoursOk() (*float32, bool)`

GetMaxActiveTimerHoursOk returns a tuple with the MaxActiveTimerHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxActiveTimerHours

`func (o *PersonalTimeSettingsResponseTracking) SetMaxActiveTimerHours(v float32)`

SetMaxActiveTimerHours sets MaxActiveTimerHours field to given value.

### HasMaxActiveTimerHours

`func (o *PersonalTimeSettingsResponseTracking) HasMaxActiveTimerHours() bool`

HasMaxActiveTimerHours returns a boolean if a field has been set.

### GetMaxSegmentSeconds

`func (o *PersonalTimeSettingsResponseTracking) GetMaxSegmentSeconds() int32`

GetMaxSegmentSeconds returns the MaxSegmentSeconds field if non-nil, zero value otherwise.

### GetMaxSegmentSecondsOk

`func (o *PersonalTimeSettingsResponseTracking) GetMaxSegmentSecondsOk() (*int32, bool)`

GetMaxSegmentSecondsOk returns a tuple with the MaxSegmentSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxSegmentSeconds

`func (o *PersonalTimeSettingsResponseTracking) SetMaxSegmentSeconds(v int32)`

SetMaxSegmentSeconds sets MaxSegmentSeconds field to given value.

### HasMaxSegmentSeconds

`func (o *PersonalTimeSettingsResponseTracking) HasMaxSegmentSeconds() bool`

HasMaxSegmentSeconds returns a boolean if a field has been set.

### GetMinEntrySeconds

`func (o *PersonalTimeSettingsResponseTracking) GetMinEntrySeconds() int32`

GetMinEntrySeconds returns the MinEntrySeconds field if non-nil, zero value otherwise.

### GetMinEntrySecondsOk

`func (o *PersonalTimeSettingsResponseTracking) GetMinEntrySecondsOk() (*int32, bool)`

GetMinEntrySecondsOk returns a tuple with the MinEntrySeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinEntrySeconds

`func (o *PersonalTimeSettingsResponseTracking) SetMinEntrySeconds(v int32)`

SetMinEntrySeconds sets MinEntrySeconds field to given value.

### HasMinEntrySeconds

`func (o *PersonalTimeSettingsResponseTracking) HasMinEntrySeconds() bool`

HasMinEntrySeconds returns a boolean if a field has been set.

### GetMode

`func (o *PersonalTimeSettingsResponseTracking) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *PersonalTimeSettingsResponseTracking) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *PersonalTimeSettingsResponseTracking) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *PersonalTimeSettingsResponseTracking) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetPresence

`func (o *PersonalTimeSettingsResponseTracking) GetPresence() string`

GetPresence returns the Presence field if non-nil, zero value otherwise.

### GetPresenceOk

`func (o *PersonalTimeSettingsResponseTracking) GetPresenceOk() (*string, bool)`

GetPresenceOk returns a tuple with the Presence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPresence

`func (o *PersonalTimeSettingsResponseTracking) SetPresence(v string)`

SetPresence sets Presence field to given value.

### HasPresence

`func (o *PersonalTimeSettingsResponseTracking) HasPresence() bool`

HasPresence returns a boolean if a field has been set.

### GetPresenceByRole

`func (o *PersonalTimeSettingsResponseTracking) GetPresenceByRole() map[string]string`

GetPresenceByRole returns the PresenceByRole field if non-nil, zero value otherwise.

### GetPresenceByRoleOk

`func (o *PersonalTimeSettingsResponseTracking) GetPresenceByRoleOk() (*map[string]string, bool)`

GetPresenceByRoleOk returns a tuple with the PresenceByRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPresenceByRole

`func (o *PersonalTimeSettingsResponseTracking) SetPresenceByRole(v map[string]string)`

SetPresenceByRole sets PresenceByRole field to given value.

### HasPresenceByRole

`func (o *PersonalTimeSettingsResponseTracking) HasPresenceByRole() bool`

HasPresenceByRole returns a boolean if a field has been set.

### GetTags

`func (o *PersonalTimeSettingsResponseTracking) GetTags() []PersonalTimeSettingsResponseTrackingTagsInner`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PersonalTimeSettingsResponseTracking) GetTagsOk() (*[]PersonalTimeSettingsResponseTrackingTagsInner, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PersonalTimeSettingsResponseTracking) SetTags(v []PersonalTimeSettingsResponseTrackingTagsInner)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PersonalTimeSettingsResponseTracking) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetTitleFromWork

`func (o *PersonalTimeSettingsResponseTracking) GetTitleFromWork() bool`

GetTitleFromWork returns the TitleFromWork field if non-nil, zero value otherwise.

### GetTitleFromWorkOk

`func (o *PersonalTimeSettingsResponseTracking) GetTitleFromWorkOk() (*bool, bool)`

GetTitleFromWorkOk returns a tuple with the TitleFromWork field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitleFromWork

`func (o *PersonalTimeSettingsResponseTracking) SetTitleFromWork(v bool)`

SetTitleFromWork sets TitleFromWork field to given value.

### HasTitleFromWork

`func (o *PersonalTimeSettingsResponseTracking) HasTitleFromWork() bool`

HasTitleFromWork returns a boolean if a field has been set.

### GetTrackAgentTime

`func (o *PersonalTimeSettingsResponseTracking) GetTrackAgentTime() bool`

GetTrackAgentTime returns the TrackAgentTime field if non-nil, zero value otherwise.

### GetTrackAgentTimeOk

`func (o *PersonalTimeSettingsResponseTracking) GetTrackAgentTimeOk() (*bool, bool)`

GetTrackAgentTimeOk returns a tuple with the TrackAgentTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrackAgentTime

`func (o *PersonalTimeSettingsResponseTracking) SetTrackAgentTime(v bool)`

SetTrackAgentTime sets TrackAgentTime field to given value.

### HasTrackAgentTime

`func (o *PersonalTimeSettingsResponseTracking) HasTrackAgentTime() bool`

HasTrackAgentTime returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


