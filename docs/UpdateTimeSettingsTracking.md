# UpdateTimeSettingsTracking

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutoSegment** | Pointer to **bool** |  | [optional]
**BillableCap** | Pointer to [**PersonalTimeSettingsResponseTrackingBillableCap**](PersonalTimeSettingsResponseTrackingBillableCap.md) |  | [optional]
**BreakProjectId** | Pointer to **NullableString** |  | [optional]
**EntryGranularity** | Pointer to **string** |  | [optional]
**GranularityByPerson** | Pointer to **map[string]string** |  | [optional]
**GranularityByProject** | Pointer to **map[string]string** |  | [optional]
**GranularityByRole** | Pointer to **map[string]string** |  | [optional]
**IdleAction** | Pointer to **string** |  | [optional]
**IdleEnabled** | Pointer to **bool** |  | [optional]
**IdleThresholdSeconds** | Pointer to **int32** |  | [optional]
**InactivityGapSeconds** | Pointer to **int32** |  | [optional]
**MaxActiveTimerHours** | Pointer to **float32** |  | [optional]
**MaxSegmentSeconds** | Pointer to **int32** |  | [optional]
**MinEntrySeconds** | Pointer to **int32** |  | [optional]
**Mode** | Pointer to **string** |  | [optional]
**Presence** | Pointer to **string** |  | [optional]
**PresenceByRole** | Pointer to **map[string]string** |  | [optional]
**TitleFromWork** | Pointer to **bool** |  | [optional]
**TrackAgentTime** | Pointer to **bool** |  | [optional]

## Methods

### NewUpdateTimeSettingsTracking

`func NewUpdateTimeSettingsTracking() *UpdateTimeSettingsTracking`

NewUpdateTimeSettingsTracking instantiates a new UpdateTimeSettingsTracking object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewUpdateTimeSettingsTrackingWithDefaults

`func NewUpdateTimeSettingsTrackingWithDefaults() *UpdateTimeSettingsTracking`

NewUpdateTimeSettingsTrackingWithDefaults instantiates a new UpdateTimeSettingsTracking object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAutoSegment

`func (o *UpdateTimeSettingsTracking) GetAutoSegment() bool`

GetAutoSegment returns the AutoSegment field if non-nil, zero value otherwise.

### GetAutoSegmentOk

`func (o *UpdateTimeSettingsTracking) GetAutoSegmentOk() (*bool, bool)`

GetAutoSegmentOk returns a tuple with the AutoSegment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoSegment

`func (o *UpdateTimeSettingsTracking) SetAutoSegment(v bool)`

SetAutoSegment sets AutoSegment field to given value.

### HasAutoSegment

`func (o *UpdateTimeSettingsTracking) HasAutoSegment() bool`

HasAutoSegment returns a boolean if a field has been set.

### GetBillableCap

`func (o *UpdateTimeSettingsTracking) GetBillableCap() PersonalTimeSettingsResponseTrackingBillableCap`

GetBillableCap returns the BillableCap field if non-nil, zero value otherwise.

### GetBillableCapOk

`func (o *UpdateTimeSettingsTracking) GetBillableCapOk() (*PersonalTimeSettingsResponseTrackingBillableCap, bool)`

GetBillableCapOk returns a tuple with the BillableCap field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillableCap

`func (o *UpdateTimeSettingsTracking) SetBillableCap(v PersonalTimeSettingsResponseTrackingBillableCap)`

SetBillableCap sets BillableCap field to given value.

### HasBillableCap

`func (o *UpdateTimeSettingsTracking) HasBillableCap() bool`

HasBillableCap returns a boolean if a field has been set.

### GetBreakProjectId

`func (o *UpdateTimeSettingsTracking) GetBreakProjectId() string`

GetBreakProjectId returns the BreakProjectId field if non-nil, zero value otherwise.

### GetBreakProjectIdOk

`func (o *UpdateTimeSettingsTracking) GetBreakProjectIdOk() (*string, bool)`

GetBreakProjectIdOk returns a tuple with the BreakProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreakProjectId

`func (o *UpdateTimeSettingsTracking) SetBreakProjectId(v string)`

SetBreakProjectId sets BreakProjectId field to given value.

