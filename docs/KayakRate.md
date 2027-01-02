# KayakRate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Provider** | **string** |  | 
**ProviderCode** | **string** |  | 
**PricePerNight** | **NullableFloat64** | Price of a night, before taxes. | 
**TotalPrice** | **NullableFloat64** |  | 
**Freebies** | [**[]KayakNamedCode**](KayakNamedCode.md) |  | 
**BookDirect** | **bool** | The provider is the airline or the hotel itself. | 
**SignInRequired** | **bool** | SignInRequired: Kayak shows this price to its members only. | 
**BookingUrl** | **NullableString** |  | 
**Room** | **NullableString** |  | 
**Beds** | [**[]KayakBed**](KayakBed.md) |  | 

## Methods

### NewKayakRate

`func NewKayakRate(provider string, providerCode string, pricePerNight NullableFloat64, totalPrice NullableFloat64, freebies []KayakNamedCode, bookDirect bool, signInRequired bool, bookingUrl NullableString, room NullableString, beds []KayakBed, ) *KayakRate`

NewKayakRate instantiates a new KayakRate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakRateWithDefaults

`func NewKayakRateWithDefaults() *KayakRate`

NewKayakRateWithDefaults instantiates a new KayakRate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProvider

`func (o *KayakRate) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *KayakRate) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *KayakRate) SetProvider(v string)`

SetProvider sets Provider field to given value.


### GetProviderCode

`func (o *KayakRate) GetProviderCode() string`

GetProviderCode returns the ProviderCode field if non-nil, zero value otherwise.

### GetProviderCodeOk

`func (o *KayakRate) GetProviderCodeOk() (*string, bool)`

GetProviderCodeOk returns a tuple with the ProviderCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderCode

`func (o *KayakRate) SetProviderCode(v string)`

SetProviderCode sets ProviderCode field to given value.


### GetPricePerNight

`func (o *KayakRate) GetPricePerNight() float64`

GetPricePerNight returns the PricePerNight field if non-nil, zero value otherwise.

### GetPricePerNightOk

`func (o *KayakRate) GetPricePerNightOk() (*float64, bool)`

GetPricePerNightOk returns a tuple with the PricePerNight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricePerNight

`func (o *KayakRate) SetPricePerNight(v float64)`

SetPricePerNight sets PricePerNight field to given value.


### SetPricePerNightNil

`func (o *KayakRate) SetPricePerNightNil(b bool)`

 SetPricePerNightNil sets the value for PricePerNight to be an explicit nil

### UnsetPricePerNight
`func (o *KayakRate) UnsetPricePerNight()`

UnsetPricePerNight ensures that no value is present for PricePerNight, not even an explicit nil
### GetTotalPrice

`func (o *KayakRate) GetTotalPrice() float64`

GetTotalPrice returns the TotalPrice field if non-nil, zero value otherwise.

### GetTotalPriceOk

`func (o *KayakRate) GetTotalPriceOk() (*float64, bool)`

GetTotalPriceOk returns a tuple with the TotalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPrice

`func (o *KayakRate) SetTotalPrice(v float64)`

SetTotalPrice sets TotalPrice field to given value.


### SetTotalPriceNil

`func (o *KayakRate) SetTotalPriceNil(b bool)`

 SetTotalPriceNil sets the value for TotalPrice to be an explicit nil

### UnsetTotalPrice
`func (o *KayakRate) UnsetTotalPrice()`

UnsetTotalPrice ensures that no value is present for TotalPrice, not even an explicit nil
### GetFreebies

`func (o *KayakRate) GetFreebies() []KayakNamedCode`

GetFreebies returns the Freebies field if non-nil, zero value otherwise.

### GetFreebiesOk

`func (o *KayakRate) GetFreebiesOk() (*[]KayakNamedCode, bool)`

GetFreebiesOk returns a tuple with the Freebies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreebies

`func (o *KayakRate) SetFreebies(v []KayakNamedCode)`

SetFreebies sets Freebies field to given value.


### GetBookDirect

`func (o *KayakRate) GetBookDirect() bool`

GetBookDirect returns the BookDirect field if non-nil, zero value otherwise.

### GetBookDirectOk

`func (o *KayakRate) GetBookDirectOk() (*bool, bool)`

GetBookDirectOk returns a tuple with the BookDirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBookDirect

`func (o *KayakRate) SetBookDirect(v bool)`

SetBookDirect sets BookDirect field to given value.


### GetSignInRequired

`func (o *KayakRate) GetSignInRequired() bool`

GetSignInRequired returns the SignInRequired field if non-nil, zero value otherwise.

### GetSignInRequiredOk

`func (o *KayakRate) GetSignInRequiredOk() (*bool, bool)`

GetSignInRequiredOk returns a tuple with the SignInRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignInRequired

`func (o *KayakRate) SetSignInRequired(v bool)`

SetSignInRequired sets SignInRequired field to given value.


### GetBookingUrl

`func (o *KayakRate) GetBookingUrl() string`

GetBookingUrl returns the BookingUrl field if non-nil, zero value otherwise.

### GetBookingUrlOk

`func (o *KayakRate) GetBookingUrlOk() (*string, bool)`

GetBookingUrlOk returns a tuple with the BookingUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBookingUrl

`func (o *KayakRate) SetBookingUrl(v string)`

SetBookingUrl sets BookingUrl field to given value.


### SetBookingUrlNil

`func (o *KayakRate) SetBookingUrlNil(b bool)`

 SetBookingUrlNil sets the value for BookingUrl to be an explicit nil

### UnsetBookingUrl
`func (o *KayakRate) UnsetBookingUrl()`

UnsetBookingUrl ensures that no value is present for BookingUrl, not even an explicit nil
### GetRoom

`func (o *KayakRate) GetRoom() string`

GetRoom returns the Room field if non-nil, zero value otherwise.

### GetRoomOk

`func (o *KayakRate) GetRoomOk() (*string, bool)`

GetRoomOk returns a tuple with the Room field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoom

`func (o *KayakRate) SetRoom(v string)`

SetRoom sets Room field to given value.


### SetRoomNil

`func (o *KayakRate) SetRoomNil(b bool)`

 SetRoomNil sets the value for Room to be an explicit nil

### UnsetRoom
`func (o *KayakRate) UnsetRoom()`

UnsetRoom ensures that no value is present for Room, not even an explicit nil
### GetBeds

`func (o *KayakRate) GetBeds() []KayakBed`

GetBeds returns the Beds field if non-nil, zero value otherwise.

### GetBedsOk

`func (o *KayakRate) GetBedsOk() (*[]KayakBed, bool)`

GetBedsOk returns a tuple with the Beds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBeds

`func (o *KayakRate) SetBeds(v []KayakBed)`

SetBeds sets Beds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


