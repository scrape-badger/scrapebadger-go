# KayakHotelDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**HotelId** | **int64** |  | 
**Name** | **string** |  | 
**LocalName** | **NullableString** |  | 
**PropertyType** | **NullableString** |  | 
**Stars** | **NullableFloat64** |  | 
**Address** | **NullableString** |  | 
**City** | **NullableString** |  | 
**Neighborhood** | **NullableString** |  | 
**CountryCode** | **NullableString** |  | 
**Latitude** | **NullableFloat64** |  | 
**Longitude** | **NullableFloat64** |  | 
**Phone** | **NullableString** |  | 
**CheckInTime** | **NullableString** |  | 
**CheckOutTime** | **NullableString** |  | 
**Description** | **NullableString** |  | 
**Policies** | [**[]KayakPolicy**](KayakPolicy.md) |  | 
**TopAmenities** | [**[]KayakNamedCode**](KayakNamedCode.md) |  | 
**AmenityGroups** | [**[]KayakAmenityGroup**](KayakAmenityGroup.md) |  | 
**Photos** | [**[]KayakPhoto**](KayakPhoto.md) |  | 
**TopLandmarks** | [**[]KayakNearbyPlace**](KayakNearbyPlace.md) |  | 
**NearbyLandmarks** | [**[]KayakNearbyPlace**](KayakNearbyPlace.md) |  | 
**NearbyTransport** | [**[]KayakNearbyPlace**](KayakNearbyPlace.md) |  | 
**Airports** | [**[]KayakNearbyPlace**](KayakNearbyPlace.md) |  | 

## Methods

### NewKayakHotelDetails

`func NewKayakHotelDetails(market string, hotelId int64, name string, localName NullableString, propertyType NullableString, stars NullableFloat64, address NullableString, city NullableString, neighborhood NullableString, countryCode NullableString, latitude NullableFloat64, longitude NullableFloat64, phone NullableString, checkInTime NullableString, checkOutTime NullableString, description NullableString, policies []KayakPolicy, topAmenities []KayakNamedCode, amenityGroups []KayakAmenityGroup, photos []KayakPhoto, topLandmarks []KayakNearbyPlace, nearbyLandmarks []KayakNearbyPlace, nearbyTransport []KayakNearbyPlace, airports []KayakNearbyPlace, ) *KayakHotelDetails`

NewKayakHotelDetails instantiates a new KayakHotelDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakHotelDetailsWithDefaults

`func NewKayakHotelDetailsWithDefaults() *KayakHotelDetails`

NewKayakHotelDetailsWithDefaults instantiates a new KayakHotelDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakHotelDetails) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakHotelDetails) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakHotelDetails) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetHotelId

`func (o *KayakHotelDetails) GetHotelId() int64`

GetHotelId returns the HotelId field if non-nil, zero value otherwise.

### GetHotelIdOk

`func (o *KayakHotelDetails) GetHotelIdOk() (*int64, bool)`

GetHotelIdOk returns a tuple with the HotelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHotelId

`func (o *KayakHotelDetails) SetHotelId(v int64)`

SetHotelId sets HotelId field to given value.


### GetName

`func (o *KayakHotelDetails) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *KayakHotelDetails) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *KayakHotelDetails) SetName(v string)`

SetName sets Name field to given value.


### GetLocalName

`func (o *KayakHotelDetails) GetLocalName() string`

GetLocalName returns the LocalName field if non-nil, zero value otherwise.

### GetLocalNameOk

`func (o *KayakHotelDetails) GetLocalNameOk() (*string, bool)`

GetLocalNameOk returns a tuple with the LocalName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalName

`func (o *KayakHotelDetails) SetLocalName(v string)`

SetLocalName sets LocalName field to given value.


### SetLocalNameNil

`func (o *KayakHotelDetails) SetLocalNameNil(b bool)`

 SetLocalNameNil sets the value for LocalName to be an explicit nil

### UnsetLocalName
`func (o *KayakHotelDetails) UnsetLocalName()`

UnsetLocalName ensures that no value is present for LocalName, not even an explicit nil
### GetPropertyType

