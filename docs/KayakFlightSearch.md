# KayakFlightSearch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**TripType** | **string** |  | 
**Legs** | [**[]KayakSearchedLeg**](KayakSearchedLeg.md) | The directions of the trip, in order. | 
**Passengers** | [**KayakPassengers**](KayakPassengers.md) | The travelers Kayak searched for. | 
**PriceBasis** | **string** | What &#x60;price&#x60; counts: &#x60;per_person&#x60;, or &#x60;total&#x60; for all travelers, which Kayak uses when a lap infant travels. | 
**PriceTrend** | **NullableString** | Kayak&#39;s advice: buy, wait or undecided; null without one. | 
**Complete** | **bool** | False when Kayak was still adding flights at the time limit (&#x60;max_wait&#x60;). | 
**TotalResults** | **int64** | Results of the search before filters. | 
**FilteredResults** | **int64** | Results left by the filters. | 
**Page** | **int64** | The page, from 1. | 
**Limit** | **int64** |  | 
**PriceSummary** | [**KayakPriceSummary**](KayakPriceSummary.md) |  | 
**Flights** | [**[]KayakFlight**](KayakFlight.md) |  | 
**Filters** | [**KayakFlightFilters**](KayakFlightFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. | 
**Url** | **string** | The same page on Kayak. | 

## Methods

### NewKayakFlightSearch

`func NewKayakFlightSearch(market string, currency string, tripType string, legs []KayakSearchedLeg, passengers KayakPassengers, priceBasis string, priceTrend NullableString, complete bool, totalResults int64, filteredResults int64, page int64, limit int64, priceSummary KayakPriceSummary, flights []KayakFlight, filters KayakFlightFilters, url string, ) *KayakFlightSearch`

NewKayakFlightSearch instantiates a new KayakFlightSearch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakFlightSearchWithDefaults

`func NewKayakFlightSearchWithDefaults() *KayakFlightSearch`

NewKayakFlightSearchWithDefaults instantiates a new KayakFlightSearch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakFlightSearch) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakFlightSearch) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakFlightSearch) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetCurrency

`func (o *KayakFlightSearch) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakFlightSearch) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakFlightSearch) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetTripType

`func (o *KayakFlightSearch) GetTripType() string`

GetTripType returns the TripType field if non-nil, zero value otherwise.

### GetTripTypeOk

`func (o *KayakFlightSearch) GetTripTypeOk() (*string, bool)`

GetTripTypeOk returns a tuple with the TripType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTripType

`func (o *KayakFlightSearch) SetTripType(v string)`

SetTripType sets TripType field to given value.


### GetLegs

`func (o *KayakFlightSearch) GetLegs() []KayakSearchedLeg`

GetLegs returns the Legs field if non-nil, zero value otherwise.

### GetLegsOk

`func (o *KayakFlightSearch) GetLegsOk() (*[]KayakSearchedLeg, bool)`

GetLegsOk returns a tuple with the Legs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegs

`func (o *KayakFlightSearch) SetLegs(v []KayakSearchedLeg)`

SetLegs sets Legs field to given value.


### GetPassengers

`func (o *KayakFlightSearch) GetPassengers() KayakPassengers`

GetPassengers returns the Passengers field if non-nil, zero value otherwise.

### GetPassengersOk

`func (o *KayakFlightSearch) GetPassengersOk() (*KayakPassengers, bool)`

GetPassengersOk returns a tuple with the Passengers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassengers

`func (o *KayakFlightSearch) SetPassengers(v KayakPassengers)`

SetPassengers sets Passengers field to given value.


### GetPriceBasis

`func (o *KayakFlightSearch) GetPriceBasis() string`

GetPriceBasis returns the PriceBasis field if non-nil, zero value otherwise.

### GetPriceBasisOk

`func (o *KayakFlightSearch) GetPriceBasisOk() (*string, bool)`

GetPriceBasisOk returns a tuple with the PriceBasis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriceBasis

`func (o *KayakFlightSearch) SetPriceBasis(v string)`

SetPriceBasis sets PriceBasis field to given value.


### GetPriceTrend

`func (o *KayakFlightSearch) GetPriceTrend() string`

GetPriceTrend returns the PriceTrend field if non-nil, zero value otherwise.

### GetPriceTrendOk

`func (o *KayakFlightSearch) GetPriceTrendOk() (*string, bool)`

GetPriceTrendOk returns a tuple with the PriceTrend field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriceTrend

`func (o *KayakFlightSearch) SetPriceTrend(v string)`

SetPriceTrend sets PriceTrend field to given value.


### SetPriceTrendNil

`func (o *KayakFlightSearch) SetPriceTrendNil(b bool)`

 SetPriceTrendNil sets the value for PriceTrend to be an explicit nil

### UnsetPriceTrend
`func (o *KayakFlightSearch) UnsetPriceTrend()`

UnsetPriceTrend ensures that no value is present for PriceTrend, not even an explicit nil
### GetComplete

`func (o *KayakFlightSearch) GetComplete() bool`

GetComplete returns the Complete field if non-nil, zero value otherwise.

### GetCompleteOk

`func (o *KayakFlightSearch) GetCompleteOk() (*bool, bool)`

GetCompleteOk returns a tuple with the Complete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComplete

`func (o *KayakFlightSearch) SetComplete(v bool)`

SetComplete sets Complete field to given value.


### GetTotalResults

`func (o *KayakFlightSearch) GetTotalResults() int64`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *KayakFlightSearch) GetTotalResultsOk() (*int64, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *KayakFlightSearch) SetTotalResults(v int64)`

