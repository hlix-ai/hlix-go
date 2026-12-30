# ClusterGrowthCampaignsCampaignsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Angle** | **NullableString** |  |
**AutoSendReplies** | **bool** |  |
**BudgetPinned** | **bool** |  |
**Confidence** | **NullableFloat32** |  |
**CreatedAt** | **string** |  |
**Currency** | **string** |  |
**CycleId** | **NullableString** |  |
**DailyBudgetMicros** | **int64** |  |
**EmailInstructions** | **NullableString** |  |
**EmailVariants** | [**[]ClusterGrowthCampaignsCampaignsInnerEmailVariantsInner**](ClusterGrowthCampaignsCampaignsInnerEmailVariantsInner.md) |  |
**ExampleClients** | **[]string** |  |
**ExcludeDe** | **bool** |  |
**ExcludeEu** | **bool** |  |
**FirstEmail** | [**NullableClusterGrowthCampaignsCampaignsInnerFirstEmail**](ClusterGrowthCampaignsCampaignsInnerFirstEmail.md) |  |
**FitLabel** | **NullableString** |  |
**GdprAckAt** | **NullableString** |  |
**GdprAckByUserId** | **NullableString** |  |
**Id** | **string** |  |
**Keywords** | **[]string** |  |
**Language** | **string** |  |
**LastLeadPassAt** | **NullableString** |  |
**Name** | **string** |  |
**NegativeCriteria** | **[]string** |  |
**OrganizationId** | **string** |  |
**PositiveCriteria** | **[]string** |  |
**ProjectId** | **string** |  |
**ProjectName** | **string** |  |
**Reach** | [**NullableClusterGrowthCampaignsCampaignsInnerReach**](ClusterGrowthCampaignsCampaignsInnerReach.md) |  |
**ReviewFirstN** | **int32** |  |
**SendingSchedule** | [**NullableClusterGrowthCampaignsCampaignsInnerSendingSchedule**](ClusterGrowthCampaignsCampaignsInnerSendingSchedule.md) |  |
**Sequence** | [**NullableClusterGrowthCampaignsCampaignsInnerSequence**](ClusterGrowthCampaignsCampaignsInnerSequence.md) |  |
**Status** | **string** |  |
**UpdatedAt** | **string** |  |
**UsedTodayMicros** | **int64** | What the campaign used of its daily budget today (UTC), in millionths of H$. |
**Who** | **map[string]interface{}** |  |
**WhyNow** | [**NullableClusterGrowthCampaignsCampaignsInnerWhyNow**](ClusterGrowthCampaignsCampaignsInnerWhyNow.md) |  |

## Methods

### NewClusterGrowthCampaignsCampaignsInner

`func NewClusterGrowthCampaignsCampaignsInner(angle NullableString, autoSendReplies bool, budgetPinned bool, confidence NullableFloat32, createdAt string, currency string, cycleId NullableString, dailyBudgetMicros int64, emailInstructions NullableString, emailVariants []ClusterGrowthCampaignsCampaignsInnerEmailVariantsInner, exampleClients []string, excludeDe bool, excludeEu bool, firstEmail NullableClusterGrowthCampaignsCampaignsInnerFirstEmail, fitLabel NullableString, gdprAckAt NullableString, gdprAckByUserId NullableString, id string, keywords []string, language string, lastLeadPassAt NullableString, name string, negativeCriteria []string, organizationId string, positiveCriteria []string, projectId string, projectName string, reach NullableClusterGrowthCampaignsCampaignsInnerReach, reviewFirstN int32, sendingSchedule NullableClusterGrowthCampaignsCampaignsInnerSendingSchedule, sequence NullableClusterGrowthCampaignsCampaignsInnerSequence, status string, updatedAt string, usedTodayMicros int64, who map[string]interface{}, whyNow NullableClusterGrowthCampaignsCampaignsInnerWhyNow, ) *ClusterGrowthCampaignsCampaignsInner`

NewClusterGrowthCampaignsCampaignsInner instantiates a new ClusterGrowthCampaignsCampaignsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewClusterGrowthCampaignsCampaignsInnerWithDefaults

