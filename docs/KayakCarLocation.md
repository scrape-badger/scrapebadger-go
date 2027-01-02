# KayakCarLocation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **NullableString** |  | 
**Address** | **NullableString** |  | 
**City** | **NullableString** |  | 
**AirportCode** | **NullableString** |  | 
**Latitude** | **NullableFloat64** |  | 
**Longitude** | **NullableFloat64** |  | 
**Distance** | **NullableString** | Distance as the site writes it. | 
**Rating** | [**NullableKayakRating**](KayakRating.md) | The desk&#39;s score out of 10. | 

## Methods

### NewKayakCarLocation

`func NewKayakCarLocation(name NullableString, address NullableString, city NullableString, airportCode NullableString, latitude NullableFloat64, longitude NullableFloat64, distance NullableString, rating NullableKayakRating, ) *KayakCarLocation`

NewKayakCarLocation instantiates a new KayakCarLocation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakCarLocationWithDefaults

`func NewKayakCarLocationWithDefaults() *KayakCarLocation`

NewKayakCarLocationWithDefaults instantiates a new KayakCarLocation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *KayakCarLocation) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *KayakCarLocation) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *KayakCarLocation) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *KayakCarLocation) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *KayakCarLocation) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetAddress

`func (o *KayakCarLocation) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *KayakCarLocation) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *KayakCarLocation) SetAddress(v string)`

SetAddress sets Address field to given value.


### SetAddressNil

`func (o *KayakCarLocation) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *KayakCarLocation) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetCity

`func (o *KayakCarLocation) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *KayakCarLocation) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *KayakCarLocation) SetCity(v string)`

SetCity sets City field to given value.


### SetCityNil

`func (o *KayakCarLocation) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *KayakCarLocation) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetAirportCode

`func (o *KayakCarLocation) GetAirportCode() string`

GetAirportCode returns the AirportCode field if non-nil, zero value otherwise.

### GetAirportCodeOk

`func (o *KayakCarLocation) GetAirportCodeOk() (*string, bool)`

GetAirportCodeOk returns a tuple with the AirportCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirportCode

`func (o *KayakCarLocation) SetAirportCode(v string)`

SetAirportCode sets AirportCode field to given value.


### SetAirportCodeNil

`func (o *KayakCarLocation) SetAirportCodeNil(b bool)`

 SetAirportCodeNil sets the value for AirportCode to be an explicit nil

### UnsetAirportCode
`func (o *KayakCarLocation) UnsetAirportCode()`

UnsetAirportCode ensures that no value is present for AirportCode, not even an explicit nil
### GetLatitude

`func (o *KayakCarLocation) GetLatitude() float64`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *KayakCarLocation) GetLatitudeOk() (*float64, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *KayakCarLocation) SetLatitude(v float64)`

SetLatitude sets Latitude field to given value.


### SetLatitudeNil

`func (o *KayakCarLocation) SetLatitudeNil(b bool)`

 SetLatitudeNil sets the value for Latitude to be an explicit nil

### UnsetLatitude
`func (o *KayakCarLocation) UnsetLatitude()`

UnsetLatitude ensures that no value is present for Latitude, not even an explicit nil
### GetLongitude

`func (o *KayakCarLocation) GetLongitude() float64`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *KayakCarLocation) GetLongitudeOk() (*float64, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *KayakCarLocation) SetLongitude(v float64)`

SetLongitude sets Longitude field to given value.


### SetLongitudeNil

`func (o *KayakCarLocation) SetLongitudeNil(b bool)`

 SetLongitudeNil sets the value for Longitude to be an explicit nil

### UnsetLongitude
`func (o *KayakCarLocation) UnsetLongitude()`

UnsetLongitude ensures that no value is present for Longitude, not even an explicit nil
### GetDistance

`func (o *KayakCarLocation) GetDistance() string`

GetDistance returns the Distance field if non-nil, zero value otherwise.

### GetDistanceOk

`func (o *KayakCarLocation) GetDistanceOk() (*string, bool)`

GetDistanceOk returns a tuple with the Distance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistance

`func (o *KayakCarLocation) SetDistance(v string)`

SetDistance sets Distance field to given value.


### SetDistanceNil

`func (o *KayakCarLocation) SetDistanceNil(b bool)`

 SetDistanceNil sets the value for Distance to be an explicit nil

### UnsetDistance
`func (o *KayakCarLocation) UnsetDistance()`

UnsetDistance ensures that no value is present for Distance, not even an explicit nil
### GetRating

`func (o *KayakCarLocation) GetRating() KayakRating`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *KayakCarLocation) GetRatingOk() (*KayakRating, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *KayakCarLocation) SetRating(v KayakRating)`

SetRating sets Rating field to given value.


### SetRatingNil

`func (o *KayakCarLocation) SetRatingNil(b bool)`

 SetRatingNil sets the value for Rating to be an explicit nil

### UnsetRating
`func (o *KayakCarLocation) UnsetRating()`

UnsetRating ensures that no value is present for Rating, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


