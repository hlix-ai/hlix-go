# SaveBrandKitDraft

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClientReports** | Pointer to [**InitialProposalDetailResponseRevisionContentBrandKitClientReports**](InitialProposalDetailResponseRevisionContentBrandKitClientReports.md) |  | [optional]
**Colors** | [**InitialProposalDetailResponseRevisionContentBrandKitColors**](InitialProposalDetailResponseRevisionContentBrandKitColors.md) |  |
**Dark** | Pointer to [**InitialProposalDetailResponseRevisionContentBrandKitDark**](InitialProposalDetailResponseRevisionContentBrandKitDark.md) |  | [optional]
**Description** | **NullableString** |  |
**ExtractedAt** | **NullableTime** |  |
**HeaderMode** | Pointer to **string** |  | [optional]
**IconTone** | Pointer to **NullableString** |  | [optional]
**IconUrl** | Pointer to **NullableString** |  | [optional]
**LogoTone** | Pointer to **NullableString** |  | [optional]
**LogoUrl** | **NullableString** |  |
**Name** | **string** |  |
**Provenance** | Pointer to **map[string]string** |  | [optional]
**SourceUrl** | **NullableString** |  |
**Tagline** | **NullableString** |  |
**Typography** | [**InitialProposalDetailResponseRevisionContentBrandKitTypography**](InitialProposalDetailResponseRevisionContentBrandKitTypography.md) |  |
**Voice** | **NullableString** |  |
**Warnings** | **[]string** |  |

## Methods

### NewSaveBrandKitDraft

`func NewSaveBrandKitDraft(colors InitialProposalDetailResponseRevisionContentBrandKitColors, description NullableString, extractedAt NullableTime, logoUrl NullableString, name string, sourceUrl NullableString, tagline NullableString, typography InitialProposalDetailResponseRevisionContentBrandKitTypography, voice NullableString, warnings []string, ) *SaveBrandKitDraft`

NewSaveBrandKitDraft instantiates a new SaveBrandKitDraft object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewSaveBrandKitDraftWithDefaults

`func NewSaveBrandKitDraftWithDefaults() *SaveBrandKitDraft`

NewSaveBrandKitDraftWithDefaults instantiates a new SaveBrandKitDraft object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetClientReports

`func (o *SaveBrandKitDraft) GetClientReports() InitialProposalDetailResponseRevisionContentBrandKitClientReports`

GetClientReports returns the ClientReports field if non-nil, zero value otherwise.

### GetClientReportsOk

`func (o *SaveBrandKitDraft) GetClientReportsOk() (*InitialProposalDetailResponseRevisionContentBrandKitClientReports, bool)`

GetClientReportsOk returns a tuple with the ClientReports field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientReports

`func (o *SaveBrandKitDraft) SetClientReports(v InitialProposalDetailResponseRevisionContentBrandKitClientReports)`

SetClientReports sets ClientReports field to given value.

### HasClientReports

`func (o *SaveBrandKitDraft) HasClientReports() bool`

HasClientReports returns a boolean if a field has been set.

### GetColors

`func (o *SaveBrandKitDraft) GetColors() InitialProposalDetailResponseRevisionContentBrandKitColors`

GetColors returns the Colors field if non-nil, zero value otherwise.

### GetColorsOk

`func (o *SaveBrandKitDraft) GetColorsOk() (*InitialProposalDetailResponseRevisionContentBrandKitColors, bool)`

GetColorsOk returns a tuple with the Colors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColors

`func (o *SaveBrandKitDraft) SetColors(v InitialProposalDetailResponseRevisionContentBrandKitColors)`

SetColors sets Colors field to given value.


### GetDark

`func (o *SaveBrandKitDraft) GetDark() InitialProposalDetailResponseRevisionContentBrandKitDark`

GetDark returns the Dark field if non-nil, zero value otherwise.

### GetDarkOk

`func (o *SaveBrandKitDraft) GetDarkOk() (*InitialProposalDetailResponseRevisionContentBrandKitDark, bool)`

GetDarkOk returns a tuple with the Dark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDark

`func (o *SaveBrandKitDraft) SetDark(v InitialProposalDetailResponseRevisionContentBrandKitDark)`

SetDark sets Dark field to given value.

### HasDark

`func (o *SaveBrandKitDraft) HasDark() bool`

HasDark returns a boolean if a field has been set.

### GetDescription

`func (o *SaveBrandKitDraft) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SaveBrandKitDraft) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SaveBrandKitDraft) SetDescription(v string)`

SetDescription sets Description field to given value.


