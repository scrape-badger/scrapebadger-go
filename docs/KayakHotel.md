# KayakHotel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HotelId** | **int64** |  | 
**Name** | **string** |  | 
**PropertyType** | **NullableString** |  | 
**Stars** | **NullableFloat64** |  | 
**Rating** | [**NullableKayakRating**](KayakRating.md) |  | 
**PricePerNight** | **NullableFloat64** | Price of a night, before taxes. | 
**TotalPrice** | **NullableFloat64** | Price of the whole stay, with taxes and fees. | 
**HighestPricePerNight** | **NullableFloat64** | The highest price Kayak has seen for this hotel, null when it has none. | 
**SavingsPercent** | **NullableFloat64** | How far Kayak says the price is below the usual one, null when it is not. | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**Latitude** | **NullableFloat64** |  | 
**Longitude** | **NullableFloat64** |  | 
**City** | **NullableString** |  | 
**Neighborhood** | **NullableString** |  | 
**Distance** | **NullableString** | Distance as the site writes it. | 
**Brand** | **NullableString** |  | 
**Phone** | **NullableString** |  | 
**WebsiteUrl** | **NullableString** |  | 
**Description** | **NullableString** |  | 
**Amenities** | [**[]KayakNamedCode**](KayakNamedCode.md) |  | 
**Images** | **[]string** |  | 
**OffersCount** | **int64** | How many offers there are in all. | 
**Offers** | [**[]KayakHotelOffer**](KayakHotelOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. | 
**Url** | **string** | The same page on Kayak. | 

## Methods

### NewKayakHotel

`func NewKayakHotel(hotelId int64, name string, propertyType NullableString, stars NullableFloat64, rating NullableKayakRating, pricePerNight NullableFloat64, totalPrice NullableFloat64, highestPricePerNight NullableFloat64, savingsPercent NullableFloat64, currency string, latitude NullableFloat64, longitude NullableFloat64, city NullableString, neighborhood NullableString, distance NullableString, brand NullableString, phone NullableString, websiteUrl NullableString, description NullableString, amenities []KayakNamedCode, images []string, offersCount int64, offers []KayakHotelOffer, url string, ) *KayakHotel`

NewKayakHotel instantiates a new KayakHotel object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakHotelWithDefaults

`func NewKayakHotelWithDefaults() *KayakHotel`

NewKayakHotelWithDefaults instantiates a new KayakHotel object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHotelId

`func (o *KayakHotel) GetHotelId() int64`

GetHotelId returns the HotelId field if non-nil, zero value otherwise.

### GetHotelIdOk

`func (o *KayakHotel) GetHotelIdOk() (*int64, bool)`

GetHotelIdOk returns a tuple with the HotelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHotelId

`func (o *KayakHotel) SetHotelId(v int64)`

SetHotelId sets HotelId field to given value.


### GetName

`func (o *KayakHotel) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *KayakHotel) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *KayakHotel) SetName(v string)`

SetName sets Name field to given value.


### GetPropertyType

`func (o *KayakHotel) GetPropertyType() string`

GetPropertyType returns the PropertyType field if non-nil, zero value otherwise.

### GetPropertyTypeOk

`func (o *KayakHotel) GetPropertyTypeOk() (*string, bool)`

GetPropertyTypeOk returns a tuple with the PropertyType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPropertyType

`func (o *KayakHotel) SetPropertyType(v string)`

SetPropertyType sets PropertyType field to given value.


### SetPropertyTypeNil

`func (o *KayakHotel) SetPropertyTypeNil(b bool)`

 SetPropertyTypeNil sets the value for PropertyType to be an explicit nil

### UnsetPropertyType
`func (o *KayakHotel) UnsetPropertyType()`

UnsetPropertyType ensures that no value is present for PropertyType, not even an explicit nil
### GetStars

`func (o *KayakHotel) GetStars() float64`

GetStars returns the Stars field if non-nil, zero value otherwise.

### GetStarsOk

`func (o *KayakHotel) GetStarsOk() (*float64, bool)`

GetStarsOk returns a tuple with the Stars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStars

`func (o *KayakHotel) SetStars(v float64)`

SetStars sets Stars field to given value.


### SetStarsNil

`func (o *KayakHotel) SetStarsNil(b bool)`

 SetStarsNil sets the value for Stars to be an explicit nil

### UnsetStars
`func (o *KayakHotel) UnsetStars()`

UnsetStars ensures that no value is present for Stars, not even an explicit nil
### GetRating

`func (o *KayakHotel) GetRating() KayakRating`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *KayakHotel) GetRatingOk() (*KayakRating, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *KayakHotel) SetRating(v KayakRating)`

SetRating sets Rating field to given value.


### SetRatingNil

`func (o *KayakHotel) SetRatingNil(b bool)`

 SetRatingNil sets the value for Rating to be an explicit nil

### UnsetRating
`func (o *KayakHotel) UnsetRating()`

UnsetRating ensures that no value is present for Rating, not even an explicit nil
### GetPricePerNight

`func (o *KayakHotel) GetPricePerNight() float64`

GetPricePerNight returns the PricePerNight field if non-nil, zero value otherwise.

### GetPricePerNightOk

`func (o *KayakHotel) GetPricePerNightOk() (*float64, bool)`

GetPricePerNightOk returns a tuple with the PricePerNight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricePerNight

`func (o *KayakHotel) SetPricePerNight(v float64)`

SetPricePerNight sets PricePerNight field to given value.


### SetPricePerNightNil

`func (o *KayakHotel) SetPricePerNightNil(b bool)`

 SetPricePerNightNil sets the value for PricePerNight to be an explicit nil

### UnsetPricePerNight
`func (o *KayakHotel) UnsetPricePerNight()`

UnsetPricePerNight ensures that no value is present for PricePerNight, not even an explicit nil
### GetTotalPrice

`func (o *KayakHotel) GetTotalPrice() float64`

GetTotalPrice returns the TotalPrice field if non-nil, zero value otherwise.

### GetTotalPriceOk

`func (o *KayakHotel) GetTotalPriceOk() (*float64, bool)`

GetTotalPriceOk returns a tuple with the TotalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPrice

`func (o *KayakHotel) SetTotalPrice(v float64)`

SetTotalPrice sets TotalPrice field to given value.


### SetTotalPriceNil

`func (o *KayakHotel) SetTotalPriceNil(b bool)`

 SetTotalPriceNil sets the value for TotalPrice to be an explicit nil

### UnsetTotalPrice
`func (o *KayakHotel) UnsetTotalPrice()`

UnsetTotalPrice ensures that no value is present for TotalPrice, not even an explicit nil
### GetHighestPricePerNight

`func (o *KayakHotel) GetHighestPricePerNight() float64`

GetHighestPricePerNight returns the HighestPricePerNight field if non-nil, zero value otherwise.

### GetHighestPricePerNightOk

`func (o *KayakHotel) GetHighestPricePerNightOk() (*float64, bool)`

GetHighestPricePerNightOk returns a tuple with the HighestPricePerNight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHighestPricePerNight

`func (o *KayakHotel) SetHighestPricePerNight(v float64)`

SetHighestPricePerNight sets HighestPricePerNight field to given value.


### SetHighestPricePerNightNil

`func (o *KayakHotel) SetHighestPricePerNightNil(b bool)`

 SetHighestPricePerNightNil sets the value for HighestPricePerNight to be an explicit nil

### UnsetHighestPricePerNight
`func (o *KayakHotel) UnsetHighestPricePerNight()`

UnsetHighestPricePerNight ensures that no value is present for HighestPricePerNight, not even an explicit nil
### GetSavingsPercent

`func (o *KayakHotel) GetSavingsPercent() float64`

GetSavingsPercent returns the SavingsPercent field if non-nil, zero value otherwise.

### GetSavingsPercentOk

`func (o *KayakHotel) GetSavingsPercentOk() (*float64, bool)`

GetSavingsPercentOk returns a tuple with the SavingsPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSavingsPercent

`func (o *KayakHotel) SetSavingsPercent(v float64)`

SetSavingsPercent sets SavingsPercent field to given value.


### SetSavingsPercentNil

`func (o *KayakHotel) SetSavingsPercentNil(b bool)`

 SetSavingsPercentNil sets the value for SavingsPercent to be an explicit nil

### UnsetSavingsPercent
`func (o *KayakHotel) UnsetSavingsPercent()`

UnsetSavingsPercent ensures that no value is present for SavingsPercent, not even an explicit nil
### GetCurrency

`func (o *KayakHotel) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakHotel) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakHotel) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetLatitude

`func (o *KayakHotel) GetLatitude() float64`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *KayakHotel) GetLatitudeOk() (*float64, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *KayakHotel) SetLatitude(v float64)`

SetLatitude sets Latitude field to given value.


### SetLatitudeNil

`func (o *KayakHotel) SetLatitudeNil(b bool)`

 SetLatitudeNil sets the value for Latitude to be an explicit nil

### UnsetLatitude
`func (o *KayakHotel) UnsetLatitude()`

UnsetLatitude ensures that no value is present for Latitude, not even an explicit nil
### GetLongitude

`func (o *KayakHotel) GetLongitude() float64`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *KayakHotel) GetLongitudeOk() (*float64, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *KayakHotel) SetLongitude(v float64)`

SetLongitude sets Longitude field to given value.


### SetLongitudeNil

`func (o *KayakHotel) SetLongitudeNil(b bool)`

 SetLongitudeNil sets the value for Longitude to be an explicit nil

### UnsetLongitude
`func (o *KayakHotel) UnsetLongitude()`

UnsetLongitude ensures that no value is present for Longitude, not even an explicit nil
### GetCity

`func (o *KayakHotel) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *KayakHotel) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *KayakHotel) SetCity(v string)`

SetCity sets City field to given value.


### SetCityNil

`func (o *KayakHotel) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *KayakHotel) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetNeighborhood

`func (o *KayakHotel) GetNeighborhood() string`

GetNeighborhood returns the Neighborhood field if non-nil, zero value otherwise.

### GetNeighborhoodOk

`func (o *KayakHotel) GetNeighborhoodOk() (*string, bool)`

GetNeighborhoodOk returns a tuple with the Neighborhood field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNeighborhood

`func (o *KayakHotel) SetNeighborhood(v string)`

SetNeighborhood sets Neighborhood field to given value.


### SetNeighborhoodNil

`func (o *KayakHotel) SetNeighborhoodNil(b bool)`

 SetNeighborhoodNil sets the value for Neighborhood to be an explicit nil

### UnsetNeighborhood
`func (o *KayakHotel) UnsetNeighborhood()`

UnsetNeighborhood ensures that no value is present for Neighborhood, not even an explicit nil
### GetDistance

`func (o *KayakHotel) GetDistance() string`

GetDistance returns the Distance field if non-nil, zero value otherwise.

### GetDistanceOk

`func (o *KayakHotel) GetDistanceOk() (*string, bool)`

GetDistanceOk returns a tuple with the Distance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistance

`func (o *KayakHotel) SetDistance(v string)`

SetDistance sets Distance field to given value.


### SetDistanceNil

`func (o *KayakHotel) SetDistanceNil(b bool)`

 SetDistanceNil sets the value for Distance to be an explicit nil

### UnsetDistance
`func (o *KayakHotel) UnsetDistance()`

UnsetDistance ensures that no value is present for Distance, not even an explicit nil
### GetBrand

`func (o *KayakHotel) GetBrand() string`

GetBrand returns the Brand field if non-nil, zero value otherwise.

### GetBrandOk

`func (o *KayakHotel) GetBrandOk() (*string, bool)`

GetBrandOk returns a tuple with the Brand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrand

`func (o *KayakHotel) SetBrand(v string)`

SetBrand sets Brand field to given value.


### SetBrandNil

`func (o *KayakHotel) SetBrandNil(b bool)`

 SetBrandNil sets the value for Brand to be an explicit nil

### UnsetBrand
`func (o *KayakHotel) UnsetBrand()`

UnsetBrand ensures that no value is present for Brand, not even an explicit nil
### GetPhone

`func (o *KayakHotel) GetPhone() string`

GetPhone returns the Phone field if non-nil, zero value otherwise.

### GetPhoneOk

`func (o *KayakHotel) GetPhoneOk() (*string, bool)`

GetPhoneOk returns a tuple with the Phone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhone

`func (o *KayakHotel) SetPhone(v string)`

SetPhone sets Phone field to given value.


### SetPhoneNil

`func (o *KayakHotel) SetPhoneNil(b bool)`

 SetPhoneNil sets the value for Phone to be an explicit nil

### UnsetPhone
`func (o *KayakHotel) UnsetPhone()`

UnsetPhone ensures that no value is present for Phone, not even an explicit nil
### GetWebsiteUrl

`func (o *KayakHotel) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *KayakHotel) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *KayakHotel) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.


