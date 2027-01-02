# KayakExploreDestination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Airport** | **string** |  | 
**City** | **string** |  | 
**CityId** | **string** |  | 
**Country** | **string** |  | 
**CountryCode** | **string** |  | 
**Latitude** | **NullableFloat64** |  | 
**Longitude** | **NullableFloat64** |  | 
**Price** | **float64** |  | 
**OriginAirport** | **string** |  | 
**DepartureDate** | **NullableString** |  | 
**ReturnDate** | **NullableString** |  | 
**Days** | **int64** | Days of the trip. | 
**Airline** | [**NullableKayakAirline**](KayakAirline.md) |  | 
**Stops** | **int64** |  | 
**MaxDurationMinutes** | **NullableInt64** |  | 
**Url** | **string** | The same page on Kayak. | 

## Methods

### NewKayakExploreDestination

`func NewKayakExploreDestination(airport string, city string, cityId string, country string, countryCode string, latitude NullableFloat64, longitude NullableFloat64, price float64, originAirport string, departureDate NullableString, returnDate NullableString, days int64, airline NullableKayakAirline, stops int64, maxDurationMinutes NullableInt64, url string, ) *KayakExploreDestination`

NewKayakExploreDestination instantiates a new KayakExploreDestination object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakExploreDestinationWithDefaults

`func NewKayakExploreDestinationWithDefaults() *KayakExploreDestination`

NewKayakExploreDestinationWithDefaults instantiates a new KayakExploreDestination object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAirport

`func (o *KayakExploreDestination) GetAirport() string`

GetAirport returns the Airport field if non-nil, zero value otherwise.

### GetAirportOk

`func (o *KayakExploreDestination) GetAirportOk() (*string, bool)`

GetAirportOk returns a tuple with the Airport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirport

`func (o *KayakExploreDestination) SetAirport(v string)`

SetAirport sets Airport field to given value.


### GetCity

`func (o *KayakExploreDestination) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *KayakExploreDestination) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *KayakExploreDestination) SetCity(v string)`

SetCity sets City field to given value.


### GetCityId

`func (o *KayakExploreDestination) GetCityId() string`

GetCityId returns the CityId field if non-nil, zero value otherwise.

### GetCityIdOk

`func (o *KayakExploreDestination) GetCityIdOk() (*string, bool)`

GetCityIdOk returns a tuple with the CityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCityId

`func (o *KayakExploreDestination) SetCityId(v string)`

SetCityId sets CityId field to given value.


### GetCountry

`func (o *KayakExploreDestination) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *KayakExploreDestination) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *KayakExploreDestination) SetCountry(v string)`

SetCountry sets Country field to given value.


### GetCountryCode

`func (o *KayakExploreDestination) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *KayakExploreDestination) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *KayakExploreDestination) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.


### GetLatitude

`func (o *KayakExploreDestination) GetLatitude() float64`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *KayakExploreDestination) GetLatitudeOk() (*float64, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *KayakExploreDestination) SetLatitude(v float64)`

SetLatitude sets Latitude field to given value.


### SetLatitudeNil

`func (o *KayakExploreDestination) SetLatitudeNil(b bool)`

 SetLatitudeNil sets the value for Latitude to be an explicit nil

### UnsetLatitude
`func (o *KayakExploreDestination) UnsetLatitude()`

UnsetLatitude ensures that no value is present for Latitude, not even an explicit nil
### GetLongitude

`func (o *KayakExploreDestination) GetLongitude() float64`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *KayakExploreDestination) GetLongitudeOk() (*float64, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *KayakExploreDestination) SetLongitude(v float64)`

SetLongitude sets Longitude field to given value.


### SetLongitudeNil

`func (o *KayakExploreDestination) SetLongitudeNil(b bool)`

 SetLongitudeNil sets the value for Longitude to be an explicit nil

### UnsetLongitude
`func (o *KayakExploreDestination) UnsetLongitude()`

UnsetLongitude ensures that no value is present for Longitude, not even an explicit nil
### GetPrice

`func (o *KayakExploreDestination) GetPrice() float64`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *KayakExploreDestination) GetPriceOk() (*float64, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *KayakExploreDestination) SetPrice(v float64)`

SetPrice sets Price field to given value.


### GetOriginAirport

`func (o *KayakExploreDestination) GetOriginAirport() string`

GetOriginAirport returns the OriginAirport field if non-nil, zero value otherwise.

### GetOriginAirportOk

`func (o *KayakExploreDestination) GetOriginAirportOk() (*string, bool)`

