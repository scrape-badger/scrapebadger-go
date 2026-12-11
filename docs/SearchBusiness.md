# SearchBusiness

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
**CountryCode** | Pointer to **NullableString** |  | [optional] 
**IsVerified** | **bool** |  | 
**Categories** | [**[]Category**](Category.md) |  | 
**Address** | [**Address**](Address.md) |  | 
**Phone** | Pointer to **NullableString** |  | [optional] 
**Email** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewSearchBusiness

`func NewSearchBusiness(id string, name string, domain string, trustpilotUrl string, reviewCount int32, isVerified bool, categories []Category, address Address, ) *SearchBusiness`

NewSearchBusiness instantiates a new SearchBusiness object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchBusinessWithDefaults

`func NewSearchBusinessWithDefaults() *SearchBusiness`

NewSearchBusinessWithDefaults instantiates a new SearchBusiness object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SearchBusiness) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SearchBusiness) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SearchBusiness) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *SearchBusiness) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SearchBusiness) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SearchBusiness) SetName(v string)`

SetName sets Name field to given value.


### GetDomain

`func (o *SearchBusiness) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *SearchBusiness) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *SearchBusiness) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetTrustpilotUrl

`func (o *SearchBusiness) GetTrustpilotUrl() string`

GetTrustpilotUrl returns the TrustpilotUrl field if non-nil, zero value otherwise.

### GetTrustpilotUrlOk

`func (o *SearchBusiness) GetTrustpilotUrlOk() (*string, bool)`

GetTrustpilotUrlOk returns a tuple with the TrustpilotUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustpilotUrl

`func (o *SearchBusiness) SetTrustpilotUrl(v string)`

SetTrustpilotUrl sets TrustpilotUrl field to given value.


### GetWebsiteUrl

`func (o *SearchBusiness) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *SearchBusiness) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *SearchBusiness) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.

### HasWebsiteUrl

`func (o *SearchBusiness) HasWebsiteUrl() bool`

HasWebsiteUrl returns a boolean if a field has been set.

### SetWebsiteUrlNil

`func (o *SearchBusiness) SetWebsiteUrlNil(b bool)`

 SetWebsiteUrlNil sets the value for WebsiteUrl to be an explicit nil

### UnsetWebsiteUrl
`func (o *SearchBusiness) UnsetWebsiteUrl()`

UnsetWebsiteUrl ensures that no value is present for WebsiteUrl, not even an explicit nil
### GetLogoUrl

`func (o *SearchBusiness) GetLogoUrl() string`

GetLogoUrl returns the LogoUrl field if non-nil, zero value otherwise.

### GetLogoUrlOk

`func (o *SearchBusiness) GetLogoUrlOk() (*string, bool)`

GetLogoUrlOk returns a tuple with the LogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoUrl

`func (o *SearchBusiness) SetLogoUrl(v string)`

SetLogoUrl sets LogoUrl field to given value.

### HasLogoUrl

`func (o *SearchBusiness) HasLogoUrl() bool`

HasLogoUrl returns a boolean if a field has been set.

### SetLogoUrlNil

`func (o *SearchBusiness) SetLogoUrlNil(b bool)`

 SetLogoUrlNil sets the value for LogoUrl to be an explicit nil

### UnsetLogoUrl
`func (o *SearchBusiness) UnsetLogoUrl()`

UnsetLogoUrl ensures that no value is present for LogoUrl, not even an explicit nil
### GetTrustScore

`func (o *SearchBusiness) GetTrustScore() float32`

GetTrustScore returns the TrustScore field if non-nil, zero value otherwise.

### GetTrustScoreOk

`func (o *SearchBusiness) GetTrustScoreOk() (*float32, bool)`

GetTrustScoreOk returns a tuple with the TrustScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustScore

`func (o *SearchBusiness) SetTrustScore(v float32)`

SetTrustScore sets TrustScore field to given value.

### HasTrustScore

`func (o *SearchBusiness) HasTrustScore() bool`

HasTrustScore returns a boolean if a field has been set.

### SetTrustScoreNil

`func (o *SearchBusiness) SetTrustScoreNil(b bool)`

 SetTrustScoreNil sets the value for TrustScore to be an explicit nil

### UnsetTrustScore
`func (o *SearchBusiness) UnsetTrustScore()`

UnsetTrustScore ensures that no value is present for TrustScore, not even an explicit nil
### GetStars

`func (o *SearchBusiness) GetStars() float32`

GetStars returns the Stars field if non-nil, zero value otherwise.

### GetStarsOk

`func (o *SearchBusiness) GetStarsOk() (*float32, bool)`

GetStarsOk returns a tuple with the Stars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStars

`func (o *SearchBusiness) SetStars(v float32)`

SetStars sets Stars field to given value.

### HasStars

`func (o *SearchBusiness) HasStars() bool`

HasStars returns a boolean if a field has been set.

### SetStarsNil

`func (o *SearchBusiness) SetStarsNil(b bool)`

 SetStarsNil sets the value for Stars to be an explicit nil

### UnsetStars
`func (o *SearchBusiness) UnsetStars()`

UnsetStars ensures that no value is present for Stars, not even an explicit nil
### GetReviewCount

`func (o *SearchBusiness) GetReviewCount() int32`

GetReviewCount returns the ReviewCount field if non-nil, zero value otherwise.

### GetReviewCountOk

`func (o *SearchBusiness) GetReviewCountOk() (*int32, bool)`

GetReviewCountOk returns a tuple with the ReviewCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewCount

`func (o *SearchBusiness) SetReviewCount(v int32)`

SetReviewCount sets ReviewCount field to given value.


### GetCountryCode

`func (o *SearchBusiness) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *SearchBusiness) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *SearchBusiness) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.