`func NewClusterGrowthCampaignsCampaignsInnerWithDefaults() *ClusterGrowthCampaignsCampaignsInner`

NewClusterGrowthCampaignsCampaignsInnerWithDefaults instantiates a new ClusterGrowthCampaignsCampaignsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAngle

`func (o *ClusterGrowthCampaignsCampaignsInner) GetAngle() string`

GetAngle returns the Angle field if non-nil, zero value otherwise.

### GetAngleOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetAngleOk() (*string, bool)`

GetAngleOk returns a tuple with the Angle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAngle

`func (o *ClusterGrowthCampaignsCampaignsInner) SetAngle(v string)`

SetAngle sets Angle field to given value.


### SetAngleNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetAngleNil(b bool)`

 SetAngleNil sets the value for Angle to be an explicit nil

### UnsetAngle
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetAngle()`

UnsetAngle ensures that no value is present for Angle, not even an explicit nil
### GetAutoSendReplies

`func (o *ClusterGrowthCampaignsCampaignsInner) GetAutoSendReplies() bool`

GetAutoSendReplies returns the AutoSendReplies field if non-nil, zero value otherwise.

### GetAutoSendRepliesOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetAutoSendRepliesOk() (*bool, bool)`

GetAutoSendRepliesOk returns a tuple with the AutoSendReplies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoSendReplies

`func (o *ClusterGrowthCampaignsCampaignsInner) SetAutoSendReplies(v bool)`

SetAutoSendReplies sets AutoSendReplies field to given value.


### GetBudgetPinned

`func (o *ClusterGrowthCampaignsCampaignsInner) GetBudgetPinned() bool`

GetBudgetPinned returns the BudgetPinned field if non-nil, zero value otherwise.

### GetBudgetPinnedOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetBudgetPinnedOk() (*bool, bool)`

GetBudgetPinnedOk returns a tuple with the BudgetPinned field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBudgetPinned

`func (o *ClusterGrowthCampaignsCampaignsInner) SetBudgetPinned(v bool)`

SetBudgetPinned sets BudgetPinned field to given value.


### GetConfidence

`func (o *ClusterGrowthCampaignsCampaignsInner) GetConfidence() float32`

GetConfidence returns the Confidence field if non-nil, zero value otherwise.

### GetConfidenceOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetConfidenceOk() (*float32, bool)`

GetConfidenceOk returns a tuple with the Confidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidence

`func (o *ClusterGrowthCampaignsCampaignsInner) SetConfidence(v float32)`

SetConfidence sets Confidence field to given value.


### SetConfidenceNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetConfidenceNil(b bool)`

 SetConfidenceNil sets the value for Confidence to be an explicit nil

