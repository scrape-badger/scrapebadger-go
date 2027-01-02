# KayakCarOffer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Provider** | **string** |  | 
**ProviderCode** | **string** |  | 
**PricePerDay** | **NullableFloat64** |  | 
**TotalPrice** | **NullableFloat64** |  | 
**PaymentType** | **NullableString** |  | 
**FreeCancellation** | **bool** |  | 
**Cancellation** | **NullableString** |  | 
**Mileage** | **NullableString** |  | 
**FuelPolicy** | **NullableString** |  | 
**Deposit** | **NullableFloat64** | The deposit asked at the desk. | 
**BookingUrl** | **NullableString** |  | 

## Methods

### NewKayakCarOffer

`func NewKayakCarOffer(provider string, providerCode string, pricePerDay NullableFloat64, totalPrice NullableFloat64, paymentType NullableString, freeCancellation bool, cancellation NullableString, mileage NullableString, fuelPolicy NullableString, deposit NullableFloat64, bookingUrl NullableString, ) *KayakCarOffer`

NewKayakCarOffer instantiates a new KayakCarOffer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakCarOfferWithDefaults

`func NewKayakCarOfferWithDefaults() *KayakCarOffer`

NewKayakCarOfferWithDefaults instantiates a new KayakCarOffer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProvider

`func (o *KayakCarOffer) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *KayakCarOffer) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *KayakCarOffer) SetProvider(v string)`

SetProvider sets Provider field to given value.


### GetProviderCode

`func (o *KayakCarOffer) GetProviderCode() string`

GetProviderCode returns the ProviderCode field if non-nil, zero value otherwise.

### GetProviderCodeOk

`func (o *KayakCarOffer) GetProviderCodeOk() (*string, bool)`

GetProviderCodeOk returns a tuple with the ProviderCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderCode

`func (o *KayakCarOffer) SetProviderCode(v string)`

SetProviderCode sets ProviderCode field to given value.


### GetPricePerDay

`func (o *KayakCarOffer) GetPricePerDay() float64`

GetPricePerDay returns the PricePerDay field if non-nil, zero value otherwise.

### GetPricePerDayOk

`func (o *KayakCarOffer) GetPricePerDayOk() (*float64, bool)`

GetPricePerDayOk returns a tuple with the PricePerDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricePerDay

`func (o *KayakCarOffer) SetPricePerDay(v float64)`

SetPricePerDay sets PricePerDay field to given value.


### SetPricePerDayNil

`func (o *KayakCarOffer) SetPricePerDayNil(b bool)`

 SetPricePerDayNil sets the value for PricePerDay to be an explicit nil

### UnsetPricePerDay
`func (o *KayakCarOffer) UnsetPricePerDay()`

UnsetPricePerDay ensures that no value is present for PricePerDay, not even an explicit nil
### GetTotalPrice

`func (o *KayakCarOffer) GetTotalPrice() float64`

GetTotalPrice returns the TotalPrice field if non-nil, zero value otherwise.

### GetTotalPriceOk

`func (o *KayakCarOffer) GetTotalPriceOk() (*float64, bool)`

GetTotalPriceOk returns a tuple with the TotalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPrice

`func (o *KayakCarOffer) SetTotalPrice(v float64)`

SetTotalPrice sets TotalPrice field to given value.


### SetTotalPriceNil

`func (o *KayakCarOffer) SetTotalPriceNil(b bool)`

 SetTotalPriceNil sets the value for TotalPrice to be an explicit nil

### UnsetTotalPrice
`func (o *KayakCarOffer) UnsetTotalPrice()`

UnsetTotalPrice ensures that no value is present for TotalPrice, not even an explicit nil
### GetPaymentType

`func (o *KayakCarOffer) GetPaymentType() string`

GetPaymentType returns the PaymentType field if non-nil, zero value otherwise.

### GetPaymentTypeOk

`func (o *KayakCarOffer) GetPaymentTypeOk() (*string, bool)`

GetPaymentTypeOk returns a tuple with the PaymentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaymentType

`func (o *KayakCarOffer) SetPaymentType(v string)`

SetPaymentType sets PaymentType field to given value.


### SetPaymentTypeNil

`func (o *KayakCarOffer) SetPaymentTypeNil(b bool)`

 SetPaymentTypeNil sets the value for PaymentType to be an explicit nil

### UnsetPaymentType
`func (o *KayakCarOffer) UnsetPaymentType()`

UnsetPaymentType ensures that no value is present for PaymentType, not even an explicit nil
### GetFreeCancellation