### HasCountryCode

`func (o *SearchBusiness) HasCountryCode() bool`

HasCountryCode returns a boolean if a field has been set.

### SetCountryCodeNil

`func (o *SearchBusiness) SetCountryCodeNil(b bool)`

 SetCountryCodeNil sets the value for CountryCode to be an explicit nil

### UnsetCountryCode
`func (o *SearchBusiness) UnsetCountryCode()`

UnsetCountryCode ensures that no value is present for CountryCode, not even an explicit nil
### GetIsVerified

`func (o *SearchBusiness) GetIsVerified() bool`

GetIsVerified returns the IsVerified field if non-nil, zero value otherwise.

### GetIsVerifiedOk

`func (o *SearchBusiness) GetIsVerifiedOk() (*bool, bool)`

GetIsVerifiedOk returns a tuple with the IsVerified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsVerified

`func (o *SearchBusiness) SetIsVerified(v bool)`

SetIsVerified sets IsVerified field to given value.


### GetCategories

`func (o *SearchBusiness) GetCategories() []Category`

GetCategories returns the Categories field if non-nil, zero value otherwise.

### GetCategoriesOk

`func (o *SearchBusiness) GetCategoriesOk() (*[]Category, bool)`

GetCategoriesOk returns a tuple with the Categories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategories

`func (o *SearchBusiness) SetCategories(v []Category)`

SetCategories sets Categories field to given value.


### GetAddress

`func (o *SearchBusiness) GetAddress() Address`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *SearchBusiness) GetAddressOk() (*Address, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *SearchBusiness) SetAddress(v Address)`

SetAddress sets Address field to given value.


### GetPhone

`func (o *SearchBusiness) GetPhone() string`

GetPhone returns the Phone field if non-nil, zero value otherwise.

### GetPhoneOk

`func (o *SearchBusiness) GetPhoneOk() (*string, bool)`

GetPhoneOk returns a tuple with the Phone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhone

`func (o *SearchBusiness) SetPhone(v string)`

SetPhone sets Phone field to given value.

### HasPhone

`func (o *SearchBusiness) HasPhone() bool`

HasPhone returns a boolean if a field has been set.

### SetPhoneNil

`func (o *SearchBusiness) SetPhoneNil(b bool)`

 SetPhoneNil sets the value for Phone to be an explicit nil

### UnsetPhone
`func (o *SearchBusiness) UnsetPhone()`

UnsetPhone ensures that no value is present for Phone, not even an explicit nil
### GetEmail

`func (o *SearchBusiness) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *SearchBusiness) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *SearchBusiness) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *SearchBusiness) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### SetEmailNil

`func (o *SearchBusiness) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *SearchBusiness) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