### UnsetConfidence
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetConfidence()`

UnsetConfidence ensures that no value is present for Confidence, not even an explicit nil
### GetCreatedAt

`func (o *ClusterGrowthCampaignsCampaignsInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ClusterGrowthCampaignsCampaignsInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCurrency

`func (o *ClusterGrowthCampaignsCampaignsInner) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *ClusterGrowthCampaignsCampaignsInner) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetCycleId

`func (o *ClusterGrowthCampaignsCampaignsInner) GetCycleId() string`

GetCycleId returns the CycleId field if non-nil, zero value otherwise.

### GetCycleIdOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetCycleIdOk() (*string, bool)`

GetCycleIdOk returns a tuple with the CycleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCycleId

`func (o *ClusterGrowthCampaignsCampaignsInner) SetCycleId(v string)`

SetCycleId sets CycleId field to given value.


### SetCycleIdNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetCycleIdNil(b bool)`

 SetCycleIdNil sets the value for CycleId to be an explicit nil

### UnsetCycleId
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetCycleId()`

UnsetCycleId ensures that no value is present for CycleId, not even an explicit nil
### GetDailyBudgetMicros

`func (o *ClusterGrowthCampaignsCampaignsInner) GetDailyBudgetMicros() int64`

GetDailyBudgetMicros returns the DailyBudgetMicros field if non-nil, zero value otherwise.

### GetDailyBudgetMicrosOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetDailyBudgetMicrosOk() (*int64, bool)`

GetDailyBudgetMicrosOk returns a tuple with the DailyBudgetMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDailyBudgetMicros

`func (o *ClusterGrowthCampaignsCampaignsInner) SetDailyBudgetMicros(v int64)`

SetDailyBudgetMicros sets DailyBudgetMicros field to given value.


### GetEmailInstructions

`func (o *ClusterGrowthCampaignsCampaignsInner) GetEmailInstructions() string`

GetEmailInstructions returns the EmailInstructions field if non-nil, zero value otherwise.

### GetEmailInstructionsOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetEmailInstructionsOk() (*string, bool)`

GetEmailInstructionsOk returns a tuple with the EmailInstructions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailInstructions

`func (o *ClusterGrowthCampaignsCampaignsInner) SetEmailInstructions(v string)`

SetEmailInstructions sets EmailInstructions field to given value.


### SetEmailInstructionsNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetEmailInstructionsNil(b bool)`

 SetEmailInstructionsNil sets the value for EmailInstructions to be an explicit nil

### UnsetEmailInstructions
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetEmailInstructions()`

UnsetEmailInstructions ensures that no value is present for EmailInstructions, not even an explicit nil
### GetEmailVariants

`func (o *ClusterGrowthCampaignsCampaignsInner) GetEmailVariants() []ClusterGrowthCampaignsCampaignsInnerEmailVariantsInner`

GetEmailVariants returns the EmailVariants field if non-nil, zero value otherwise.

### GetEmailVariantsOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetEmailVariantsOk() (*[]ClusterGrowthCampaignsCampaignsInnerEmailVariantsInner, bool)`

GetEmailVariantsOk returns a tuple with the EmailVariants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailVariants

`func (o *ClusterGrowthCampaignsCampaignsInner) SetEmailVariants(v []ClusterGrowthCampaignsCampaignsInnerEmailVariantsInner)`

SetEmailVariants sets EmailVariants field to given value.


### SetEmailVariantsNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetEmailVariantsNil(b bool)`

 SetEmailVariantsNil sets the value for EmailVariants to be an explicit nil

### UnsetEmailVariants
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetEmailVariants()`

UnsetEmailVariants ensures that no value is present for EmailVariants, not even an explicit nil
### GetExampleClients

`func (o *ClusterGrowthCampaignsCampaignsInner) GetExampleClients() []string`

GetExampleClients returns the ExampleClients field if non-nil, zero value otherwise.

### GetExampleClientsOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetExampleClientsOk() (*[]string, bool)`

GetExampleClientsOk returns a tuple with the ExampleClients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExampleClients

`func (o *ClusterGrowthCampaignsCampaignsInner) SetExampleClients(v []string)`

SetExampleClients sets ExampleClients field to given value.


### GetExcludeDe

`func (o *ClusterGrowthCampaignsCampaignsInner) GetExcludeDe() bool`

GetExcludeDe returns the ExcludeDe field if non-nil, zero value otherwise.

### GetExcludeDeOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetExcludeDeOk() (*bool, bool)`

GetExcludeDeOk returns a tuple with the ExcludeDe field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeDe

`func (o *ClusterGrowthCampaignsCampaignsInner) SetExcludeDe(v bool)`

SetExcludeDe sets ExcludeDe field to given value.


### GetExcludeEu

`func (o *ClusterGrowthCampaignsCampaignsInner) GetExcludeEu() bool`

GetExcludeEu returns the ExcludeEu field if non-nil, zero value otherwise.

### GetExcludeEuOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetExcludeEuOk() (*bool, bool)`

GetExcludeEuOk returns a tuple with the ExcludeEu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeEu

`func (o *ClusterGrowthCampaignsCampaignsInner) SetExcludeEu(v bool)`

SetExcludeEu sets ExcludeEu field to given value.


### GetFirstEmail

`func (o *ClusterGrowthCampaignsCampaignsInner) GetFirstEmail() ClusterGrowthCampaignsCampaignsInnerFirstEmail`

GetFirstEmail returns the FirstEmail field if non-nil, zero value otherwise.

### GetFirstEmailOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetFirstEmailOk() (*ClusterGrowthCampaignsCampaignsInnerFirstEmail, bool)`

GetFirstEmailOk returns a tuple with the FirstEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstEmail

`func (o *ClusterGrowthCampaignsCampaignsInner) SetFirstEmail(v ClusterGrowthCampaignsCampaignsInnerFirstEmail)`

SetFirstEmail sets FirstEmail field to given value.


### SetFirstEmailNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetFirstEmailNil(b bool)`

 SetFirstEmailNil sets the value for FirstEmail to be an explicit nil

### UnsetFirstEmail
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetFirstEmail()`

UnsetFirstEmail ensures that no value is present for FirstEmail, not even an explicit nil
### GetFitLabel

`func (o *ClusterGrowthCampaignsCampaignsInner) GetFitLabel() string`

GetFitLabel returns the FitLabel field if non-nil, zero value otherwise.

### GetFitLabelOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetFitLabelOk() (*string, bool)`

GetFitLabelOk returns a tuple with the FitLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFitLabel

`func (o *ClusterGrowthCampaignsCampaignsInner) SetFitLabel(v string)`

SetFitLabel sets FitLabel field to given value.


### SetFitLabelNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetFitLabelNil(b bool)`

 SetFitLabelNil sets the value for FitLabel to be an explicit nil

### UnsetFitLabel
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetFitLabel()`

UnsetFitLabel ensures that no value is present for FitLabel, not even an explicit nil
### GetGdprAckAt

`func (o *ClusterGrowthCampaignsCampaignsInner) GetGdprAckAt() string`

GetGdprAckAt returns the GdprAckAt field if non-nil, zero value otherwise.

### GetGdprAckAtOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetGdprAckAtOk() (*string, bool)`

GetGdprAckAtOk returns a tuple with the GdprAckAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGdprAckAt

`func (o *ClusterGrowthCampaignsCampaignsInner) SetGdprAckAt(v string)`

SetGdprAckAt sets GdprAckAt field to given value.


### SetGdprAckAtNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetGdprAckAtNil(b bool)`

 SetGdprAckAtNil sets the value for GdprAckAt to be an explicit nil

### UnsetGdprAckAt
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetGdprAckAt()`

UnsetGdprAckAt ensures that no value is present for GdprAckAt, not even an explicit nil
### GetGdprAckByUserId

`func (o *ClusterGrowthCampaignsCampaignsInner) GetGdprAckByUserId() string`

GetGdprAckByUserId returns the GdprAckByUserId field if non-nil, zero value otherwise.

### GetGdprAckByUserIdOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetGdprAckByUserIdOk() (*string, bool)`

GetGdprAckByUserIdOk returns a tuple with the GdprAckByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGdprAckByUserId

`func (o *ClusterGrowthCampaignsCampaignsInner) SetGdprAckByUserId(v string)`

SetGdprAckByUserId sets GdprAckByUserId field to given value.


### SetGdprAckByUserIdNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetGdprAckByUserIdNil(b bool)`

 SetGdprAckByUserIdNil sets the value for GdprAckByUserId to be an explicit nil

### UnsetGdprAckByUserId
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetGdprAckByUserId()`

UnsetGdprAckByUserId ensures that no value is present for GdprAckByUserId, not even an explicit nil
### GetId

`func (o *ClusterGrowthCampaignsCampaignsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ClusterGrowthCampaignsCampaignsInner) SetId(v string)`

SetId sets Id field to given value.


### GetKeywords

`func (o *ClusterGrowthCampaignsCampaignsInner) GetKeywords() []string`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetKeywordsOk() (*[]string, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *ClusterGrowthCampaignsCampaignsInner) SetKeywords(v []string)`

SetKeywords sets Keywords field to given value.


### GetLanguage

`func (o *ClusterGrowthCampaignsCampaignsInner) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *ClusterGrowthCampaignsCampaignsInner) SetLanguage(v string)`

SetLanguage sets Language field to given value.


### GetLastLeadPassAt

`func (o *ClusterGrowthCampaignsCampaignsInner) GetLastLeadPassAt() string`

GetLastLeadPassAt returns the LastLeadPassAt field if non-nil, zero value otherwise.

### GetLastLeadPassAtOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetLastLeadPassAtOk() (*string, bool)`

GetLastLeadPassAtOk returns a tuple with the LastLeadPassAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastLeadPassAt

`func (o *ClusterGrowthCampaignsCampaignsInner) SetLastLeadPassAt(v string)`

SetLastLeadPassAt sets LastLeadPassAt field to given value.


### SetLastLeadPassAtNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetLastLeadPassAtNil(b bool)`

 SetLastLeadPassAtNil sets the value for LastLeadPassAt to be an explicit nil

### UnsetLastLeadPassAt
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetLastLeadPassAt()`

UnsetLastLeadPassAt ensures that no value is present for LastLeadPassAt, not even an explicit nil
### GetName

`func (o *ClusterGrowthCampaignsCampaignsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterGrowthCampaignsCampaignsInner) SetName(v string)`

SetName sets Name field to given value.


### GetNegativeCriteria

`func (o *ClusterGrowthCampaignsCampaignsInner) GetNegativeCriteria() []string`

GetNegativeCriteria returns the NegativeCriteria field if non-nil, zero value otherwise.

### GetNegativeCriteriaOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetNegativeCriteriaOk() (*[]string, bool)`

GetNegativeCriteriaOk returns a tuple with the NegativeCriteria field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNegativeCriteria

`func (o *ClusterGrowthCampaignsCampaignsInner) SetNegativeCriteria(v []string)`

SetNegativeCriteria sets NegativeCriteria field to given value.


### GetOrganizationId

`func (o *ClusterGrowthCampaignsCampaignsInner) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ClusterGrowthCampaignsCampaignsInner) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetPositiveCriteria

`func (o *ClusterGrowthCampaignsCampaignsInner) GetPositiveCriteria() []string`

GetPositiveCriteria returns the PositiveCriteria field if non-nil, zero value otherwise.

### GetPositiveCriteriaOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetPositiveCriteriaOk() (*[]string, bool)`

GetPositiveCriteriaOk returns a tuple with the PositiveCriteria field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPositiveCriteria

`func (o *ClusterGrowthCampaignsCampaignsInner) SetPositiveCriteria(v []string)`

SetPositiveCriteria sets PositiveCriteria field to given value.


### GetProjectId

`func (o *ClusterGrowthCampaignsCampaignsInner) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ClusterGrowthCampaignsCampaignsInner) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetProjectName

`func (o *ClusterGrowthCampaignsCampaignsInner) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *ClusterGrowthCampaignsCampaignsInner) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### GetReach