### HasBreakProjectId

`func (o *UpdateTimeSettingsTracking) HasBreakProjectId() bool`

HasBreakProjectId returns a boolean if a field has been set.

### SetBreakProjectIdNil

`func (o *UpdateTimeSettingsTracking) SetBreakProjectIdNil(b bool)`

 SetBreakProjectIdNil sets the value for BreakProjectId to be an explicit nil

### UnsetBreakProjectId
`func (o *UpdateTimeSettingsTracking) UnsetBreakProjectId()`

UnsetBreakProjectId ensures that no value is present for BreakProjectId, not even an explicit nil
### GetEntryGranularity

`func (o *UpdateTimeSettingsTracking) GetEntryGranularity() string`

GetEntryGranularity returns the EntryGranularity field if non-nil, zero value otherwise.

### GetEntryGranularityOk

`func (o *UpdateTimeSettingsTracking) GetEntryGranularityOk() (*string, bool)`

GetEntryGranularityOk returns a tuple with the EntryGranularity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntryGranularity

`func (o *UpdateTimeSettingsTracking) SetEntryGranularity(v string)`

SetEntryGranularity sets EntryGranularity field to given value.

### HasEntryGranularity

`func (o *UpdateTimeSettingsTracking) HasEntryGranularity() bool`

HasEntryGranularity returns a boolean if a field has been set.

### GetGranularityByPerson

`func (o *UpdateTimeSettingsTracking) GetGranularityByPerson() map[string]string`

GetGranularityByPerson returns the GranularityByPerson field if non-nil, zero value otherwise.

### GetGranularityByPersonOk

`func (o *UpdateTimeSettingsTracking) GetGranularityByPersonOk() (*map[string]string, bool)`

GetGranularityByPersonOk returns a tuple with the GranularityByPerson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularityByPerson

`func (o *UpdateTimeSettingsTracking) SetGranularityByPerson(v map[string]string)`

SetGranularityByPerson sets GranularityByPerson field to given value.

### HasGranularityByPerson

`func (o *UpdateTimeSettingsTracking) HasGranularityByPerson() bool`

HasGranularityByPerson returns a boolean if a field has been set.

### GetGranularityByProject

`func (o *UpdateTimeSettingsTracking) GetGranularityByProject() map[string]string`

GetGranularityByProject returns the GranularityByProject field if non-nil, zero value otherwise.

### GetGranularityByProjectOk

`func (o *UpdateTimeSettingsTracking) GetGranularityByProjectOk() (*map[string]string, bool)`

GetGranularityByProjectOk returns a tuple with the GranularityByProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularityByProject

`func (o *UpdateTimeSettingsTracking) SetGranularityByProject(v map[string]string)`

SetGranularityByProject sets GranularityByProject field to given value.

### HasGranularityByProject

`func (o *UpdateTimeSettingsTracking) HasGranularityByProject() bool`

HasGranularityByProject returns a boolean if a field has been set.

### GetGranularityByRole

`func (o *UpdateTimeSettingsTracking) GetGranularityByRole() map[string]string`

GetGranularityByRole returns the GranularityByRole field if non-nil, zero value otherwise.

### GetGranularityByRoleOk

`func (o *UpdateTimeSettingsTracking) GetGranularityByRoleOk() (*map[string]string, bool)`

GetGranularityByRoleOk returns a tuple with the GranularityByRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularityByRole

`func (o *UpdateTimeSettingsTracking) SetGranularityByRole(v map[string]string)`

SetGranularityByRole sets GranularityByRole field to given value.

### HasGranularityByRole

`func (o *UpdateTimeSettingsTracking) HasGranularityByRole() bool`

HasGranularityByRole returns a boolean if a field has been set.

### GetIdleAction

`func (o *UpdateTimeSettingsTracking) GetIdleAction() string`

GetIdleAction returns the IdleAction field if non-nil, zero value otherwise.

### GetIdleActionOk

`func (o *UpdateTimeSettingsTracking) GetIdleActionOk() (*string, bool)`

GetIdleActionOk returns a tuple with the IdleAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleAction

`func (o *UpdateTimeSettingsTracking) SetIdleAction(v string)`

