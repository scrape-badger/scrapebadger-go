# KayakPlace

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PlaceId** | **string** | PlaceID names the place in the hotel and car searches, such as city:28501. | 
**Type** | **string** |  | 
**Name** | **string** |  | 
**DisplayName** | **string** |  | 
**AirportCode** | **NullableString** |  | 
**CityId** | **NullableString** |  | 
**City** | **NullableString** |  | 
**Region** | **NullableString** |  | 
**Country** | **NullableString** |  | 
**CountryCode** | **NullableString** |  | 
**Latitude** | **NullableFloat64** |  | 
**Longitude** | **NullableFloat64** |  | 
**Timezone** | **NullableString** | IANA time zone. | 

## Methods

### NewKayakPlace

`func NewKayakPlace(placeId string, type_ string, name string, displayName string, airportCode NullableString, cityId NullableString, city NullableString, region NullableString, country NullableString, countryCode NullableString, latitude NullableFloat64, longitude NullableFloat64, timezone NullableString, ) *KayakPlace`

NewKayakPlace instantiates a new KayakPlace object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakPlaceWithDefaults

`func NewKayakPlaceWithDefaults() *KayakPlace`

NewKayakPlaceWithDefaults instantiates a new KayakPlace object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlaceId

`func (o *KayakPlace) GetPlaceId() string`

GetPlaceId returns the PlaceId field if non-nil, zero value otherwise.

### GetPlaceIdOk

`func (o *KayakPlace) GetPlaceIdOk() (*string, bool)`

GetPlaceIdOk returns a tuple with the PlaceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaceId

`func (o *KayakPlace) SetPlaceId(v string)`

SetPlaceId sets PlaceId field to given value.


### GetType

`func (o *KayakPlace) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *KayakPlace) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *KayakPlace) SetType(v string)`

SetType sets Type field to given value.


### GetName

`func (o *KayakPlace) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *KayakPlace) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *KayakPlace) SetName(v string)`

SetName sets Name field to given value.


### GetDisplayName

`func (o *KayakPlace) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *KayakPlace) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *KayakPlace) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.


### GetAirportCode

`func (o *KayakPlace) GetAirportCode() string`

GetAirportCode returns the AirportCode field if non-nil, zero value otherwise.

### GetAirportCodeOk

`func (o *KayakPlace) GetAirportCodeOk() (*string, bool)`

GetAirportCodeOk returns a tuple with the AirportCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirportCode

`func (o *KayakPlace) SetAirportCode(v string)`

SetAirportCode sets AirportCode field to given value.


### SetAirportCodeNil

`func (o *KayakPlace) SetAirportCodeNil(b bool)`

 SetAirportCodeNil sets the value for AirportCode to be an explicit nil

### UnsetAirportCode
`func (o *KayakPlace) UnsetAirportCode()`

UnsetAirportCode ensures that no value is present for AirportCode, not even an explicit nil
### GetCityId

`func (o *KayakPlace) GetCityId() string`

GetCityId returns the CityId field if non-nil, zero value otherwise.

### GetCityIdOk

`func (o *KayakPlace) GetCityIdOk() (*string, bool)`

GetCityIdOk returns a tuple with the CityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCityId

`func (o *KayakPlace) SetCityId(v string)`

SetCityId sets CityId field to given value.


### SetCityIdNil

`func (o *KayakPlace) SetCityIdNil(b bool)`

 SetCityIdNil sets the value for CityId to be an explicit nil

### UnsetCityId
`func (o *KayakPlace) UnsetCityId()`

UnsetCityId ensures that no value is present for CityId, not even an explicit nil
### GetCity

`func (o *KayakPlace) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *KayakPlace) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *KayakPlace) SetCity(v string)`

SetCity sets City field to given value.


### SetCityNil

`func (o *KayakPlace) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *KayakPlace) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetRegion

`func (o *KayakPlace) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *KayakPlace) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *KayakPlace) SetRegion(v string)`

SetRegion sets Region field to given value.


### SetRegionNil

`func (o *KayakPlace) SetRegionNil(b bool)`

 SetRegionNil sets the value for Region to be an explicit nil

### UnsetRegion
`func (o *KayakPlace) UnsetRegion()`

UnsetRegion ensures that no value is present for Region, not even an explicit nil
### GetCountry

`func (o *KayakPlace) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *KayakPlace) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *KayakPlace) SetCountry(v string)`

SetCountry sets Country field to given value.


### SetCountryNil

`func (o *KayakPlace) SetCountryNil(b bool)`

 SetCountryNil sets the value for Country to be an explicit nil

### UnsetCountry
`func (o *KayakPlace) UnsetCountry()`

UnsetCountry ensures that no value is present for Country, not even an explicit nil
### GetCountryCode

`func (o *KayakPlace) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *KayakPlace) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *KayakPlace) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.


### SetCountryCodeNil

`func (o *KayakPlace) SetCountryCodeNil(b bool)`

 SetCountryCodeNil sets the value for CountryCode to be an explicit nil

### UnsetCountryCode
`func (o *KayakPlace) UnsetCountryCode()`

UnsetCountryCode ensures that no value is present for CountryCode, not even an explicit nil
### GetLatitude

`func (o *KayakPlace) GetLatitude() float64`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *KayakPlace) GetLatitudeOk() (*float64, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *KayakPlace) SetLatitude(v float64)`

SetLatitude sets Latitude field to given value.


### SetLatitudeNil

`func (o *KayakPlace) SetLatitudeNil(b bool)`

 SetLatitudeNil sets the value for Latitude to be an explicit nil

### UnsetLatitude
`func (o *KayakPlace) UnsetLatitude()`

UnsetLatitude ensures that no value is present for Latitude, not even an explicit nil
### GetLongitude

`func (o *KayakPlace) GetLongitude() float64`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *KayakPlace) GetLongitudeOk() (*float64, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *KayakPlace) SetLongitude(v float64)`

SetLongitude sets Longitude field to given value.


### SetLongitudeNil

`func (o *KayakPlace) SetLongitudeNil(b bool)`

 SetLongitudeNil sets the value for Longitude to be an explicit nil

### UnsetLongitude
`func (o *KayakPlace) UnsetLongitude()`

UnsetLongitude ensures that no value is present for Longitude, not even an explicit nil
### GetTimezone

`func (o *KayakPlace) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *KayakPlace) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *KayakPlace) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### SetTimezoneNil

`func (o *KayakPlace) SetTimezoneNil(b bool)`

 SetTimezoneNil sets the value for Timezone to be an explicit nil

### UnsetTimezone
`func (o *KayakPlace) UnsetTimezone()`

UnsetTimezone ensures that no value is present for Timezone, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


