# CategoryBusiness

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Domain** | **string** |  | 
**TrustpilotUrl** | **string** |  | 
**WebsiteUrl** | Pointer to **NullableString** |  | [optional] 
**LogoUrl** | Pointer to **NullableString** |  | [optional] 
**TrustScore** | Pointer to **NullableFloat32** |  | [optional] 
**Stars** | Pointer to **NullableFloat32** |  | [optional] 
**ReviewCount** | **int32** |  | 
**Location** | [**Location**](Location.md) |  | 
**Phone** | Pointer to **NullableString** |  | [optional] 
**Email** | Pointer to **NullableString** |  | [optional] 
**Categories** | [**[]Category**](Category.md) |  | 
**RecentReviews** | [**[]RecentReview**](RecentReview.md) |  | 

## Methods

### NewCategoryBusiness

`func NewCategoryBusiness(id string, name string, domain string, trustpilotUrl string, reviewCount int32, location Location, categories []Category, recentReviews []RecentReview, ) *CategoryBusiness`

NewCategoryBusiness instantiates a new CategoryBusiness object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCategoryBusinessWithDefaults

`func NewCategoryBusinessWithDefaults() *CategoryBusiness`

NewCategoryBusinessWithDefaults instantiates a new CategoryBusiness object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CategoryBusiness) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CategoryBusiness) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CategoryBusiness) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *CategoryBusiness) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CategoryBusiness) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CategoryBusiness) SetName(v string)`

SetName sets Name field to given value.


### GetDomain

`func (o *CategoryBusiness) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *CategoryBusiness) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *CategoryBusiness) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetTrustpilotUrl

`func (o *CategoryBusiness) GetTrustpilotUrl() string`

GetTrustpilotUrl returns the TrustpilotUrl field if non-nil, zero value otherwise.

### GetTrustpilotUrlOk

`func (o *CategoryBusiness) GetTrustpilotUrlOk() (*string, bool)`

GetTrustpilotUrlOk returns a tuple with the TrustpilotUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustpilotUrl

`func (o *CategoryBusiness) SetTrustpilotUrl(v string)`

SetTrustpilotUrl sets TrustpilotUrl field to given value.


### GetWebsiteUrl

