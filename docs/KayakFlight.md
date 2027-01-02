# KayakFlight

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Price** | **float64** | Price of the best offer, counted as &#x60;price_basis&#x60; of the search says. | 
**TotalPrice** | **NullableFloat64** | Price for all travelers. | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**IsBest** | **bool** |  | 
**IsCheapest** | **bool** |  | 
**DurationMinutes** | **int64** |  | 
**SelfTransfer** | **bool** | Connecting flights are on separate bookings, so baggage has to be checked in again. | 
**Legs** | [**[]KayakFlightLeg**](KayakFlightLeg.md) | The directions of the trip, in order. | 
**OffersCount** | **int64** | How many offers there are in all. | 
**Offers** | [**[]KayakFlightOffer**](KayakFlightOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. | 
**Url** | **string** | The same page on Kayak. | 

## Methods

### NewKayakFlight

`func NewKayakFlight(id string, price float64, totalPrice NullableFloat64, currency string, isBest bool, isCheapest bool, durationMinutes int64, selfTransfer bool, legs []KayakFlightLeg, offersCount int64, offers []KayakFlightOffer, url string, ) *KayakFlight`

NewKayakFlight instantiates a new KayakFlight object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakFlightWithDefaults

`func NewKayakFlightWithDefaults() *KayakFlight`

NewKayakFlightWithDefaults instantiates a new KayakFlight object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *KayakFlight) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *KayakFlight) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *KayakFlight) SetId(v string)`

SetId sets Id field to given value.


### GetPrice

`func (o *KayakFlight) GetPrice() float64`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *KayakFlight) GetPriceOk() (*float64, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *KayakFlight) SetPrice(v float64)`

SetPrice sets Price field to given value.


### GetTotalPrice

`func (o *KayakFlight) GetTotalPrice() float64`

GetTotalPrice returns the TotalPrice field if non-nil, zero value otherwise.

### GetTotalPriceOk

`func (o *KayakFlight) GetTotalPriceOk() (*float64, bool)`

GetTotalPriceOk returns a tuple with the TotalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPrice

`func (o *KayakFlight) SetTotalPrice(v float64)`

SetTotalPrice sets TotalPrice field to given value.


### SetTotalPriceNil

`func (o *KayakFlight) SetTotalPriceNil(b bool)`

 SetTotalPriceNil sets the value for TotalPrice to be an explicit nil

### UnsetTotalPrice
`func (o *KayakFlight) UnsetTotalPrice()`

UnsetTotalPrice ensures that no value is present for TotalPrice, not even an explicit nil
### GetCurrency

`func (o *KayakFlight) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakFlight) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakFlight) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetIsBest

`func (o *KayakFlight) GetIsBest() bool`

GetIsBest returns the IsBest field if non-nil, zero value otherwise.

### GetIsBestOk

`func (o *KayakFlight) GetIsBestOk() (*bool, bool)`

GetIsBestOk returns a tuple with the IsBest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsBest

`func (o *KayakFlight) SetIsBest(v bool)`

SetIsBest sets IsBest field to given value.


### GetIsCheapest

`func (o *KayakFlight) GetIsCheapest() bool`

GetIsCheapest returns the IsCheapest field if non-nil, zero value otherwise.

### GetIsCheapestOk

`func (o *KayakFlight) GetIsCheapestOk() (*bool, bool)`

GetIsCheapestOk returns a tuple with the IsCheapest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCheapest

`func (o *KayakFlight) SetIsCheapest(v bool)`

SetIsCheapest sets IsCheapest field to given value.


### GetDurationMinutes

`func (o *KayakFlight) GetDurationMinutes() int64`

GetDurationMinutes returns the DurationMinutes field if non-nil, zero value otherwise.

### GetDurationMinutesOk

`func (o *KayakFlight) GetDurationMinutesOk() (*int64, bool)`

GetDurationMinutesOk returns a tuple with the DurationMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMinutes

`func (o *KayakFlight) SetDurationMinutes(v int64)`

SetDurationMinutes sets DurationMinutes field to given value.


### GetSelfTransfer

`func (o *KayakFlight) GetSelfTransfer() bool`

GetSelfTransfer returns the SelfTransfer field if non-nil, zero value otherwise.

### GetSelfTransferOk

`func (o *KayakFlight) GetSelfTransferOk() (*bool, bool)`

GetSelfTransferOk returns a tuple with the SelfTransfer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelfTransfer

`func (o *KayakFlight) SetSelfTransfer(v bool)`

SetSelfTransfer sets SelfTransfer field to given value.


### GetLegs

`func (o *KayakFlight) GetLegs() []KayakFlightLeg`

GetLegs returns the Legs field if non-nil, zero value otherwise.

### GetLegsOk

`func (o *KayakFlight) GetLegsOk() (*[]KayakFlightLeg, bool)`

GetLegsOk returns a tuple with the Legs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegs

`func (o *KayakFlight) SetLegs(v []KayakFlightLeg)`

SetLegs sets Legs field to given value.


### GetOffersCount

`func (o *KayakFlight) GetOffersCount() int64`

GetOffersCount returns the OffersCount field if non-nil, zero value otherwise.

### GetOffersCountOk

`func (o *KayakFlight) GetOffersCountOk() (*int64, bool)`

GetOffersCountOk returns a tuple with the OffersCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffersCount

`func (o *KayakFlight) SetOffersCount(v int64)`

SetOffersCount sets OffersCount field to given value.


### GetOffers

`func (o *KayakFlight) GetOffers() []KayakFlightOffer`

GetOffers returns the Offers field if non-nil, zero value otherwise.

### GetOffersOk

`func (o *KayakFlight) GetOffersOk() (*[]KayakFlightOffer, bool)`

GetOffersOk returns a tuple with the Offers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffers

`func (o *KayakFlight) SetOffers(v []KayakFlightOffer)`

SetOffers sets Offers field to given value.


### GetUrl

`func (o *KayakFlight) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *KayakFlight) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *KayakFlight) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


