# IngestSpans

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MaxGapSec** | Pointer to **int32** |  | [optional]
**MaxSpanSec** | Pointer to **int32** |  | [optional]
**Spans** | [**[]IngestSpansSpansInner**](IngestSpansSpansInner.md) |  |

## Methods

### NewIngestSpans

`func NewIngestSpans(spans []IngestSpansSpansInner, ) *IngestSpans`

NewIngestSpans instantiates a new IngestSpans object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewIngestSpansWithDefaults

`func NewIngestSpansWithDefaults() *IngestSpans`

NewIngestSpansWithDefaults instantiates a new IngestSpans object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetMaxGapSec

`func (o *IngestSpans) GetMaxGapSec() int32`

GetMaxGapSec returns the MaxGapSec field if non-nil, zero value otherwise.

### GetMaxGapSecOk

`func (o *IngestSpans) GetMaxGapSecOk() (*int32, bool)`

GetMaxGapSecOk returns a tuple with the MaxGapSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxGapSec

`func (o *IngestSpans) SetMaxGapSec(v int32)`

SetMaxGapSec sets MaxGapSec field to given value.

### HasMaxGapSec

`func (o *IngestSpans) HasMaxGapSec() bool`

HasMaxGapSec returns a boolean if a field has been set.

### GetMaxSpanSec

`func (o *IngestSpans) GetMaxSpanSec() int32`

GetMaxSpanSec returns the MaxSpanSec field if non-nil, zero value otherwise.

### GetMaxSpanSecOk

`func (o *IngestSpans) GetMaxSpanSecOk() (*int32, bool)`

GetMaxSpanSecOk returns a tuple with the MaxSpanSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxSpanSec

`func (o *IngestSpans) SetMaxSpanSec(v int32)`

SetMaxSpanSec sets MaxSpanSec field to given value.

### HasMaxSpanSec

`func (o *IngestSpans) HasMaxSpanSec() bool`

HasMaxSpanSec returns a boolean if a field has been set.

### GetSpans

`func (o *IngestSpans) GetSpans() []IngestSpansSpansInner`

GetSpans returns the Spans field if non-nil, zero value otherwise.

### GetSpansOk

`func (o *IngestSpans) GetSpansOk() (*[]IngestSpansSpansInner, bool)`

GetSpansOk returns a tuple with the Spans field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpans

`func (o *IngestSpans) SetSpans(v []IngestSpansSpansInner)`

SetSpans sets Spans field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