`func (o *KayakHotelDetails) GetPropertyType() string`

GetPropertyType returns the PropertyType field if non-nil, zero value otherwise.

### GetPropertyTypeOk

`func (o *KayakHotelDetails) GetPropertyTypeOk() (*string, bool)`

GetPropertyTypeOk returns a tuple with the PropertyType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPropertyType

`func (o *KayakHotelDetails) SetPropertyType(v string)`

SetPropertyType sets PropertyType field to given value.


### SetPropertyTypeNil

`func (o *KayakHotelDetails) SetPropertyTypeNil(b bool)`

 SetPropertyTypeNil sets the value for PropertyType to be an explicit nil

### UnsetPropertyType
`func (o *KayakHotelDetails) UnsetPropertyType()`

UnsetPropertyType ensures that no value is present for PropertyType, not even an explicit nil
### GetStars

`func (o *KayakHotelDetails) GetStars() float64`

GetStars returns the Stars field if non-nil, zero value otherwise.

### GetStarsOk

`func (o *KayakHotelDetails) GetStarsOk() (*float64, bool)`

GetStarsOk returns a tuple with the Stars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStars

`func (o *KayakHotelDetails) SetStars(v float64)`

SetStars sets Stars field to given value.


### SetStarsNil

`func (o *KayakHotelDetails) SetStarsNil(b bool)`

 SetStarsNil sets the value for Stars to be an explicit nil

### UnsetStars
`func (o *KayakHotelDetails) UnsetStars()`

UnsetStars ensures that no value is present for Stars, not even an explicit nil
### GetAddress

`func (o *KayakHotelDetails) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *KayakHotelDetails) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *KayakHotelDetails) SetAddress(v string)`

SetAddress sets Address field to given value.


### SetAddressNil

`func (o *KayakHotelDetails) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *KayakHotelDetails) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetCity

`func (o *KayakHotelDetails) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *KayakHotelDetails) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *KayakHotelDetails) SetCity(v string)`

SetCity sets City field to given value.


### SetCityNil

`func (o *KayakHotelDetails) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *KayakHotelDetails) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetNeighborhood

`func (o *KayakHotelDetails) GetNeighborhood() string`

GetNeighborhood returns the Neighborhood field if non-nil, zero value otherwise.

### GetNeighborhoodOk

`func (o *KayakHotelDetails) GetNeighborhoodOk() (*string, bool)`

GetNeighborhoodOk returns a tuple with the Neighborhood field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNeighborhood

`func (o *KayakHotelDetails) SetNeighborhood(v string)`

SetNeighborhood sets Neighborhood field to given value.


### SetNeighborhoodNil

`func (o *KayakHotelDetails) SetNeighborhoodNil(b bool)`

 SetNeighborhoodNil sets the value for Neighborhood to be an explicit nil

### UnsetNeighborhood
`func (o *KayakHotelDetails) UnsetNeighborhood()`

UnsetNeighborhood ensures that no value is present for Neighborhood, not even an explicit nil
### GetCountryCode

`func (o *KayakHotelDetails) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *KayakHotelDetails) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *KayakHotelDetails) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.


### SetCountryCodeNil

`func (o *KayakHotelDetails) SetCountryCodeNil(b bool)`

 SetCountryCodeNil sets the value for CountryCode to be an explicit nil

### UnsetCountryCode
`func (o *KayakHotelDetails) UnsetCountryCode()`

UnsetCountryCode ensures that no value is present for CountryCode, not even an explicit nil
### GetLatitude

`func (o *KayakHotelDetails) GetLatitude() float64`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *KayakHotelDetails) GetLatitudeOk() (*float64, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *KayakHotelDetails) SetLatitude(v float64)`

SetLatitude sets Latitude field to given value.


### SetLatitudeNil

`func (o *KayakHotelDetails) SetLatitudeNil(b bool)`

 SetLatitudeNil sets the value for Latitude to be an explicit nil

### UnsetLatitude
`func (o *KayakHotelDetails) UnsetLatitude()`

