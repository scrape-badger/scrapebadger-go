# KayakHotelSearch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**Destination** | [**KayakPlaceRef**](KayakPlaceRef.md) |  | 
**CheckIn** | **string** |  | 
**CheckOut** | **string** |  | 
**Nights** | **int64** | Nights of the stay. | 
**Complete** | **bool** |  | 
**TotalResults** | **int64** | Results of the search before filters. | 
**FilteredResults** | **int64** | Results left by the filters. | 
**Page** | **int64** | The page, from 1. | 
**Hotels** | [**[]KayakHotel**](KayakHotel.md) |  | 
**Filters** | [**KayakHotelFilters**](KayakHotelFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. | 
**Url** | **string** | The same page on Kayak. | 

## Methods

### NewKayakHotelSearch

`func NewKayakHotelSearch(market string, currency string, destination KayakPlaceRef, checkIn string, checkOut string, nights int64, complete bool, totalResults int64, filteredResults int64, page int64, hotels []KayakHotel, filters KayakHotelFilters, url string, ) *KayakHotelSearch`

NewKayakHotelSearch instantiates a new KayakHotelSearch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakHotelSearchWithDefaults

`func NewKayakHotelSearchWithDefaults() *KayakHotelSearch`

NewKayakHotelSearchWithDefaults instantiates a new KayakHotelSearch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakHotelSearch) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakHotelSearch) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakHotelSearch) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetCurrency

`func (o *KayakHotelSearch) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakHotelSearch) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakHotelSearch) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetDestination

`func (o *KayakHotelSearch) GetDestination() KayakPlaceRef`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *KayakHotelSearch) GetDestinationOk() (*KayakPlaceRef, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *KayakHotelSearch) SetDestination(v KayakPlaceRef)`

SetDestination sets Destination field to given value.


### GetCheckIn

`func (o *KayakHotelSearch) GetCheckIn() string`

GetCheckIn returns the CheckIn field if non-nil, zero value otherwise.

### GetCheckInOk

`func (o *KayakHotelSearch) GetCheckInOk() (*string, bool)`

GetCheckInOk returns a tuple with the CheckIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckIn

`func (o *KayakHotelSearch) SetCheckIn(v string)`

SetCheckIn sets CheckIn field to given value.


### GetCheckOut

`func (o *KayakHotelSearch) GetCheckOut() string`

GetCheckOut returns the CheckOut field if non-nil, zero value otherwise.

### GetCheckOutOk

`func (o *KayakHotelSearch) GetCheckOutOk() (*string, bool)`

GetCheckOutOk returns a tuple with the CheckOut field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckOut

`func (o *KayakHotelSearch) SetCheckOut(v string)`

SetCheckOut sets CheckOut field to given value.


### GetNights

`func (o *KayakHotelSearch) GetNights() int64`

GetNights returns the Nights field if non-nil, zero value otherwise.

### GetNightsOk

`func (o *KayakHotelSearch) GetNightsOk() (*int64, bool)`

GetNightsOk returns a tuple with the Nights field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNights

`func (o *KayakHotelSearch) SetNights(v int64)`

SetNights sets Nights field to given value.


### GetComplete

`func (o *KayakHotelSearch) GetComplete() bool`

GetComplete returns the Complete field if non-nil, zero value otherwise.

### GetCompleteOk

`func (o *KayakHotelSearch) GetCompleteOk() (*bool, bool)`

GetCompleteOk returns a tuple with the Complete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComplete

`func (o *KayakHotelSearch) SetComplete(v bool)`

SetComplete sets Complete field to given value.


### GetTotalResults

`func (o *KayakHotelSearch) GetTotalResults() int64`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *KayakHotelSearch) GetTotalResultsOk() (*int64, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *KayakHotelSearch) SetTotalResults(v int64)`

SetTotalResults sets TotalResults field to given value.


### GetFilteredResults

`func (o *KayakHotelSearch) GetFilteredResults() int64`

GetFilteredResults returns the FilteredResults field if non-nil, zero value otherwise.

### GetFilteredResultsOk

`func (o *KayakHotelSearch) GetFilteredResultsOk() (*int64, bool)`

GetFilteredResultsOk returns a tuple with the FilteredResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilteredResults

`func (o *KayakHotelSearch) SetFilteredResults(v int64)`

SetFilteredResults sets FilteredResults field to given value.


### GetPage

`func (o *KayakHotelSearch) GetPage() int64`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *KayakHotelSearch) GetPageOk() (*int64, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *KayakHotelSearch) SetPage(v int64)`

SetPage sets Page field to given value.


### GetHotels

`func (o *KayakHotelSearch) GetHotels() []KayakHotel`

GetHotels returns the Hotels field if non-nil, zero value otherwise.

### GetHotelsOk

`func (o *KayakHotelSearch) GetHotelsOk() (*[]KayakHotel, bool)`

GetHotelsOk returns a tuple with the Hotels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHotels

`func (o *KayakHotelSearch) SetHotels(v []KayakHotel)`

SetHotels sets Hotels field to given value.


### GetFilters

`func (o *KayakHotelSearch) GetFilters() KayakHotelFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *KayakHotelSearch) GetFiltersOk() (*KayakHotelFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *KayakHotelSearch) SetFilters(v KayakHotelFilters)`

SetFilters sets Filters field to given value.


### GetUrl

`func (o *KayakHotelSearch) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *KayakHotelSearch) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *KayakHotelSearch) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