`func (o *ClusterGrowthCampaignsCampaignsInner) GetReach() ClusterGrowthCampaignsCampaignsInnerReach`

GetReach returns the Reach field if non-nil, zero value otherwise.

### GetReachOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetReachOk() (*ClusterGrowthCampaignsCampaignsInnerReach, bool)`

GetReachOk returns a tuple with the Reach field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReach

`func (o *ClusterGrowthCampaignsCampaignsInner) SetReach(v ClusterGrowthCampaignsCampaignsInnerReach)`

SetReach sets Reach field to given value.


### SetReachNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetReachNil(b bool)`

 SetReachNil sets the value for Reach to be an explicit nil

### UnsetReach
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetReach()`

UnsetReach ensures that no value is present for Reach, not even an explicit nil
### GetReviewFirstN

`func (o *ClusterGrowthCampaignsCampaignsInner) GetReviewFirstN() int32`

GetReviewFirstN returns the ReviewFirstN field if non-nil, zero value otherwise.

### GetReviewFirstNOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetReviewFirstNOk() (*int32, bool)`

GetReviewFirstNOk returns a tuple with the ReviewFirstN field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewFirstN

`func (o *ClusterGrowthCampaignsCampaignsInner) SetReviewFirstN(v int32)`

SetReviewFirstN sets ReviewFirstN field to given value.