UnsetLatitude ensures that no value is present for Latitude, not even an explicit nil
### GetLongitude

`func (o *KayakHotelDetails) GetLongitude() float64`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *KayakHotelDetails) GetLongitudeOk() (*float64, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *KayakHotelDetails) SetLongitude(v float64)`

SetLongitude sets Longitude field to given value.


### SetLongitudeNil

`func (o *KayakHotelDetails) SetLongitudeNil(b bool)`

 SetLongitudeNil sets the value for Longitude to be an explicit nil

### UnsetLongitude
`func (o *KayakHotelDetails) UnsetLongitude()`

UnsetLongitude ensures that no value is present for Longitude, not even an explicit nil
### GetPhone

`func (o *KayakHotelDetails) GetPhone() string`

GetPhone returns the Phone field if non-nil, zero value otherwise.

### GetPhoneOk

`func (o *KayakHotelDetails) GetPhoneOk() (*string, bool)`

GetPhoneOk returns a tuple with the Phone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhone

`func (o *KayakHotelDetails) SetPhone(v string)`

SetPhone sets Phone field to given value.


### SetPhoneNil

`func (o *KayakHotelDetails) SetPhoneNil(b bool)`

 SetPhoneNil sets the value for Phone to be an explicit nil

### UnsetPhone
`func (o *KayakHotelDetails) UnsetPhone()`

UnsetPhone ensures that no value is present for Phone, not even an explicit nil
### GetCheckInTime

`func (o *KayakHotelDetails) GetCheckInTime() string`

GetCheckInTime returns the CheckInTime field if non-nil, zero value otherwise.

### GetCheckInTimeOk

`func (o *KayakHotelDetails) GetCheckInTimeOk() (*string, bool)`

GetCheckInTimeOk returns a tuple with the CheckInTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckInTime

`func (o *KayakHotelDetails) SetCheckInTime(v string)`

SetCheckInTime sets CheckInTime field to given value.


### SetCheckInTimeNil

`func (o *KayakHotelDetails) SetCheckInTimeNil(b bool)`

 SetCheckInTimeNil sets the value for CheckInTime to be an explicit nil

### UnsetCheckInTime
`func (o *KayakHotelDetails) UnsetCheckInTime()`

UnsetCheckInTime ensures that no value is present for CheckInTime, not even an explicit nil
### GetCheckOutTime

`func (o *KayakHotelDetails) GetCheckOutTime() string`

GetCheckOutTime returns the CheckOutTime field if non-nil, zero value otherwise.

### GetCheckOutTimeOk

`func (o *KayakHotelDetails) GetCheckOutTimeOk() (*string, bool)`

GetCheckOutTimeOk returns a tuple with the CheckOutTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckOutTime

`func (o *KayakHotelDetails) SetCheckOutTime(v string)`

SetCheckOutTime sets CheckOutTime field to given value.


### SetCheckOutTimeNil

`func (o *KayakHotelDetails) SetCheckOutTimeNil(b bool)`

 SetCheckOutTimeNil sets the value for CheckOutTime to be an explicit nil

### UnsetCheckOutTime
`func (o *KayakHotelDetails) UnsetCheckOutTime()`

UnsetCheckOutTime ensures that no value is present for CheckOutTime, not even an explicit nil
### GetDescription

`func (o *KayakHotelDetails) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *KayakHotelDetails) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *KayakHotelDetails) SetDescription(v string)`

SetDescription sets Description field to given value.


### SetDescriptionNil

`func (o *KayakHotelDetails) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *KayakHotelDetails) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetPolicies

`func (o *KayakHotelDetails) GetPolicies() []KayakPolicy`

GetPolicies returns the Policies field if non-nil, zero value otherwise.

### GetPoliciesOk

`func (o *KayakHotelDetails) GetPoliciesOk() (*[]KayakPolicy, bool)`

GetPoliciesOk returns a tuple with the Policies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicies

`func (o *KayakHotelDetails) SetPolicies(v []KayakPolicy)`

SetPolicies sets Policies field to given value.


### GetTopAmenities

