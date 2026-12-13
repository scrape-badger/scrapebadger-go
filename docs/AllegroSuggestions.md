# AllegroSuggestions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** |  | 
**Query** | **string** |  | 
**Suggestions** | [**[]AllegroSuggestion**](AllegroSuggestion.md) |  | 

## Methods

### NewAllegroSuggestions

`func NewAllegroSuggestions(market string, query string, suggestions []AllegroSuggestion, ) *AllegroSuggestions`

NewAllegroSuggestions instantiates a new AllegroSuggestions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroSuggestionsWithDefaults

`func NewAllegroSuggestionsWithDefaults() *AllegroSuggestions`

NewAllegroSuggestionsWithDefaults instantiates a new AllegroSuggestions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *AllegroSuggestions) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *AllegroSuggestions) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *AllegroSuggestions) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetQuery

`func (o *AllegroSuggestions) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *AllegroSuggestions) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *AllegroSuggestions) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetSuggestions

`func (o *AllegroSuggestions) GetSuggestions() []AllegroSuggestion`

GetSuggestions returns the Suggestions field if non-nil, zero value otherwise.

### GetSuggestionsOk

`func (o *AllegroSuggestions) GetSuggestionsOk() (*[]AllegroSuggestion, bool)`

GetSuggestionsOk returns a tuple with the Suggestions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuggestions

`func (o *AllegroSuggestions) SetSuggestions(v []AllegroSuggestion)`

SetSuggestions sets Suggestions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