### SetWebsiteUrlNil

`func (o *KayakHotel) SetWebsiteUrlNil(b bool)`

 SetWebsiteUrlNil sets the value for WebsiteUrl to be an explicit nil

### UnsetWebsiteUrl
`func (o *KayakHotel) UnsetWebsiteUrl()`

UnsetWebsiteUrl ensures that no value is present for WebsiteUrl, not even an explicit nil
### GetDescription

`func (o *KayakHotel) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *KayakHotel) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *KayakHotel) SetDescription(v string)`

SetDescription sets Description field to given value.


### SetDescriptionNil

`func (o *KayakHotel) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *KayakHotel) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetAmenities

`func (o *KayakHotel) GetAmenities() []KayakNamedCode`

GetAmenities returns the Amenities field if non-nil, zero value otherwise.

### GetAmenitiesOk

`func (o *KayakHotel) GetAmenitiesOk() (*[]KayakNamedCode, bool)`

GetAmenitiesOk returns a tuple with the Amenities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmenities

`func (o *KayakHotel) SetAmenities(v []KayakNamedCode)`

SetAmenities sets Amenities field to given value.


### GetImages

`func (o *KayakHotel) GetImages() []string`

GetImages returns the Images field if non-nil, zero value otherwise.

### GetImagesOk

`func (o *KayakHotel) GetImagesOk() (*[]string, bool)`

GetImagesOk returns a tuple with the Images field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImages

`func (o *KayakHotel) SetImages(v []string)`

SetImages sets Images field to given value.


### GetOffersCount

`func (o *KayakHotel) GetOffersCount() int64`

GetOffersCount returns the OffersCount field if non-nil, zero value otherwise.

### GetOffersCountOk

`func (o *KayakHotel) GetOffersCountOk() (*int64, bool)`

GetOffersCountOk returns a tuple with the OffersCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffersCount

`func (o *KayakHotel) SetOffersCount(v int64)`

SetOffersCount sets OffersCount field to given value.


### GetOffers

`func (o *KayakHotel) GetOffers() []KayakHotelOffer`

GetOffers returns the Offers field if non-nil, zero value otherwise.

### GetOffersOk

`func (o *KayakHotel) GetOffersOk() (*[]KayakHotelOffer, bool)`

GetOffersOk returns a tuple with the Offers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffers

`func (o *KayakHotel) SetOffers(v []KayakHotelOffer)`

SetOffers sets Offers field to given value.


### GetUrl

`func (o *KayakHotel) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *KayakHotel) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *KayakHotel) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


