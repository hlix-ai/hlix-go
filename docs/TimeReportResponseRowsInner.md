# TimeReportResponseRowsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AmountMicros** | **int64** |  |
**BillableSec** | **int32** |  |
**BillingMode** | Pointer to **string** |  | [optional]
**Children** | [**[]TimeReportResponseRowsInnerChildrenInner**](TimeReportResponseRowsInnerChildrenInner.md) |  |
**Color** | Pointer to **string** |  | [optional]
**DraftCount** | **int32** |  |
**EntriesCount** | **int32** |  |
**Id** | **string** |  |
**Label** | **string** |  |
**NonBillableSec** | **int32** |  |
**Sublabel** | **string** |  |

## Methods

### NewTimeReportResponseRowsInner

`func NewTimeReportResponseRowsInner(amountMicros int64, billableSec int32, children []TimeReportResponseRowsInnerChildrenInner, draftCount int32, entriesCount int32, id string, label string, nonBillableSec int32, sublabel string, ) *TimeReportResponseRowsInner`

NewTimeReportResponseRowsInner instantiates a new TimeReportResponseRowsInner object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewTimeReportResponseRowsInnerWithDefaults

`func NewTimeReportResponseRowsInnerWithDefaults() *TimeReportResponseRowsInner`

NewTimeReportResponseRowsInnerWithDefaults instantiates a new TimeReportResponseRowsInner object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetAmountMicros

`func (o *TimeReportResponseRowsInner) GetAmountMicros() int64`

GetAmountMicros returns the AmountMicros field if non-nil, zero value otherwise.

### GetAmountMicrosOk

`func (o *TimeReportResponseRowsInner) GetAmountMicrosOk() (*int64, bool)`

GetAmountMicrosOk returns a tuple with the AmountMicros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmountMicros

`func (o *TimeReportResponseRowsInner) SetAmountMicros(v int64)`

SetAmountMicros sets AmountMicros field to given value.


### GetBillableSec

`func (o *TimeReportResponseRowsInner) GetBillableSec() int32`

GetBillableSec returns the BillableSec field if non-nil, zero value otherwise.

### GetBillableSecOk

`func (o *TimeReportResponseRowsInner) GetBillableSecOk() (*int32, bool)`

GetBillableSecOk returns a tuple with the BillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillableSec

`func (o *TimeReportResponseRowsInner) SetBillableSec(v int32)`

SetBillableSec sets BillableSec field to given value.


### GetBillingMode

`func (o *TimeReportResponseRowsInner) GetBillingMode() string`

GetBillingMode returns the BillingMode field if non-nil, zero value otherwise.

### GetBillingModeOk

`func (o *TimeReportResponseRowsInner) GetBillingModeOk() (*string, bool)`

GetBillingModeOk returns a tuple with the BillingMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillingMode

`func (o *TimeReportResponseRowsInner) SetBillingMode(v string)`

SetBillingMode sets BillingMode field to given value.

### HasBillingMode

`func (o *TimeReportResponseRowsInner) HasBillingMode() bool`

HasBillingMode returns a boolean if a field has been set.

### GetChildren

`func (o *TimeReportResponseRowsInner) GetChildren() []TimeReportResponseRowsInnerChildrenInner`

GetChildren returns the Children field if non-nil, zero value otherwise.

### GetChildrenOk

`func (o *TimeReportResponseRowsInner) GetChildrenOk() (*[]TimeReportResponseRowsInnerChildrenInner, bool)`

GetChildrenOk returns a tuple with the Children field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChildren

`func (o *TimeReportResponseRowsInner) SetChildren(v []TimeReportResponseRowsInnerChildrenInner)`

SetChildren sets Children field to given value.


### GetColor

`func (o *TimeReportResponseRowsInner) GetColor() string`

GetColor returns the Color field if non-nil, zero value otherwise.

### GetColorOk

`func (o *TimeReportResponseRowsInner) GetColorOk() (*string, bool)`

GetColorOk returns a tuple with the Color field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColor

`func (o *TimeReportResponseRowsInner) SetColor(v string)`

SetColor sets Color field to given value.

### HasColor

`func (o *TimeReportResponseRowsInner) HasColor() bool`

HasColor returns a boolean if a field has been set.

### GetDraftCount

`func (o *TimeReportResponseRowsInner) GetDraftCount() int32`

GetDraftCount returns the DraftCount field if non-nil, zero value otherwise.

### GetDraftCountOk

`func (o *TimeReportResponseRowsInner) GetDraftCountOk() (*int32, bool)`

GetDraftCountOk returns a tuple with the DraftCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraftCount

`func (o *TimeReportResponseRowsInner) SetDraftCount(v int32)`

SetDraftCount sets DraftCount field to given value.


### GetEntriesCount

`func (o *TimeReportResponseRowsInner) GetEntriesCount() int32`

GetEntriesCount returns the EntriesCount field if non-nil, zero value otherwise.

### GetEntriesCountOk

`func (o *TimeReportResponseRowsInner) GetEntriesCountOk() (*int32, bool)`

GetEntriesCountOk returns a tuple with the EntriesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntriesCount

`func (o *TimeReportResponseRowsInner) SetEntriesCount(v int32)`

SetEntriesCount sets EntriesCount field to given value.


### GetId

`func (o *TimeReportResponseRowsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *TimeReportResponseRowsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *TimeReportResponseRowsInner) SetId(v string)`

SetId sets Id field to given value.


### GetLabel

`func (o *TimeReportResponseRowsInner) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *TimeReportResponseRowsInner) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *TimeReportResponseRowsInner) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetNonBillableSec

`func (o *TimeReportResponseRowsInner) GetNonBillableSec() int32`

GetNonBillableSec returns the NonBillableSec field if non-nil, zero value otherwise.

### GetNonBillableSecOk

`func (o *TimeReportResponseRowsInner) GetNonBillableSecOk() (*int32, bool)`

GetNonBillableSecOk returns a tuple with the NonBillableSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNonBillableSec

`func (o *TimeReportResponseRowsInner) SetNonBillableSec(v int32)`

SetNonBillableSec sets NonBillableSec field to given value.


### GetSublabel

`func (o *TimeReportResponseRowsInner) GetSublabel() string`

GetSublabel returns the Sublabel field if non-nil, zero value otherwise.

### GetSublabelOk

`func (o *TimeReportResponseRowsInner) GetSublabelOk() (*string, bool)`

GetSublabelOk returns a tuple with the Sublabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSublabel

`func (o *TimeReportResponseRowsInner) SetSublabel(v string)`

SetSublabel sets Sublabel field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