### GetSendingSchedule

`func (o *ClusterGrowthCampaignsCampaignsInner) GetSendingSchedule() ClusterGrowthCampaignsCampaignsInnerSendingSchedule`

GetSendingSchedule returns the SendingSchedule field if non-nil, zero value otherwise.

### GetSendingScheduleOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetSendingScheduleOk() (*ClusterGrowthCampaignsCampaignsInnerSendingSchedule, bool)`

GetSendingScheduleOk returns a tuple with the SendingSchedule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSendingSchedule

`func (o *ClusterGrowthCampaignsCampaignsInner) SetSendingSchedule(v ClusterGrowthCampaignsCampaignsInnerSendingSchedule)`

SetSendingSchedule sets SendingSchedule field to given value.


### SetSendingScheduleNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetSendingScheduleNil(b bool)`

 SetSendingScheduleNil sets the value for SendingSchedule to be an explicit nil

### UnsetSendingSchedule
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetSendingSchedule()`

UnsetSendingSchedule ensures that no value is present for SendingSchedule, not even an explicit nil
### GetSequence

`func (o *ClusterGrowthCampaignsCampaignsInner) GetSequence() ClusterGrowthCampaignsCampaignsInnerSequence`

GetSequence returns the Sequence field if non-nil, zero value otherwise.

### GetSequenceOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetSequenceOk() (*ClusterGrowthCampaignsCampaignsInnerSequence, bool)`