`func (o *CategoryBusiness) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *CategoryBusiness) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *CategoryBusiness) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.

### HasWebsiteUrl

`func (o *CategoryBusiness) HasWebsiteUrl() bool`

HasWebsiteUrl returns a boolean if a field has been set.

### SetWebsiteUrlNil

`func (o *CategoryBusiness) SetWebsiteUrlNil(b bool)`

 SetWebsiteUrlNil sets the value for WebsiteUrl to be an explicit nil

### UnsetWebsiteUrl
`func (o *CategoryBusiness) UnsetWebsiteUrl()`

UnsetWebsiteUrl ensures that no value is present for WebsiteUrl, not even an explicit nil
### GetLogoUrl

`func (o *CategoryBusiness) GetLogoUrl() string`

GetLogoUrl returns the LogoUrl field if non-nil, zero value otherwise.

### GetLogoUrlOk

`func (o *CategoryBusiness) GetLogoUrlOk() (*string, bool)`

GetLogoUrlOk returns a tuple with the LogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoUrl

`func (o *CategoryBusiness) SetLogoUrl(v string)`

SetLogoUrl sets LogoUrl field to given value.

### HasLogoUrl

`func (o *CategoryBusiness) HasLogoUrl() bool`

HasLogoUrl returns a boolean if a field has been set.

### SetLogoUrlNil

`func (o *CategoryBusiness) SetLogoUrlNil(b bool)`

 SetLogoUrlNil sets the value for LogoUrl to be an explicit nil

### UnsetLogoUrl
`func (o *CategoryBusiness) UnsetLogoUrl()`

UnsetLogoUrl ensures that no value is present for LogoUrl, not even an explicit nil
### GetTrustScore

`func (o *CategoryBusiness) GetTrustScore() float32`

GetTrustScore returns the TrustScore field if non-nil, zero value otherwise.

### GetTrustScoreOk

`func (o *CategoryBusiness) GetTrustScoreOk() (*float32, bool)`

GetTrustScoreOk returns a tuple with the TrustScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustScore

`func (o *CategoryBusiness) SetTrustScore(v float32)`

SetTrustScore sets TrustScore field to given value.

### HasTrustScore

`func (o *CategoryBusiness) HasTrustScore() bool`

HasTrustScore returns a boolean if a field has been set.

### SetTrustScoreNil

`func (o *CategoryBusiness) SetTrustScoreNil(b bool)`

 SetTrustScoreNil sets the value for TrustScore to be an explicit nil

### UnsetTrustScore
`func (o *CategoryBusiness) UnsetTrustScore()`

UnsetTrustScore ensures that no value is present for TrustScore, not even an explicit nil
### GetStars

`func (o *CategoryBusiness) GetStars() float32`

GetStars returns the Stars field if non-nil, zero value otherwise.

### GetStarsOk

`func (o *CategoryBusiness) GetStarsOk() (*float32, bool)`

GetStarsOk returns a tuple with the Stars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStars

`func (o *CategoryBusiness) SetStars(v float32)`

SetStars sets Stars field to given value.

### HasStars

`func (o *CategoryBusiness) HasStars() bool`

HasStars returns a boolean if a field has been set.

### SetStarsNil

`func (o *CategoryBusiness) SetStarsNil(b bool)`

 SetStarsNil sets the value for Stars to be an explicit nil

### UnsetStars
`func (o *CategoryBusiness) UnsetStars()`

UnsetStars ensures that no value is present for Stars, not even an explicit nil
### GetReviewCount

`func (o *CategoryBusiness) GetReviewCount() int32`

GetReviewCount returns the ReviewCount field if non-nil, zero value otherwise.

### GetReviewCountOk

`func (o *CategoryBusiness) GetReviewCountOk() (*int32, bool)`

GetReviewCountOk returns a tuple with the ReviewCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewCount

`func (o *CategoryBusiness) SetReviewCount(v int32)`

SetReviewCount sets ReviewCount field to given value.


### GetLocation

`func (o *CategoryBusiness) GetLocation() Location`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *CategoryBusiness) GetLocationOk() (*Location, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *CategoryBusiness) SetLocation(v Location)`

SetLocation sets Location field to given value.


### GetPhone

`func (o *CategoryBusiness) GetPhone() string`

GetPhone returns the Phone field if non-nil, zero value otherwise.

### GetPhoneOk

`func (o *CategoryBusiness) GetPhoneOk() (*string, bool)`

GetPhoneOk returns a tuple with the Phone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhone

`func (o *CategoryBusiness) SetPhone(v string)`

SetPhone sets Phone field to given value.

### HasPhone

`func (o *CategoryBusiness) HasPhone() bool`

HasPhone returns a boolean if a field has been set.

### SetPhoneNil

`func (o *CategoryBusiness) SetPhoneNil(b bool)`

 SetPhoneNil sets the value for Phone to be an explicit nil

### UnsetPhone
`func (o *CategoryBusiness) UnsetPhone()`

UnsetPhone ensures that no value is present for Phone, not even an explicit nil
### GetEmail

`func (o *CategoryBusiness) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *CategoryBusiness) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *CategoryBusiness) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *CategoryBusiness) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### SetEmailNil

`func (o *CategoryBusiness) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *CategoryBusiness) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil
### GetCategories

`func (o *CategoryBusiness) GetCategories() []Category`

GetCategories returns the Categories field if non-nil, zero value otherwise.

### GetCategoriesOk

`func (o *CategoryBusiness) GetCategoriesOk() (*[]Category, bool)`

GetCategoriesOk returns a tuple with the Categories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategories

`func (o *CategoryBusiness) SetCategories(v []Category)`

SetCategories sets Categories field to given value.


### GetRecentReviews

`func (o *CategoryBusiness) GetRecentReviews() []RecentReview`

GetRecentReviews returns the RecentReviews field if non-nil, zero value otherwise.

### GetRecentReviewsOk

`func (o *CategoryBusiness) GetRecentReviewsOk() (*[]RecentReview, bool)`

GetRecentReviewsOk returns a tuple with the RecentReviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecentReviews

`func (o *CategoryBusiness) SetRecentReviews(v []RecentReview)`

SetRecentReviews sets RecentReviews field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