SetIdleAction sets IdleAction field to given value.

### HasIdleAction

`func (o *UpdateTimeSettingsTracking) HasIdleAction() bool`

HasIdleAction returns a boolean if a field has been set.

### GetIdleEnabled

`func (o *UpdateTimeSettingsTracking) GetIdleEnabled() bool`

GetIdleEnabled returns the IdleEnabled field if non-nil, zero value otherwise.

### GetIdleEnabledOk

`func (o *UpdateTimeSettingsTracking) GetIdleEnabledOk() (*bool, bool)`

GetIdleEnabledOk returns a tuple with the IdleEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleEnabled

`func (o *UpdateTimeSettingsTracking) SetIdleEnabled(v bool)`

SetIdleEnabled sets IdleEnabled field to given value.

### HasIdleEnabled

`func (o *UpdateTimeSettingsTracking) HasIdleEnabled() bool`

HasIdleEnabled returns a boolean if a field has been set.

### GetIdleThresholdSeconds

`func (o *UpdateTimeSettingsTracking) GetIdleThresholdSeconds() int32`

GetIdleThresholdSeconds returns the IdleThresholdSeconds field if non-nil, zero value otherwise.

### GetIdleThresholdSecondsOk

`func (o *UpdateTimeSettingsTracking) GetIdleThresholdSecondsOk() (*int32, bool)`

GetIdleThresholdSecondsOk returns a tuple with the IdleThresholdSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdleThresholdSeconds

`func (o *UpdateTimeSettingsTracking) SetIdleThresholdSeconds(v int32)`

SetIdleThresholdSeconds sets IdleThresholdSeconds field to given value.

### HasIdleThresholdSeconds

`func (o *UpdateTimeSettingsTracking) HasIdleThresholdSeconds() bool`

HasIdleThresholdSeconds returns a boolean if a field has been set.

### GetInactivityGapSeconds

`func (o *UpdateTimeSettingsTracking) GetInactivityGapSeconds() int32`

GetInactivityGapSeconds returns the InactivityGapSeconds field if non-nil, zero value otherwise.

### GetInactivityGapSecondsOk

`func (o *UpdateTimeSettingsTracking) GetInactivityGapSecondsOk() (*int32, bool)`

GetInactivityGapSecondsOk returns a tuple with the InactivityGapSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInactivityGapSeconds

`func (o *UpdateTimeSettingsTracking) SetInactivityGapSeconds(v int32)`

SetInactivityGapSeconds sets InactivityGapSeconds field to given value.

### HasInactivityGapSeconds

`func (o *UpdateTimeSettingsTracking) HasInactivityGapSeconds() bool`

HasInactivityGapSeconds returns a boolean if a field has been set.

### GetMaxActiveTimerHours

`func (o *UpdateTimeSettingsTracking) GetMaxActiveTimerHours() float32`

GetMaxActiveTimerHours returns the MaxActiveTimerHours field if non-nil, zero value otherwise.

### GetMaxActiveTimerHoursOk

`func (o *UpdateTimeSettingsTracking) GetMaxActiveTimerHoursOk() (*float32, bool)`

GetMaxActiveTimerHoursOk returns a tuple with the MaxActiveTimerHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxActiveTimerHours

`func (o *UpdateTimeSettingsTracking) SetMaxActiveTimerHours(v float32)`

SetMaxActiveTimerHours sets MaxActiveTimerHours field to given value.

### HasMaxActiveTimerHours

`func (o *UpdateTimeSettingsTracking) HasMaxActiveTimerHours() bool`

HasMaxActiveTimerHours returns a boolean if a field has been set.

### GetMaxSegmentSeconds

`func (o *UpdateTimeSettingsTracking) GetMaxSegmentSeconds() int32`

GetMaxSegmentSeconds returns the MaxSegmentSeconds field if non-nil, zero value otherwise.

### GetMaxSegmentSecondsOk

`func (o *UpdateTimeSettingsTracking) GetMaxSegmentSecondsOk() (*int32, bool)`

GetMaxSegmentSecondsOk returns a tuple with the MaxSegmentSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxSegmentSeconds

`func (o *UpdateTimeSettingsTracking) SetMaxSegmentSeconds(v int32)`