GetSequenceOk returns a tuple with the Sequence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSequence

`func (o *ClusterGrowthCampaignsCampaignsInner) SetSequence(v ClusterGrowthCampaignsCampaignsInnerSequence)`

SetSequence sets Sequence field to given value.


### SetSequenceNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetSequenceNil(b bool)`

 SetSequenceNil sets the value for Sequence to be an explicit nil

### UnsetSequence
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetSequence()`

UnsetSequence ensures that no value is present for Sequence, not even an explicit nil
### GetStatus

`func (o *ClusterGrowthCampaignsCampaignsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ClusterGrowthCampaignsCampaignsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetUpdatedAt

`func (o *ClusterGrowthCampaignsCampaignsInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ClusterGrowthCampaignsCampaignsInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetUsedTodayMicros

`func (o *ClusterGrowthCampaignsCampaignsInner) GetUsedTodayMicros() int64`

GetUsedTodayMicros returns the UsedTodayMicros field if non-nil, zero value otherwise.

### GetUsedTodayMicrosOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetUsedTodayMicrosOk() (*int64, bool)`

GetUsedTodayMicrosOk returns a tuple with the UsedTodayMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedTodayMicros

`func (o *ClusterGrowthCampaignsCampaignsInner) SetUsedTodayMicros(v int64)`

SetUsedTodayMicros sets UsedTodayMicros field to given value.


### GetWho

`func (o *ClusterGrowthCampaignsCampaignsInner) GetWho() map[string]interface{}`

GetWho returns the Who field if non-nil, zero value otherwise.

### GetWhoOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetWhoOk() (*map[string]interface{}, bool)`

GetWhoOk returns a tuple with the Who field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWho

`func (o *ClusterGrowthCampaignsCampaignsInner) SetWho(v map[string]interface{})`

SetWho sets Who field to given value.


### GetWhyNow

`func (o *ClusterGrowthCampaignsCampaignsInner) GetWhyNow() ClusterGrowthCampaignsCampaignsInnerWhyNow`

GetWhyNow returns the WhyNow field if non-nil, zero value otherwise.

### GetWhyNowOk

`func (o *ClusterGrowthCampaignsCampaignsInner) GetWhyNowOk() (*ClusterGrowthCampaignsCampaignsInnerWhyNow, bool)`

GetWhyNowOk returns a tuple with the WhyNow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhyNow

`func (o *ClusterGrowthCampaignsCampaignsInner) SetWhyNow(v ClusterGrowthCampaignsCampaignsInnerWhyNow)`

SetWhyNow sets WhyNow field to given value.


### SetWhyNowNil

`func (o *ClusterGrowthCampaignsCampaignsInner) SetWhyNowNil(b bool)`

 SetWhyNowNil sets the value for WhyNow to be an explicit nil

### UnsetWhyNow
`func (o *ClusterGrowthCampaignsCampaignsInner) UnsetWhyNow()`

UnsetWhyNow ensures that no value is present for WhyNow, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


