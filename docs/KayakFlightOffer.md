# KayakFlightOffer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Provider** | **string** |  | 
**ProviderCode** | **string** |  | 
**Price** | **float64** |  | 
**TotalPrice** | **NullableFloat64** | Price for all travelers. | 
**Cabin** | **NullableString** |  | 
**CarryOnBag** | [**KayakBagAllowance**](KayakBagAllowance.md) |  | 
**CheckedBag** | [**KayakBagAllowance**](KayakBagAllowance.md) |  | 
**Changes** | **string** | Included, fee, not_allowed or unknown. | 
**FreeCancellation** | **bool** |  | 
**BookDirect** | **bool** | The provider is the airline or the hotel itself. | 
**SeatsRemaining** | **NullableInt64** |  | 
**SeparateTickets** | **bool** | The offer is several tickets. | 
**BookingUrl** | **NullableString** |  | 

## Methods

### NewKayakFlightOffer

`func NewKayakFlightOffer(provider string, providerCode string, price float64, totalPrice NullableFloat64, cabin NullableString, carryOnBag KayakBagAllowance, checkedBag KayakBagAllowance, changes string, freeCancellation bool, bookDirect bool, seatsRemaining NullableInt64, separateTickets bool, bookingUrl NullableString, ) *KayakFlightOffer`

NewKayakFlightOffer instantiates a new KayakFlightOffer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakFlightOfferWithDefaults

`func NewKayakFlightOfferWithDefaults() *KayakFlightOffer`

NewKayakFlightOfferWithDefaults instantiates a new KayakFlightOffer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProvider

`func (o *KayakFlightOffer) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *KayakFlightOffer) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *KayakFlightOffer) SetProvider(v string)`

SetProvider sets Provider field to given value.


### GetProviderCode

`func (o *KayakFlightOffer) GetProviderCode() string`

GetProviderCode returns the ProviderCode field if non-nil, zero value otherwise.

### GetProviderCodeOk

`func (o *KayakFlightOffer) GetProviderCodeOk() (*string, bool)`

GetProviderCodeOk returns a tuple with the ProviderCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderCode

`func (o *KayakFlightOffer) SetProviderCode(v string)`

SetProviderCode sets ProviderCode field to given value.


### GetPrice