GetOriginAirportOk returns a tuple with the OriginAirport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginAirport

`func (o *KayakExploreDestination) SetOriginAirport(v string)`

SetOriginAirport sets OriginAirport field to given value.


### GetDepartureDate

`func (o *KayakExploreDestination) GetDepartureDate() string`

GetDepartureDate returns the DepartureDate field if non-nil, zero value otherwise.

### GetDepartureDateOk

`func (o *KayakExploreDestination) GetDepartureDateOk() (*string, bool)`

GetDepartureDateOk returns a tuple with the DepartureDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDepartureDate

`func (o *KayakExploreDestination) SetDepartureDate(v string)`

SetDepartureDate sets DepartureDate field to given value.


### SetDepartureDateNil

`func (o *KayakExploreDestination) SetDepartureDateNil(b bool)`

 SetDepartureDateNil sets the value for DepartureDate to be an explicit nil

### UnsetDepartureDate
`func (o *KayakExploreDestination) UnsetDepartureDate()`

UnsetDepartureDate ensures that no value is present for DepartureDate, not even an explicit nil
### GetReturnDate

`func (o *KayakExploreDestination) GetReturnDate() string`

GetReturnDate returns the ReturnDate field if non-nil, zero value otherwise.

### GetReturnDateOk

`func (o *KayakExploreDestination) GetReturnDateOk() (*string, bool)`

GetReturnDateOk returns a tuple with the ReturnDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReturnDate

`func (o *KayakExploreDestination) SetReturnDate(v string)`

SetReturnDate sets ReturnDate field to given value.


### SetReturnDateNil

`func (o *KayakExploreDestination) SetReturnDateNil(b bool)`

 SetReturnDateNil sets the value for ReturnDate to be an explicit nil

### UnsetReturnDate
`func (o *KayakExploreDestination) UnsetReturnDate()`

UnsetReturnDate ensures that no value is present for ReturnDate, not even an explicit nil
### GetDays

`func (o *KayakExploreDestination) GetDays() int64`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *KayakExploreDestination) GetDaysOk() (*int64, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *KayakExploreDestination) SetDays(v int64)`

SetDays sets Days field to given value.


### GetAirline

`func (o *KayakExploreDestination) GetAirline() KayakAirline`

GetAirline returns the Airline field if non-nil, zero value otherwise.

### GetAirlineOk

`func (o *KayakExploreDestination) GetAirlineOk() (*KayakAirline, bool)`

GetAirlineOk returns a tuple with the Airline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirline

`func (o *KayakExploreDestination) SetAirline(v KayakAirline)`

SetAirline sets Airline field to given value.


### SetAirlineNil

`func (o *KayakExploreDestination) SetAirlineNil(b bool)`

 SetAirlineNil sets the value for Airline to be an explicit nil

### UnsetAirline
`func (o *KayakExploreDestination) UnsetAirline()`

UnsetAirline ensures that no value is present for Airline, not even an explicit nil
### GetStops

`func (o *KayakExploreDestination) GetStops() int64`

GetStops returns the Stops field if non-nil, zero value otherwise.

### GetStopsOk

`func (o *KayakExploreDestination) GetStopsOk() (*int64, bool)`

GetStopsOk returns a tuple with the Stops field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStops

`func (o *KayakExploreDestination) SetStops(v int64)`

SetStops sets Stops field to given value.


### GetMaxDurationMinutes

`func (o *KayakExploreDestination) GetMaxDurationMinutes() int64`

GetMaxDurationMinutes returns the MaxDurationMinutes field if non-nil, zero value otherwise.

### GetMaxDurationMinutesOk

`func (o *KayakExploreDestination) GetMaxDurationMinutesOk() (*int64, bool)`

GetMaxDurationMinutesOk returns a tuple with the MaxDurationMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxDurationMinutes

`func (o *KayakExploreDestination) SetMaxDurationMinutes(v int64)`

SetMaxDurationMinutes sets MaxDurationMinutes field to given value.


### SetMaxDurationMinutesNil

`func (o *KayakExploreDestination) SetMaxDurationMinutesNil(b bool)`

 SetMaxDurationMinutesNil sets the value for MaxDurationMinutes to be an explicit nil

### UnsetMaxDurationMinutes
`func (o *KayakExploreDestination) UnsetMaxDurationMinutes()`

UnsetMaxDurationMinutes ensures that no value is present for MaxDurationMinutes, not even an explicit nil
### GetUrl

`func (o *KayakExploreDestination) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *KayakExploreDestination) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *KayakExploreDestination) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


