# KayakCar

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Class** | **NullableString** |  | 
**ClassCode** | **NullableString** |  | 
**SippCode** | **NullableString** | The rental class as an ACRISS code. | 
**PricePerDay** | **NullableFloat64** |  | 
**TotalPrice** | **NullableFloat64** |  | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**Agency** | [**NullableKayakNamedCode**](KayakNamedCode.md) |  | 
**Seats** | **NullableInt64** |  | 
**Bags** | **NullableInt64** |  | 
**Doors** | **NullableInt64** |  | 
**Transmission** | **NullableString** |  | 
**AirConditioning** | **NullableBool** |  | 
**FuelType** | **NullableString** |  | 
**ImageUrl** | **NullableString** |  | 
**PickUp** | [**KayakCarLocation**](KayakCarLocation.md) |  | 
**DropOff** | [**KayakCarLocation**](KayakCarLocation.md) |  | 
**OffersCount** | **int64** | How many offers there are in all. | 
**Offers** | [**[]KayakCarOffer**](KayakCarOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. | 

## Methods

### NewKayakCar

`func NewKayakCar(id string, name string, class NullableString, classCode NullableString, sippCode NullableString, pricePerDay NullableFloat64, totalPrice NullableFloat64, currency string, agency NullableKayakNamedCode, seats NullableInt64, bags NullableInt64, doors NullableInt64, transmission NullableString, airConditioning NullableBool, fuelType NullableString, imageUrl NullableString, pickUp KayakCarLocation, dropOff KayakCarLocation, offersCount int64, offers []KayakCarOffer, ) *KayakCar`

NewKayakCar instantiates a new KayakCar object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakCarWithDefaults

`func NewKayakCarWithDefaults() *KayakCar`

NewKayakCarWithDefaults instantiates a new KayakCar object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *KayakCar) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *KayakCar) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *KayakCar) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *KayakCar) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *KayakCar) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *KayakCar) SetName(v string)`

SetName sets Name field to given value.


### GetClass

`func (o *KayakCar) GetClass() string`

GetClass returns the Class field if non-nil, zero value otherwise.

### GetClassOk

`func (o *KayakCar) GetClassOk() (*string, bool)`

GetClassOk returns a tuple with the Class field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClass

`func (o *KayakCar) SetClass(v string)`

SetClass sets Class field to given value.


### SetClassNil

`func (o *KayakCar) SetClassNil(b bool)`

 SetClassNil sets the value for Class to be an explicit nil

### UnsetClass
`func (o *KayakCar) UnsetClass()`

UnsetClass ensures that no value is present for Class, not even an explicit nil
### GetClassCode

`func (o *KayakCar) GetClassCode() string`

GetClassCode returns the ClassCode field if non-nil, zero value otherwise.

### GetClassCodeOk

`func (o *KayakCar) GetClassCodeOk() (*string, bool)`

GetClassCodeOk returns a tuple with the ClassCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassCode

`func (o *KayakCar) SetClassCode(v string)`

SetClassCode sets ClassCode field to given value.


### SetClassCodeNil

`func (o *KayakCar) SetClassCodeNil(b bool)`

 SetClassCodeNil sets the value for ClassCode to be an explicit nil

### UnsetClassCode
`func (o *KayakCar) UnsetClassCode()`

UnsetClassCode ensures that no value is present for ClassCode, not even an explicit nil
### GetSippCode

`func (o *KayakCar) GetSippCode() string`

GetSippCode returns the SippCode field if non-nil, zero value otherwise.

### GetSippCodeOk

`func (o *KayakCar) GetSippCodeOk() (*string, bool)`

GetSippCodeOk returns a tuple with the SippCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSippCode

`func (o *KayakCar) SetSippCode(v string)`

SetSippCode sets SippCode field to given value.


### SetSippCodeNil

`func (o *KayakCar) SetSippCodeNil(b bool)`

 SetSippCodeNil sets the value for SippCode to be an explicit nil

### UnsetSippCode
`func (o *KayakCar) UnsetSippCode()`

UnsetSippCode ensures that no value is present for SippCode, not even an explicit nil
### GetPricePerDay

`func (o *KayakCar) GetPricePerDay() float64`

GetPricePerDay returns the PricePerDay field if non-nil, zero value otherwise.

### GetPricePerDayOk

`func (o *KayakCar) GetPricePerDayOk() (*float64, bool)`

GetPricePerDayOk returns a tuple with the PricePerDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricePerDay

`func (o *KayakCar) SetPricePerDay(v float64)`

SetPricePerDay sets PricePerDay field to given value.


### SetPricePerDayNil

`func (o *KayakCar) SetPricePerDayNil(b bool)`

 SetPricePerDayNil sets the value for PricePerDay to be an explicit nil

### UnsetPricePerDay
`func (o *KayakCar) UnsetPricePerDay()`

UnsetPricePerDay ensures that no value is present for PricePerDay, not even an explicit nil
### GetTotalPrice

`func (o *KayakCar) GetTotalPrice() float64`

GetTotalPrice returns the TotalPrice field if non-nil, zero value otherwise.

### GetTotalPriceOk

`func (o *KayakCar) GetTotalPriceOk() (*float64, bool)`

GetTotalPriceOk returns a tuple with the TotalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPrice

`func (o *KayakCar) SetTotalPrice(v float64)`

SetTotalPrice sets TotalPrice field to given value.


### SetTotalPriceNil

`func (o *KayakCar) SetTotalPriceNil(b bool)`

 SetTotalPriceNil sets the value for TotalPrice to be an explicit nil

### UnsetTotalPrice
`func (o *KayakCar) UnsetTotalPrice()`

UnsetTotalPrice ensures that no value is present for TotalPrice, not even an explicit nil
### GetCurrency

`func (o *KayakCar) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakCar) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakCar) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetAgency

`func (o *KayakCar) GetAgency() KayakNamedCode`

GetAgency returns the Agency field if non-nil, zero value otherwise.

### GetAgencyOk

`func (o *KayakCar) GetAgencyOk() (*KayakNamedCode, bool)`

GetAgencyOk returns a tuple with the Agency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgency

`func (o *KayakCar) SetAgency(v KayakNamedCode)`

SetAgency sets Agency field to given value.


### SetAgencyNil

`func (o *KayakCar) SetAgencyNil(b bool)`

 SetAgencyNil sets the value for Agency to be an explicit nil

### UnsetAgency
`func (o *KayakCar) UnsetAgency()`

UnsetAgency ensures that no value is present for Agency, not even an explicit nil
### GetSeats

`func (o *KayakCar) GetSeats() int64`

GetSeats returns the Seats field if non-nil, zero value otherwise.

### GetSeatsOk

`func (o *KayakCar) GetSeatsOk() (*int64, bool)`

GetSeatsOk returns a tuple with the Seats field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeats

`func (o *KayakCar) SetSeats(v int64)`

SetSeats sets Seats field to given value.


### SetSeatsNil

`func (o *KayakCar) SetSeatsNil(b bool)`

 SetSeatsNil sets the value for Seats to be an explicit nil

### UnsetSeats
`func (o *KayakCar) UnsetSeats()`

UnsetSeats ensures that no value is present for Seats, not even an explicit nil
### GetBags

`func (o *KayakCar) GetBags() int64`

GetBags returns the Bags field if non-nil, zero value otherwise.

### GetBagsOk

`func (o *KayakCar) GetBagsOk() (*int64, bool)`

GetBagsOk returns a tuple with the Bags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBags

`func (o *KayakCar) SetBags(v int64)`

SetBags sets Bags field to given value.


### SetBagsNil

`func (o *KayakCar) SetBagsNil(b bool)`

 SetBagsNil sets the value for Bags to be an explicit nil

### UnsetBags
`func (o *KayakCar) UnsetBags()`

UnsetBags ensures that no value is present for Bags, not even an explicit nil
### GetDoors

`func (o *KayakCar) GetDoors() int64`

GetDoors returns the Doors field if non-nil, zero value otherwise.

### GetDoorsOk

`func (o *KayakCar) GetDoorsOk() (*int64, bool)`

GetDoorsOk returns a tuple with the Doors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDoors

`func (o *KayakCar) SetDoors(v int64)`

SetDoors sets Doors field to given value.


### SetDoorsNil

`func (o *KayakCar) SetDoorsNil(b bool)`

 SetDoorsNil sets the value for Doors to be an explicit nil

### UnsetDoors
`func (o *KayakCar) UnsetDoors()`

UnsetDoors ensures that no value is present for Doors, not even an explicit nil
### GetTransmission

`func (o *KayakCar) GetTransmission() string`

GetTransmission returns the Transmission field if non-nil, zero value otherwise.

### GetTransmissionOk

`func (o *KayakCar) GetTransmissionOk() (*string, bool)`

GetTransmissionOk returns a tuple with the Transmission field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransmission

`func (o *KayakCar) SetTransmission(v string)`

SetTransmission sets Transmission field to given value.


