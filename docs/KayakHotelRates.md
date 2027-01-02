# KayakHotelRates

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**HotelId** | **int64** |  | 
**CheckIn** | **string** |  | 
**CheckOut** | **string** |  | 
**Adults** | **int64** |  | 
**Rooms** | **int64** |  | 
**LowestPricePerNight** | **NullableFloat64** |  | 
**LowestTotalPrice** | **NullableFloat64** |  | 
**Rates** | [**[]KayakRate**](KayakRate.md) |  | 

## Methods

### NewKayakHotelRates

`func NewKayakHotelRates(market string, currency string, hotelId int64, checkIn string, checkOut string, adults int64, rooms int64, lowestPricePerNight NullableFloat64, lowestTotalPrice NullableFloat64, rates []KayakRate, ) *KayakHotelRates`

NewKayakHotelRates instantiates a new KayakHotelRates object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakHotelRatesWithDefaults

`func NewKayakHotelRatesWithDefaults() *KayakHotelRates`

NewKayakHotelRatesWithDefaults instantiates a new KayakHotelRates object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakHotelRates) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakHotelRates) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakHotelRates) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetCurrency

`func (o *KayakHotelRates) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakHotelRates) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakHotelRates) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetHotelId

`func (o *KayakHotelRates) GetHotelId() int64`

GetHotelId returns the HotelId field if non-nil, zero value otherwise.

### GetHotelIdOk

`func (o *KayakHotelRates) GetHotelIdOk() (*int64, bool)`

GetHotelIdOk returns a tuple with the HotelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHotelId

`func (o *KayakHotelRates) SetHotelId(v int64)`

SetHotelId sets HotelId field to given value.


### GetCheckIn

`func (o *KayakHotelRates) GetCheckIn() string`

GetCheckIn returns the CheckIn field if non-nil, zero value otherwise.

### GetCheckInOk

`func (o *KayakHotelRates) GetCheckInOk() (*string, bool)`

GetCheckInOk returns a tuple with the CheckIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckIn

`func (o *KayakHotelRates) SetCheckIn(v string)`

SetCheckIn sets CheckIn field to given value.


### GetCheckOut

`func (o *KayakHotelRates) GetCheckOut() string`

GetCheckOut returns the CheckOut field if non-nil, zero value otherwise.

### GetCheckOutOk

`func (o *KayakHotelRates) GetCheckOutOk() (*string, bool)`

GetCheckOutOk returns a tuple with the CheckOut field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckOut

`func (o *KayakHotelRates) SetCheckOut(v string)`

SetCheckOut sets CheckOut field to given value.


### GetAdults

`func (o *KayakHotelRates) GetAdults() int64`

GetAdults returns the Adults field if non-nil, zero value otherwise.

### GetAdultsOk

`func (o *KayakHotelRates) GetAdultsOk() (*int64, bool)`

GetAdultsOk returns a tuple with the Adults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdults

`func (o *KayakHotelRates) SetAdults(v int64)`

SetAdults sets Adults field to given value.


### GetRooms

`func (o *KayakHotelRates) GetRooms() int64`

GetRooms returns the Rooms field if non-nil, zero value otherwise.

### GetRoomsOk

`func (o *KayakHotelRates) GetRoomsOk() (*int64, bool)`

GetRoomsOk returns a tuple with the Rooms field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRooms

`func (o *KayakHotelRates) SetRooms(v int64)`

SetRooms sets Rooms field to given value.


### GetLowestPricePerNight

`func (o *KayakHotelRates) GetLowestPricePerNight() float64`

GetLowestPricePerNight returns the LowestPricePerNight field if non-nil, zero value otherwise.

### GetLowestPricePerNightOk

`func (o *KayakHotelRates) GetLowestPricePerNightOk() (*float64, bool)`

GetLowestPricePerNightOk returns a tuple with the LowestPricePerNight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLowestPricePerNight

`func (o *KayakHotelRates) SetLowestPricePerNight(v float64)`

SetLowestPricePerNight sets LowestPricePerNight field to given value.


### SetLowestPricePerNightNil

`func (o *KayakHotelRates) SetLowestPricePerNightNil(b bool)`

 SetLowestPricePerNightNil sets the value for LowestPricePerNight to be an explicit nil

### UnsetLowestPricePerNight
`func (o *KayakHotelRates) UnsetLowestPricePerNight()`

UnsetLowestPricePerNight ensures that no value is present for LowestPricePerNight, not even an explicit nil
### GetLowestTotalPrice

`func (o *KayakHotelRates) GetLowestTotalPrice() float64`

GetLowestTotalPrice returns the LowestTotalPrice field if non-nil, zero value otherwise.

### GetLowestTotalPriceOk

`func (o *KayakHotelRates) GetLowestTotalPriceOk() (*float64, bool)`

GetLowestTotalPriceOk returns a tuple with the LowestTotalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLowestTotalPrice

`func (o *KayakHotelRates) SetLowestTotalPrice(v float64)`

SetLowestTotalPrice sets LowestTotalPrice field to given value.


### SetLowestTotalPriceNil

`func (o *KayakHotelRates) SetLowestTotalPriceNil(b bool)`

 SetLowestTotalPriceNil sets the value for LowestTotalPrice to be an explicit nil

### UnsetLowestTotalPrice
`func (o *KayakHotelRates) UnsetLowestTotalPrice()`

UnsetLowestTotalPrice ensures that no value is present for LowestTotalPrice, not even an explicit nil
### GetRates

`func (o *KayakHotelRates) GetRates() []KayakRate`

GetRates returns the Rates field if non-nil, zero value otherwise.

### GetRatesOk

`func (o *KayakHotelRates) GetRatesOk() (*[]KayakRate, bool)`

GetRatesOk returns a tuple with the Rates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRates

`func (o *KayakHotelRates) SetRates(v []KayakRate)`

SetRates sets Rates field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