### SetDescriptionNil

`func (o *SaveBrandKitDraft) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *SaveBrandKitDraft) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetExtractedAt

`func (o *SaveBrandKitDraft) GetExtractedAt() time.Time`

GetExtractedAt returns the ExtractedAt field if non-nil, zero value otherwise.

### GetExtractedAtOk

`func (o *SaveBrandKitDraft) GetExtractedAtOk() (*time.Time, bool)`

GetExtractedAtOk returns a tuple with the ExtractedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtractedAt

`func (o *SaveBrandKitDraft) SetExtractedAt(v time.Time)`

SetExtractedAt sets ExtractedAt field to given value.


### SetExtractedAtNil

`func (o *SaveBrandKitDraft) SetExtractedAtNil(b bool)`

 SetExtractedAtNil sets the value for ExtractedAt to be an explicit nil

### UnsetExtractedAt
`func (o *SaveBrandKitDraft) UnsetExtractedAt()`

UnsetExtractedAt ensures that no value is present for ExtractedAt, not even an explicit nil
### GetHeaderMode

`func (o *SaveBrandKitDraft) GetHeaderMode() string`

GetHeaderMode returns the HeaderMode field if non-nil, zero value otherwise.

### GetHeaderModeOk

`func (o *SaveBrandKitDraft) GetHeaderModeOk() (*string, bool)`

GetHeaderModeOk returns a tuple with the HeaderMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaderMode

`func (o *SaveBrandKitDraft) SetHeaderMode(v string)`

SetHeaderMode sets HeaderMode field to given value.

### HasHeaderMode

`func (o *SaveBrandKitDraft) HasHeaderMode() bool`

HasHeaderMode returns a boolean if a field has been set.

### GetIconTone

`func (o *SaveBrandKitDraft) GetIconTone() string`

GetIconTone returns the IconTone field if non-nil, zero value otherwise.

### GetIconToneOk

`func (o *SaveBrandKitDraft) GetIconToneOk() (*string, bool)`

GetIconToneOk returns a tuple with the IconTone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIconTone

`func (o *SaveBrandKitDraft) SetIconTone(v string)`

SetIconTone sets IconTone field to given value.

### HasIconTone

`func (o *SaveBrandKitDraft) HasIconTone() bool`

HasIconTone returns a boolean if a field has been set.

### SetIconToneNil

`func (o *SaveBrandKitDraft) SetIconToneNil(b bool)`

 SetIconToneNil sets the value for IconTone to be an explicit nil

### UnsetIconTone
`func (o *SaveBrandKitDraft) UnsetIconTone()`

UnsetIconTone ensures that no value is present for IconTone, not even an explicit nil
### GetIconUrl

`func (o *SaveBrandKitDraft) GetIconUrl() string`

GetIconUrl returns the IconUrl field if non-nil, zero value otherwise.

### GetIconUrlOk

`func (o *SaveBrandKitDraft) GetIconUrlOk() (*string, bool)`

GetIconUrlOk returns a tuple with the IconUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIconUrl

`func (o *SaveBrandKitDraft) SetIconUrl(v string)`

SetIconUrl sets IconUrl field to given value.

### HasIconUrl

`func (o *SaveBrandKitDraft) HasIconUrl() bool`

HasIconUrl returns a boolean if a field has been set.

### SetIconUrlNil

`func (o *SaveBrandKitDraft) SetIconUrlNil(b bool)`

 SetIconUrlNil sets the value for IconUrl to be an explicit nil

### UnsetIconUrl
`func (o *SaveBrandKitDraft) UnsetIconUrl()`

UnsetIconUrl ensures that no value is present for IconUrl, not even an explicit nil
### GetLogoTone

`func (o *SaveBrandKitDraft) GetLogoTone() string`

GetLogoTone returns the LogoTone field if non-nil, zero value otherwise.

### GetLogoToneOk

`func (o *SaveBrandKitDraft) GetLogoToneOk() (*string, bool)`

GetLogoToneOk returns a tuple with the LogoTone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoTone

`func (o *SaveBrandKitDraft) SetLogoTone(v string)`

SetLogoTone sets LogoTone field to given value.

### HasLogoTone

`func (o *SaveBrandKitDraft) HasLogoTone() bool`

HasLogoTone returns a boolean if a field has been set.

### SetLogoToneNil

`func (o *SaveBrandKitDraft) SetLogoToneNil(b bool)`

 SetLogoToneNil sets the value for LogoTone to be an explicit nil

### UnsetLogoTone
`func (o *SaveBrandKitDraft) UnsetLogoTone()`

UnsetLogoTone ensures that no value is present for LogoTone, not even an explicit nil
### GetLogoUrl

`func (o *SaveBrandKitDraft) GetLogoUrl() string`

GetLogoUrl returns the LogoUrl field if non-nil, zero value otherwise.

### GetLogoUrlOk

`func (o *SaveBrandKitDraft) GetLogoUrlOk() (*string, bool)`

GetLogoUrlOk returns a tuple with the LogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoUrl

`func (o *SaveBrandKitDraft) SetLogoUrl(v string)`

SetLogoUrl sets LogoUrl field to given value.


### SetLogoUrlNil

`func (o *SaveBrandKitDraft) SetLogoUrlNil(b bool)`

 SetLogoUrlNil sets the value for LogoUrl to be an explicit nil

### UnsetLogoUrl
`func (o *SaveBrandKitDraft) UnsetLogoUrl()`

UnsetLogoUrl ensures that no value is present for LogoUrl, not even an explicit nil
### GetName

`func (o *SaveBrandKitDraft) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SaveBrandKitDraft) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SaveBrandKitDraft) SetName(v string)`

SetName sets Name field to given value.


### GetProvenance

`func (o *SaveBrandKitDraft) GetProvenance() map[string]string`

GetProvenance returns the Provenance field if non-nil, zero value otherwise.

### GetProvenanceOk

`func (o *SaveBrandKitDraft) GetProvenanceOk() (*map[string]string, bool)`

GetProvenanceOk returns a tuple with the Provenance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvenance

`func (o *SaveBrandKitDraft) SetProvenance(v map[string]string)`

SetProvenance sets Provenance field to given value.

### HasProvenance

`func (o *SaveBrandKitDraft) HasProvenance() bool`

HasProvenance returns a boolean if a field has been set.

### GetSourceUrl

`func (o *SaveBrandKitDraft) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *SaveBrandKitDraft) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *SaveBrandKitDraft) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.


