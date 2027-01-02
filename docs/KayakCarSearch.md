# KayakCarSearch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**PickUp** | [**KayakPlaceRef**](KayakPlaceRef.md) |  | 
**DropOff** | [**KayakPlaceRef**](KayakPlaceRef.md) |  | 
**PickUpAt** | **string** |  | 
**DropOffAt** | **string** |  | 
**Days** | **int64** | Days of the rental. | 
**Complete** | **bool** |  | 
**TotalResults** | **int64** | Results of the search before filters. | 
**FilteredResults** | **int64** | Results left by the filters. | 
**Page** | **int64** | The page, from 1. | 
**Limit** | **int64** |  | 
**Cars** | [**[]KayakCar**](KayakCar.md) |  | 
**Filters** | [**KayakCarFilters**](KayakCarFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. | 
**Url** | **string** | The same page on Kayak. | 

## Methods

### NewKayakCarSearch

`func NewKayakCarSearch(market string, currency string, pickUp KayakPlaceRef, dropOff KayakPlaceRef, pickUpAt string, dropOffAt string, days int64, complete bool, totalResults int64, filteredResults int64, page int64, limit int64, cars []KayakCar, filters KayakCarFilters, url string, ) *KayakCarSearch`

NewKayakCarSearch instantiates a new KayakCarSearch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakCarSearchWithDefaults

`func NewKayakCarSearchWithDefaults() *KayakCarSearch`

NewKayakCarSearchWithDefaults instantiates a new KayakCarSearch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakCarSearch) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakCarSearch) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakCarSearch) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetCurrency

`func (o *KayakCarSearch) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakCarSearch) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakCarSearch) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetPickUp

`func (o *KayakCarSearch) GetPickUp() KayakPlaceRef`

GetPickUp returns the PickUp field if non-nil, zero value otherwise.

### GetPickUpOk

`func (o *KayakCarSearch) GetPickUpOk() (*KayakPlaceRef, bool)`

GetPickUpOk returns a tuple with the PickUp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPickUp

`func (o *KayakCarSearch) SetPickUp(v KayakPlaceRef)`

SetPickUp sets PickUp field to given value.


### GetDropOff

`func (o *KayakCarSearch) GetDropOff() KayakPlaceRef`

GetDropOff returns the DropOff field if non-nil, zero value otherwise.

### GetDropOffOk

`func (o *KayakCarSearch) GetDropOffOk() (*KayakPlaceRef, bool)`

GetDropOffOk returns a tuple with the DropOff field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDropOff

`func (o *KayakCarSearch) SetDropOff(v KayakPlaceRef)`

SetDropOff sets DropOff field to given value.


### GetPickUpAt

`func (o *KayakCarSearch) GetPickUpAt() string`

GetPickUpAt returns the PickUpAt field if non-nil, zero value otherwise.

### GetPickUpAtOk

`func (o *KayakCarSearch) GetPickUpAtOk() (*string, bool)`

GetPickUpAtOk returns a tuple with the PickUpAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPickUpAt

`func (o *KayakCarSearch) SetPickUpAt(v string)`

SetPickUpAt sets PickUpAt field to given value.


### GetDropOffAt

`func (o *KayakCarSearch) GetDropOffAt() string`

GetDropOffAt returns the DropOffAt field if non-nil, zero value otherwise.

### GetDropOffAtOk

`func (o *KayakCarSearch) GetDropOffAtOk() (*string, bool)`

GetDropOffAtOk returns a tuple with the DropOffAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDropOffAt

`func (o *KayakCarSearch) SetDropOffAt(v string)`

SetDropOffAt sets DropOffAt field to given value.


### GetDays

`func (o *KayakCarSearch) GetDays() int64`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *KayakCarSearch) GetDaysOk() (*int64, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *KayakCarSearch) SetDays(v int64)`

SetDays sets Days field to given value.


### GetComplete

`func (o *KayakCarSearch) GetComplete() bool`

GetComplete returns the Complete field if non-nil, zero value otherwise.

### GetCompleteOk

`func (o *KayakCarSearch) GetCompleteOk() (*bool, bool)`

GetCompleteOk returns a tuple with the Complete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComplete

`func (o *KayakCarSearch) SetComplete(v bool)`

SetComplete sets Complete field to given value.


### GetTotalResults

`func (o *KayakCarSearch) GetTotalResults() int64`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *KayakCarSearch) GetTotalResultsOk() (*int64, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *KayakCarSearch) SetTotalResults(v int64)`

SetTotalResults sets TotalResults field to given value.


### GetFilteredResults

`func (o *KayakCarSearch) GetFilteredResults() int64`

GetFilteredResults returns the FilteredResults field if non-nil, zero value otherwise.

### GetFilteredResultsOk

`func (o *KayakCarSearch) GetFilteredResultsOk() (*int64, bool)`

GetFilteredResultsOk returns a tuple with the FilteredResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilteredResults

`func (o *KayakCarSearch) SetFilteredResults(v int64)`

SetFilteredResults sets FilteredResults field to given value.


### GetPage

`func (o *KayakCarSearch) GetPage() int64`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *KayakCarSearch) GetPageOk() (*int64, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *KayakCarSearch) SetPage(v int64)`

SetPage sets Page field to given value.


### GetLimit

`func (o *KayakCarSearch) GetLimit() int64`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *KayakCarSearch) GetLimitOk() (*int64, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *KayakCarSearch) SetLimit(v int64)`

SetLimit sets Limit field to given value.


### GetCars

`func (o *KayakCarSearch) GetCars() []KayakCar`

GetCars returns the Cars field if non-nil, zero value otherwise.

### GetCarsOk

`func (o *KayakCarSearch) GetCarsOk() (*[]KayakCar, bool)`

GetCarsOk returns a tuple with the Cars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCars

`func (o *KayakCarSearch) SetCars(v []KayakCar)`

SetCars sets Cars field to given value.


### GetFilters

`func (o *KayakCarSearch) GetFilters() KayakCarFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *KayakCarSearch) GetFiltersOk() (*KayakCarFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *KayakCarSearch) SetFilters(v KayakCarFilters)`

SetFilters sets Filters field to given value.


### GetUrl

`func (o *KayakCarSearch) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *KayakCarSearch) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *KayakCarSearch) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