SetTotalResults sets TotalResults field to given value.


### GetFilteredResults

`func (o *KayakFlightSearch) GetFilteredResults() int64`

GetFilteredResults returns the FilteredResults field if non-nil, zero value otherwise.

### GetFilteredResultsOk

`func (o *KayakFlightSearch) GetFilteredResultsOk() (*int64, bool)`

GetFilteredResultsOk returns a tuple with the FilteredResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilteredResults

`func (o *KayakFlightSearch) SetFilteredResults(v int64)`

SetFilteredResults sets FilteredResults field to given value.


### GetPage

`func (o *KayakFlightSearch) GetPage() int64`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *KayakFlightSearch) GetPageOk() (*int64, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *KayakFlightSearch) SetPage(v int64)`

SetPage sets Page field to given value.


### GetLimit

`func (o *KayakFlightSearch) GetLimit() int64`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *KayakFlightSearch) GetLimitOk() (*int64, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *KayakFlightSearch) SetLimit(v int64)`

SetLimit sets Limit field to given value.


### GetPriceSummary

`func (o *KayakFlightSearch) GetPriceSummary() KayakPriceSummary`

GetPriceSummary returns the PriceSummary field if non-nil, zero value otherwise.

### GetPriceSummaryOk

`func (o *KayakFlightSearch) GetPriceSummaryOk() (*KayakPriceSummary, bool)`

GetPriceSummaryOk returns a tuple with the PriceSummary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriceSummary

`func (o *KayakFlightSearch) SetPriceSummary(v KayakPriceSummary)`

SetPriceSummary sets PriceSummary field to given value.


### GetFlights

`func (o *KayakFlightSearch) GetFlights() []KayakFlight`

GetFlights returns the Flights field if non-nil, zero value otherwise.

### GetFlightsOk

`func (o *KayakFlightSearch) GetFlightsOk() (*[]KayakFlight, bool)`

GetFlightsOk returns a tuple with the Flights field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlights

`func (o *KayakFlightSearch) SetFlights(v []KayakFlight)`

SetFlights sets Flights field to given value.


### GetFilters

`func (o *KayakFlightSearch) GetFilters() KayakFlightFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *KayakFlightSearch) GetFiltersOk() (*KayakFlightFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *KayakFlightSearch) SetFilters(v KayakFlightFilters)`

SetFilters sets Filters field to given value.


### GetUrl

`func (o *KayakFlightSearch) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *KayakFlightSearch) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *KayakFlightSearch) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