### SetSourceUrlNil

`func (o *SaveBrandKitDraft) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *SaveBrandKitDraft) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil
### GetTagline

`func (o *SaveBrandKitDraft) GetTagline() string`

GetTagline returns the Tagline field if non-nil, zero value otherwise.

### GetTaglineOk

`func (o *SaveBrandKitDraft) GetTaglineOk() (*string, bool)`

GetTaglineOk returns a tuple with the Tagline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagline

`func (o *SaveBrandKitDraft) SetTagline(v string)`

SetTagline sets Tagline field to given value.


### SetTaglineNil

`func (o *SaveBrandKitDraft) SetTaglineNil(b bool)`

 SetTaglineNil sets the value for Tagline to be an explicit nil

### UnsetTagline
`func (o *SaveBrandKitDraft) UnsetTagline()`

UnsetTagline ensures that no value is present for Tagline, not even an explicit nil
### GetTypography

`func (o *SaveBrandKitDraft) GetTypography() InitialProposalDetailResponseRevisionContentBrandKitTypography`

GetTypography returns the Typography field if non-nil, zero value otherwise.

### GetTypographyOk

`func (o *SaveBrandKitDraft) GetTypographyOk() (*InitialProposalDetailResponseRevisionContentBrandKitTypography, bool)`

GetTypographyOk returns a tuple with the Typography field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTypography

`func (o *SaveBrandKitDraft) SetTypography(v InitialProposalDetailResponseRevisionContentBrandKitTypography)`

SetTypography sets Typography field to given value.


### GetVoice

`func (o *SaveBrandKitDraft) GetVoice() string`

GetVoice returns the Voice field if non-nil, zero value otherwise.

### GetVoiceOk

`func (o *SaveBrandKitDraft) GetVoiceOk() (*string, bool)`

GetVoiceOk returns a tuple with the Voice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVoice

`func (o *SaveBrandKitDraft) SetVoice(v string)`

SetVoice sets Voice field to given value.


### SetVoiceNil

`func (o *SaveBrandKitDraft) SetVoiceNil(b bool)`

 SetVoiceNil sets the value for Voice to be an explicit nil

### UnsetVoice
`func (o *SaveBrandKitDraft) UnsetVoice()`

UnsetVoice ensures that no value is present for Voice, not even an explicit nil
### GetWarnings

`func (o *SaveBrandKitDraft) GetWarnings() []string`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *SaveBrandKitDraft) GetWarningsOk() (*[]string, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *SaveBrandKitDraft) SetWarnings(v []string)`

SetWarnings sets Warnings field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