`func (o *KayakHotelDetails) GetTopAmenities() []KayakNamedCode`

GetTopAmenities returns the TopAmenities field if non-nil, zero value otherwise.

### GetTopAmenitiesOk

`func (o *KayakHotelDetails) GetTopAmenitiesOk() (*[]KayakNamedCode, bool)`

GetTopAmenitiesOk returns a tuple with the TopAmenities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopAmenities

`func (o *KayakHotelDetails) SetTopAmenities(v []KayakNamedCode)`

SetTopAmenities sets TopAmenities field to given value.


### GetAmenityGroups

`func (o *KayakHotelDetails) GetAmenityGroups() []KayakAmenityGroup`

GetAmenityGroups returns the AmenityGroups field if non-nil, zero value otherwise.

### GetAmenityGroupsOk

`func (o *KayakHotelDetails) GetAmenityGroupsOk() (*[]KayakAmenityGroup, bool)`

GetAmenityGroupsOk returns a tuple with the AmenityGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmenityGroups

`func (o *KayakHotelDetails) SetAmenityGroups(v []KayakAmenityGroup)`

SetAmenityGroups sets AmenityGroups field to given value.


### GetPhotos

`func (o *KayakHotelDetails) GetPhotos() []KayakPhoto`

GetPhotos returns the Photos field if non-nil, zero value otherwise.

### GetPhotosOk

`func (o *KayakHotelDetails) GetPhotosOk() (*[]KayakPhoto, bool)`

GetPhotosOk returns a tuple with the Photos field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhotos

`func (o *KayakHotelDetails) SetPhotos(v []KayakPhoto)`

SetPhotos sets Photos field to given value.


### GetTopLandmarks

`func (o *KayakHotelDetails) GetTopLandmarks() []KayakNearbyPlace`

GetTopLandmarks returns the TopLandmarks field if non-nil, zero value otherwise.

### GetTopLandmarksOk

`func (o *KayakHotelDetails) GetTopLandmarksOk() (*[]KayakNearbyPlace, bool)`

GetTopLandmarksOk returns a tuple with the TopLandmarks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopLandmarks

`func (o *KayakHotelDetails) SetTopLandmarks(v []KayakNearbyPlace)`

SetTopLandmarks sets TopLandmarks field to given value.


### GetNearbyLandmarks

`func (o *KayakHotelDetails) GetNearbyLandmarks() []KayakNearbyPlace`

GetNearbyLandmarks returns the NearbyLandmarks field if non-nil, zero value otherwise.

### GetNearbyLandmarksOk

`func (o *KayakHotelDetails) GetNearbyLandmarksOk() (*[]KayakNearbyPlace, bool)`

GetNearbyLandmarksOk returns a tuple with the NearbyLandmarks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNearbyLandmarks

`func (o *KayakHotelDetails) SetNearbyLandmarks(v []KayakNearbyPlace)`

SetNearbyLandmarks sets NearbyLandmarks field to given value.


### GetNearbyTransport

`func (o *KayakHotelDetails) GetNearbyTransport() []KayakNearbyPlace`

GetNearbyTransport returns the NearbyTransport field if non-nil, zero value otherwise.

### GetNearbyTransportOk

`func (o *KayakHotelDetails) GetNearbyTransportOk() (*[]KayakNearbyPlace, bool)`

GetNearbyTransportOk returns a tuple with the NearbyTransport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNearbyTransport

`func (o *KayakHotelDetails) SetNearbyTransport(v []KayakNearbyPlace)`

SetNearbyTransport sets NearbyTransport field to given value.


### GetAirports

`func (o *KayakHotelDetails) GetAirports() []KayakNearbyPlace`

GetAirports returns the Airports field if non-nil, zero value otherwise.

### GetAirportsOk

`func (o *KayakHotelDetails) GetAirportsOk() (*[]KayakNearbyPlace, bool)`

GetAirportsOk returns a tuple with the Airports field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirports

`func (o *KayakHotelDetails) SetAirports(v []KayakNearbyPlace)`

SetAirports sets Airports field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


