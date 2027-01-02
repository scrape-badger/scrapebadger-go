# KayakHotelOffer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Provider** | **string** |  | 
**ProviderCode** | **string** |  | 
**PricePerNight** | **NullableFloat64** | Price of a night, before taxes. | 
**TotalPrice** | **NullableFloat64** | Price of the whole stay, with taxes and fees. | 
**Freebies** | [**[]KayakNamedCode**](KayakNamedCode.md) |  | 
**BookDirect** | **bool** | The provider is the airline or the hotel itself. | 
**SignInRequired** | **bool** | SignInRequired: Kayak shows this price to its members only. | 
**BookingUrl** | **NullableString** |  | 

## Methods

### NewKayakHotelOffer

`func NewKayakHotelOffer(provider string, providerCode string, pricePerNight NullableFloat64, totalPrice NullableFloat64, freebies []KayakNamedCode, bookDirect bool, signInRequired bool, bookingUrl NullableString, ) *KayakHotelOffer`

NewKayakHotelOffer instantiates a new KayakHotelOffer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakHotelOfferWithDefaults

`func NewKayakHotelOfferWithDefaults() *KayakHotelOffer`

NewKayakHotelOfferWithDefaults instantiates a new KayakHotelOffer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProvider

`func (o *KayakHotelOffer) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *KayakHotelOffer) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *KayakHotelOffer) SetProvider(v string)`

SetProvider sets Provider field to given value.


### GetProviderCode

`func (o *KayakHotelOffer) GetProviderCode() string`

GetProviderCode returns the ProviderCode field if non-nil, zero value otherwise.

### GetProviderCodeOk

`func (o *KayakHotelOffer) GetProviderCodeOk() (*string, bool)`

GetProviderCodeOk returns a tuple with the ProviderCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderCode

`func (o *KayakHotelOffer) SetProviderCode(v string)`

SetProviderCode sets ProviderCode field to given value.


### GetPricePerNight

`func (o *KayakHotelOffer) GetPricePerNight() float64`

GetPricePerNight returns the PricePerNight field if non-nil, zero value otherwise.

### GetPricePerNightOk

`func (o *KayakHotelOffer) GetPricePerNightOk() (*float64, bool)`

GetPricePerNightOk returns a tuple with the PricePerNight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricePerNight

`func (o *KayakHotelOffer) SetPricePerNight(v float64)`

SetPricePerNight sets PricePerNight field to given value.


### SetPricePerNightNil

`func (o *KayakHotelOffer) SetPricePerNightNil(b bool)`

 SetPricePerNightNil sets the value for PricePerNight to be an explicit nil

### UnsetPricePerNight
`func (o *KayakHotelOffer) UnsetPricePerNight()`

UnsetPricePerNight ensures that no value is present for PricePerNight, not even an explicit nil
### GetTotalPrice

`func (o *KayakHotelOffer) GetTotalPrice() float64`

GetTotalPrice returns the TotalPrice field if non-nil, zero value otherwise.

### GetTotalPriceOk

`func (o *KayakHotelOffer) GetTotalPriceOk() (*float64, bool)`

GetTotalPriceOk returns a tuple with the TotalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPrice

`func (o *KayakHotelOffer) SetTotalPrice(v float64)`

SetTotalPrice sets TotalPrice field to given value.


### SetTotalPriceNil

`func (o *KayakHotelOffer) SetTotalPriceNil(b bool)`

 SetTotalPriceNil sets the value for TotalPrice to be an explicit nil

### UnsetTotalPrice
`func (o *KayakHotelOffer) UnsetTotalPrice()`

UnsetTotalPrice ensures that no value is present for TotalPrice, not even an explicit nil
### GetFreebies

`func (o *KayakHotelOffer) GetFreebies() []KayakNamedCode`

GetFreebies returns the Freebies field if non-nil, zero value otherwise.

### GetFreebiesOk

`func (o *KayakHotelOffer) GetFreebiesOk() (*[]KayakNamedCode, bool)`

GetFreebiesOk returns a tuple with the Freebies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreebies

`func (o *KayakHotelOffer) SetFreebies(v []KayakNamedCode)`

SetFreebies sets Freebies field to given value.


### GetBookDirect

`func (o *KayakHotelOffer) GetBookDirect() bool`

GetBookDirect returns the BookDirect field if non-nil, zero value otherwise.

### GetBookDirectOk

`func (o *KayakHotelOffer) GetBookDirectOk() (*bool, bool)`

GetBookDirectOk returns a tuple with the BookDirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBookDirect

`func (o *KayakHotelOffer) SetBookDirect(v bool)`

SetBookDirect sets BookDirect field to given value.


### GetSignInRequired

`func (o *KayakHotelOffer) GetSignInRequired() bool`

GetSignInRequired returns the SignInRequired field if non-nil, zero value otherwise.

### GetSignInRequiredOk

`func (o *KayakHotelOffer) GetSignInRequiredOk() (*bool, bool)`

GetSignInRequiredOk returns a tuple with the SignInRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignInRequired

`func (o *KayakHotelOffer) SetSignInRequired(v bool)`

SetSignInRequired sets SignInRequired field to given value.


### GetBookingUrl

`func (o *KayakHotelOffer) GetBookingUrl() string`

GetBookingUrl returns the BookingUrl field if non-nil, zero value otherwise.

### GetBookingUrlOk

`func (o *KayakHotelOffer) GetBookingUrlOk() (*string, bool)`

GetBookingUrlOk returns a tuple with the BookingUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBookingUrl

`func (o *KayakHotelOffer) SetBookingUrl(v string)`

SetBookingUrl sets BookingUrl field to given value.


### SetBookingUrlNil

`func (o *KayakHotelOffer) SetBookingUrlNil(b bool)`

 SetBookingUrlNil sets the value for BookingUrl to be an explicit nil

### UnsetBookingUrl
`func (o *KayakHotelOffer) UnsetBookingUrl()`

UnsetBookingUrl ensures that no value is present for BookingUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