`func (o *KayakFlightOffer) GetPrice() float64`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *KayakFlightOffer) GetPriceOk() (*float64, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *KayakFlightOffer) SetPrice(v float64)`

SetPrice sets Price field to given value.


### GetTotalPrice

`func (o *KayakFlightOffer) GetTotalPrice() float64`

GetTotalPrice returns the TotalPrice field if non-nil, zero value otherwise.

### GetTotalPriceOk

`func (o *KayakFlightOffer) GetTotalPriceOk() (*float64, bool)`

GetTotalPriceOk returns a tuple with the TotalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPrice

`func (o *KayakFlightOffer) SetTotalPrice(v float64)`

SetTotalPrice sets TotalPrice field to given value.


### SetTotalPriceNil

`func (o *KayakFlightOffer) SetTotalPriceNil(b bool)`

 SetTotalPriceNil sets the value for TotalPrice to be an explicit nil

### UnsetTotalPrice
`func (o *KayakFlightOffer) UnsetTotalPrice()`

UnsetTotalPrice ensures that no value is present for TotalPrice, not even an explicit nil
### GetCabin

`func (o *KayakFlightOffer) GetCabin() string`

GetCabin returns the Cabin field if non-nil, zero value otherwise.

### GetCabinOk

`func (o *KayakFlightOffer) GetCabinOk() (*string, bool)`

GetCabinOk returns a tuple with the Cabin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCabin

`func (o *KayakFlightOffer) SetCabin(v string)`

SetCabin sets Cabin field to given value.


### SetCabinNil

`func (o *KayakFlightOffer) SetCabinNil(b bool)`

 SetCabinNil sets the value for Cabin to be an explicit nil

### UnsetCabin
`func (o *KayakFlightOffer) UnsetCabin()`

UnsetCabin ensures that no value is present for Cabin, not even an explicit nil
### GetCarryOnBag

`func (o *KayakFlightOffer) GetCarryOnBag() KayakBagAllowance`

GetCarryOnBag returns the CarryOnBag field if non-nil, zero value otherwise.

### GetCarryOnBagOk

`func (o *KayakFlightOffer) GetCarryOnBagOk() (*KayakBagAllowance, bool)`

GetCarryOnBagOk returns a tuple with the CarryOnBag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCarryOnBag

`func (o *KayakFlightOffer) SetCarryOnBag(v KayakBagAllowance)`

SetCarryOnBag sets CarryOnBag field to given value.


### GetCheckedBag

`func (o *KayakFlightOffer) GetCheckedBag() KayakBagAllowance`

GetCheckedBag returns the CheckedBag field if non-nil, zero value otherwise.

### GetCheckedBagOk

`func (o *KayakFlightOffer) GetCheckedBagOk() (*KayakBagAllowance, bool)`

GetCheckedBagOk returns a tuple with the CheckedBag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckedBag

`func (o *KayakFlightOffer) SetCheckedBag(v KayakBagAllowance)`

SetCheckedBag sets CheckedBag field to given value.


### GetChanges

`func (o *KayakFlightOffer) GetChanges() string`

GetChanges returns the Changes field if non-nil, zero value otherwise.

### GetChangesOk

`func (o *KayakFlightOffer) GetChangesOk() (*string, bool)`

GetChangesOk returns a tuple with the Changes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChanges

`func (o *KayakFlightOffer) SetChanges(v string)`

SetChanges sets Changes field to given value.


### GetFreeCancellation

`func (o *KayakFlightOffer) GetFreeCancellation() bool`

GetFreeCancellation returns the FreeCancellation field if non-nil, zero value otherwise.

### GetFreeCancellationOk

`func (o *KayakFlightOffer) GetFreeCancellationOk() (*bool, bool)`

GetFreeCancellationOk returns a tuple with the FreeCancellation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreeCancellation

`func (o *KayakFlightOffer) SetFreeCancellation(v bool)`

SetFreeCancellation sets FreeCancellation field to given value.


### GetBookDirect

`func (o *KayakFlightOffer) GetBookDirect() bool`

GetBookDirect returns the BookDirect field if non-nil, zero value otherwise.

### GetBookDirectOk

`func (o *KayakFlightOffer) GetBookDirectOk() (*bool, bool)`

GetBookDirectOk returns a tuple with the BookDirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBookDirect

`func (o *KayakFlightOffer) SetBookDirect(v bool)`

SetBookDirect sets BookDirect field to given value.


### GetSeatsRemaining

`func (o *KayakFlightOffer) GetSeatsRemaining() int64`

GetSeatsRemaining returns the SeatsRemaining field if non-nil, zero value otherwise.

### GetSeatsRemainingOk

`func (o *KayakFlightOffer) GetSeatsRemainingOk() (*int64, bool)`

GetSeatsRemainingOk returns a tuple with the SeatsRemaining field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeatsRemaining

`func (o *KayakFlightOffer) SetSeatsRemaining(v int64)`

SetSeatsRemaining sets SeatsRemaining field to given value.


### SetSeatsRemainingNil

`func (o *KayakFlightOffer) SetSeatsRemainingNil(b bool)`

 SetSeatsRemainingNil sets the value for SeatsRemaining to be an explicit nil

### UnsetSeatsRemaining
`func (o *KayakFlightOffer) UnsetSeatsRemaining()`

UnsetSeatsRemaining ensures that no value is present for SeatsRemaining, not even an explicit nil
### GetSeparateTickets

`func (o *KayakFlightOffer) GetSeparateTickets() bool`

GetSeparateTickets returns the SeparateTickets field if non-nil, zero value otherwise.

### GetSeparateTicketsOk

`func (o *KayakFlightOffer) GetSeparateTicketsOk() (*bool, bool)`

GetSeparateTicketsOk returns a tuple with the SeparateTickets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeparateTickets

`func (o *KayakFlightOffer) SetSeparateTickets(v bool)`

SetSeparateTickets sets SeparateTickets field to given value.


### GetBookingUrl

`func (o *KayakFlightOffer) GetBookingUrl() string`

GetBookingUrl returns the BookingUrl field if non-nil, zero value otherwise.

### GetBookingUrlOk

`func (o *KayakFlightOffer) GetBookingUrlOk() (*string, bool)`

GetBookingUrlOk returns a tuple with the BookingUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBookingUrl

`func (o *KayakFlightOffer) SetBookingUrl(v string)`

SetBookingUrl sets BookingUrl field to given value.


### SetBookingUrlNil

`func (o *KayakFlightOffer) SetBookingUrlNil(b bool)`

 SetBookingUrlNil sets the value for BookingUrl to be an explicit nil

### UnsetBookingUrl
`func (o *KayakFlightOffer) UnsetBookingUrl()`

UnsetBookingUrl ensures that no value is present for BookingUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


