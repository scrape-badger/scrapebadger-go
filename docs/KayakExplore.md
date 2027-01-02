# KayakExplore

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**Origin** | **string** |  | 
**TotalResults** | **int64** | Results of the search before filters. | 
**Destinations** | [**[]KayakExploreDestination**](KayakExploreDestination.md) |  | 

## Methods

### NewKayakExplore

`func NewKayakExplore(market string, currency string, origin string, totalResults int64, destinations []KayakExploreDestination, ) *KayakExplore`

NewKayakExplore instantiates a new KayakExplore object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakExploreWithDefaults

`func NewKayakExploreWithDefaults() *KayakExplore`

NewKayakExploreWithDefaults instantiates a new KayakExplore object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakExplore) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakExplore) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakExplore) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetCurrency

`func (o *KayakExplore) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakExplore) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakExplore) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetOrigin

`func (o *KayakExplore) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *KayakExplore) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *KayakExplore) SetOrigin(v string)`

SetOrigin sets Origin field to given value.


### GetTotalResults

`func (o *KayakExplore) GetTotalResults() int64`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *KayakExplore) GetTotalResultsOk() (*int64, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *KayakExplore) SetTotalResults(v int64)`

SetTotalResults sets TotalResults field to given value.


### GetDestinations

`func (o *KayakExplore) GetDestinations() []KayakExploreDestination`

GetDestinations returns the Destinations field if non-nil, zero value otherwise.

### GetDestinationsOk

`func (o *KayakExplore) GetDestinationsOk() (*[]KayakExploreDestination, bool)`

GetDestinationsOk returns a tuple with the Destinations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinations

`func (o *KayakExplore) SetDestinations(v []KayakExploreDestination)`

SetDestinations sets Destinations field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