SetMaxSegmentSeconds sets MaxSegmentSeconds field to given value.

### HasMaxSegmentSeconds

`func (o *UpdateTimeSettingsTracking) HasMaxSegmentSeconds() bool`

HasMaxSegmentSeconds returns a boolean if a field has been set.

### GetMinEntrySeconds

`func (o *UpdateTimeSettingsTracking) GetMinEntrySeconds() int32`

GetMinEntrySeconds returns the MinEntrySeconds field if non-nil, zero value otherwise.

### GetMinEntrySecondsOk

`func (o *UpdateTimeSettingsTracking) GetMinEntrySecondsOk() (*int32, bool)`

GetMinEntrySecondsOk returns a tuple with the MinEntrySeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinEntrySeconds

`func (o *UpdateTimeSettingsTracking) SetMinEntrySeconds(v int32)`

SetMinEntrySeconds sets MinEntrySeconds field to given value.

### HasMinEntrySeconds

`func (o *UpdateTimeSettingsTracking) HasMinEntrySeconds() bool`

HasMinEntrySeconds returns a boolean if a field has been set.

### GetMode

`func (o *UpdateTimeSettingsTracking) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *UpdateTimeSettingsTracking) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *UpdateTimeSettingsTracking) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *UpdateTimeSettingsTracking) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetPresence

`func (o *UpdateTimeSettingsTracking) GetPresence() string`

GetPresence returns the Presence field if non-nil, zero value otherwise.

### GetPresenceOk

`func (o *UpdateTimeSettingsTracking) GetPresenceOk() (*string, bool)`

GetPresenceOk returns a tuple with the Presence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPresence

`func (o *UpdateTimeSettingsTracking) SetPresence(v string)`

SetPresence sets Presence field to given value.

### HasPresence

`func (o *UpdateTimeSettingsTracking) HasPresence() bool`

HasPresence returns a boolean if a field has been set.

### GetPresenceByRole

`func (o *UpdateTimeSettingsTracking) GetPresenceByRole() map[string]string`

GetPresenceByRole returns the PresenceByRole field if non-nil, zero value otherwise.

### GetPresenceByRoleOk

`func (o *UpdateTimeSettingsTracking) GetPresenceByRoleOk() (*map[string]string, bool)`

GetPresenceByRoleOk returns a tuple with the PresenceByRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPresenceByRole

`func (o *UpdateTimeSettingsTracking) SetPresenceByRole(v map[string]string)`

SetPresenceByRole sets PresenceByRole field to given value.

### HasPresenceByRole

`func (o *UpdateTimeSettingsTracking) HasPresenceByRole() bool`

HasPresenceByRole returns a boolean if a field has been set.

### GetTitleFromWork

`func (o *UpdateTimeSettingsTracking) GetTitleFromWork() bool`

GetTitleFromWork returns the TitleFromWork field if non-nil, zero value otherwise.

### GetTitleFromWorkOk

`func (o *UpdateTimeSettingsTracking) GetTitleFromWorkOk() (*bool, bool)`

GetTitleFromWorkOk returns a tuple with the TitleFromWork field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitleFromWork

`func (o *UpdateTimeSettingsTracking) SetTitleFromWork(v bool)`

SetTitleFromWork sets TitleFromWork field to given value.

### HasTitleFromWork

`func (o *UpdateTimeSettingsTracking) HasTitleFromWork() bool`

HasTitleFromWork returns a boolean if a field has been set.

### GetTrackAgentTime

`func (o *UpdateTimeSettingsTracking) GetTrackAgentTime() bool`

GetTrackAgentTime returns the TrackAgentTime field if non-nil, zero value otherwise.

### GetTrackAgentTimeOk

`func (o *UpdateTimeSettingsTracking) GetTrackAgentTimeOk() (*bool, bool)`

GetTrackAgentTimeOk returns a tuple with the TrackAgentTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrackAgentTime

`func (o *UpdateTimeSettingsTracking) SetTrackAgentTime(v bool)`

SetTrackAgentTime sets TrackAgentTime field to given value.

### HasTrackAgentTime

`func (o *UpdateTimeSettingsTracking) HasTrackAgentTime() bool`

HasTrackAgentTime returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


