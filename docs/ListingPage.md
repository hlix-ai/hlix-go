# ListingPage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Listings** | [**[]AgentMatchesMatchesInner**](AgentMatchesMatchesInner.md) |  |
**Next** | **NullableString** |  |

## Methods

### NewListingPage

`func NewListingPage(listings []AgentMatchesMatchesInner, next NullableString, ) *ListingPage`

NewListingPage instantiates a new ListingPage object
This constructor sets required properties and applies declared defaults.
Its arguments change when the model's required properties change.

### NewListingPageWithDefaults

`func NewListingPageWithDefaults() *ListingPage`

NewListingPageWithDefaults instantiates a new ListingPage object
This constructor applies declared defaults. It does not ensure required properties are set.

### GetListings

`func (o *ListingPage) GetListings() []AgentMatchesMatchesInner`

GetListings returns the Listings field if non-nil, zero value otherwise.

### GetListingsOk

`func (o *ListingPage) GetListingsOk() (*[]AgentMatchesMatchesInner, bool)`

GetListingsOk returns a tuple with the Listings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetListings

`func (o *ListingPage) SetListings(v []AgentMatchesMatchesInner)`

SetListings sets Listings field to given value.


### GetNext

`func (o *ListingPage) GetNext() string`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *ListingPage) GetNextOk() (*string, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *ListingPage) SetNext(v string)`

SetNext sets Next field to given value.


### SetNextNil

`func (o *ListingPage) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *ListingPage) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