`func (o *KayakCarOffer) GetFreeCancellation() bool`

GetFreeCancellation returns the FreeCancellation field if non-nil, zero value otherwise.

### GetFreeCancellationOk

`func (o *KayakCarOffer) GetFreeCancellationOk() (*bool, bool)`

GetFreeCancellationOk returns a tuple with the FreeCancellation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreeCancellation

`func (o *KayakCarOffer) SetFreeCancellation(v bool)`

SetFreeCancellation sets FreeCancellation field to given value.


### GetCancellation

`func (o *KayakCarOffer) GetCancellation() string`

GetCancellation returns the Cancellation field if non-nil, zero value otherwise.

### GetCancellationOk

`func (o *KayakCarOffer) GetCancellationOk() (*string, bool)`

GetCancellationOk returns a tuple with the Cancellation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCancellation

`func (o *KayakCarOffer) SetCancellation(v string)`

SetCancellation sets Cancellation field to given value.


### SetCancellationNil

`func (o *KayakCarOffer) SetCancellationNil(b bool)`

 SetCancellationNil sets the value for Cancellation to be an explicit nil

### UnsetCancellation
`func (o *KayakCarOffer) UnsetCancellation()`

UnsetCancellation ensures that no value is present for Cancellation, not even an explicit nil
### GetMileage

`func (o *KayakCarOffer) GetMileage() string`

GetMileage returns the Mileage field if non-nil, zero value otherwise.

### GetMileageOk

`func (o *KayakCarOffer) GetMileageOk() (*string, bool)`

GetMileageOk returns a tuple with the Mileage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMileage

`func (o *KayakCarOffer) SetMileage(v string)`

SetMileage sets Mileage field to given value.


### SetMileageNil

`func (o *KayakCarOffer) SetMileageNil(b bool)`

 SetMileageNil sets the value for Mileage to be an explicit nil

### UnsetMileage
`func (o *KayakCarOffer) UnsetMileage()`

UnsetMileage ensures that no value is present for Mileage, not even an explicit nil
### GetFuelPolicy

`func (o *KayakCarOffer) GetFuelPolicy() string`

GetFuelPolicy returns the FuelPolicy field if non-nil, zero value otherwise.

### GetFuelPolicyOk

`func (o *KayakCarOffer) GetFuelPolicyOk() (*string, bool)`

GetFuelPolicyOk returns a tuple with the FuelPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFuelPolicy

`func (o *KayakCarOffer) SetFuelPolicy(v string)`

SetFuelPolicy sets FuelPolicy field to given value.


### SetFuelPolicyNil

`func (o *KayakCarOffer) SetFuelPolicyNil(b bool)`

 SetFuelPolicyNil sets the value for FuelPolicy to be an explicit nil

### UnsetFuelPolicy
`func (o *KayakCarOffer) UnsetFuelPolicy()`

UnsetFuelPolicy ensures that no value is present for FuelPolicy, not even an explicit nil
### GetDeposit

`func (o *KayakCarOffer) GetDeposit() float64`

GetDeposit returns the Deposit field if non-nil, zero value otherwise.

### GetDepositOk

`func (o *KayakCarOffer) GetDepositOk() (*float64, bool)`

GetDepositOk returns a tuple with the Deposit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeposit

`func (o *KayakCarOffer) SetDeposit(v float64)`

SetDeposit sets Deposit field to given value.


### SetDepositNil

`func (o *KayakCarOffer) SetDepositNil(b bool)`

 SetDepositNil sets the value for Deposit to be an explicit nil

### UnsetDeposit
`func (o *KayakCarOffer) UnsetDeposit()`

UnsetDeposit ensures that no value is present for Deposit, not even an explicit nil
### GetBookingUrl

`func (o *KayakCarOffer) GetBookingUrl() string`

GetBookingUrl returns the BookingUrl field if non-nil, zero value otherwise.

### GetBookingUrlOk

`func (o *KayakCarOffer) GetBookingUrlOk() (*string, bool)`

GetBookingUrlOk returns a tuple with the BookingUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBookingUrl

`func (o *KayakCarOffer) SetBookingUrl(v string)`

SetBookingUrl sets BookingUrl field to given value.


### SetBookingUrlNil

`func (o *KayakCarOffer) SetBookingUrlNil(b bool)`

 SetBookingUrlNil sets the value for BookingUrl to be an explicit nil

### UnsetBookingUrl
`func (o *KayakCarOffer) UnsetBookingUrl()`

UnsetBookingUrl ensures that no value is present for BookingUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