### SetTransmissionNil

`func (o *KayakCar) SetTransmissionNil(b bool)`

 SetTransmissionNil sets the value for Transmission to be an explicit nil

### UnsetTransmission
`func (o *KayakCar) UnsetTransmission()`

UnsetTransmission ensures that no value is present for Transmission, not even an explicit nil
### GetAirConditioning

`func (o *KayakCar) GetAirConditioning() bool`

GetAirConditioning returns the AirConditioning field if non-nil, zero value otherwise.

### GetAirConditioningOk

`func (o *KayakCar) GetAirConditioningOk() (*bool, bool)`

GetAirConditioningOk returns a tuple with the AirConditioning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirConditioning

`func (o *KayakCar) SetAirConditioning(v bool)`

SetAirConditioning sets AirConditioning field to given value.


### SetAirConditioningNil

`func (o *KayakCar) SetAirConditioningNil(b bool)`

 SetAirConditioningNil sets the value for AirConditioning to be an explicit nil

### UnsetAirConditioning
`func (o *KayakCar) UnsetAirConditioning()`

UnsetAirConditioning ensures that no value is present for AirConditioning, not even an explicit nil
### GetFuelType

`func (o *KayakCar) GetFuelType() string`

GetFuelType returns the FuelType field if non-nil, zero value otherwise.

### GetFuelTypeOk

`func (o *KayakCar) GetFuelTypeOk() (*string, bool)`

GetFuelTypeOk returns a tuple with the FuelType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFuelType

`func (o *KayakCar) SetFuelType(v string)`

SetFuelType sets FuelType field to given value.


### SetFuelTypeNil

`func (o *KayakCar) SetFuelTypeNil(b bool)`

 SetFuelTypeNil sets the value for FuelType to be an explicit nil

### UnsetFuelType
`func (o *KayakCar) UnsetFuelType()`

UnsetFuelType ensures that no value is present for FuelType, not even an explicit nil
### GetImageUrl

`func (o *KayakCar) GetImageUrl() string`

GetImageUrl returns the ImageUrl field if non-nil, zero value otherwise.

### GetImageUrlOk

`func (o *KayakCar) GetImageUrlOk() (*string, bool)`

GetImageUrlOk returns a tuple with the ImageUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageUrl

`func (o *KayakCar) SetImageUrl(v string)`

SetImageUrl sets ImageUrl field to given value.


### SetImageUrlNil

`func (o *KayakCar) SetImageUrlNil(b bool)`

 SetImageUrlNil sets the value for ImageUrl to be an explicit nil

### UnsetImageUrl
`func (o *KayakCar) UnsetImageUrl()`

UnsetImageUrl ensures that no value is present for ImageUrl, not even an explicit nil
### GetPickUp

`func (o *KayakCar) GetPickUp() KayakCarLocation`

GetPickUp returns the PickUp field if non-nil, zero value otherwise.

### GetPickUpOk

`func (o *KayakCar) GetPickUpOk() (*KayakCarLocation, bool)`

GetPickUpOk returns a tuple with the PickUp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPickUp

`func (o *KayakCar) SetPickUp(v KayakCarLocation)`

SetPickUp sets PickUp field to given value.


### GetDropOff

`func (o *KayakCar) GetDropOff() KayakCarLocation`

GetDropOff returns the DropOff field if non-nil, zero value otherwise.

### GetDropOffOk

`func (o *KayakCar) GetDropOffOk() (*KayakCarLocation, bool)`

GetDropOffOk returns a tuple with the DropOff field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDropOff

`func (o *KayakCar) SetDropOff(v KayakCarLocation)`

SetDropOff sets DropOff field to given value.


### GetOffersCount

`func (o *KayakCar) GetOffersCount() int64`

GetOffersCount returns the OffersCount field if non-nil, zero value otherwise.

### GetOffersCountOk

`func (o *KayakCar) GetOffersCountOk() (*int64, bool)`

GetOffersCountOk returns a tuple with the OffersCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffersCount

`func (o *KayakCar) SetOffersCount(v int64)`

SetOffersCount sets OffersCount field to given value.


### GetOffers

`func (o *KayakCar) GetOffers() []KayakCarOffer`

GetOffers returns the Offers field if non-nil, zero value otherwise.

### GetOffersOk

`func (o *KayakCar) GetOffersOk() (*[]KayakCarOffer, bool)`

GetOffersOk returns a tuple with the Offers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffers

`func (o *KayakCar) SetOffers(v []KayakCarOffer)`

SetOffers sets Offers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


