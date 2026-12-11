# SimilarBusiness

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Domain** | **string** |  | 
**LogoUrl** | Pointer to **NullableString** |  | [optional] 
**TrustScore** | Pointer to **NullableFloat32** |  | [optional] 
**Stars** | Pointer to **NullableFloat32** |  | [optional] 
**ReviewCount** | **int32** |  | 

## Methods

### NewSimilarBusiness

`func NewSimilarBusiness(id string, name string, domain string, reviewCount int32, ) *SimilarBusiness`

NewSimilarBusiness instantiates a new SimilarBusiness object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSimilarBusinessWithDefaults

`func NewSimilarBusinessWithDefaults() *SimilarBusiness`

NewSimilarBusinessWithDefaults instantiates a new SimilarBusiness object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SimilarBusiness) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SimilarBusiness) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SimilarBusiness) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *SimilarBusiness) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SimilarBusiness) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SimilarBusiness) SetName(v string)`

SetName sets Name field to given value.


### GetDomain

`func (o *SimilarBusiness) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *SimilarBusiness) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *SimilarBusiness) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetLogoUrl

`func (o *SimilarBusiness) GetLogoUrl() string`

GetLogoUrl returns the LogoUrl field if non-nil, zero value otherwise.

### GetLogoUrlOk

`func (o *SimilarBusiness) GetLogoUrlOk() (*string, bool)`

GetLogoUrlOk returns a tuple with the LogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoUrl

`func (o *SimilarBusiness) SetLogoUrl(v string)`

SetLogoUrl sets LogoUrl field to given value.

### HasLogoUrl

`func (o *SimilarBusiness) HasLogoUrl() bool`

HasLogoUrl returns a boolean if a field has been set.

### SetLogoUrlNil

`func (o *SimilarBusiness) SetLogoUrlNil(b bool)`

 SetLogoUrlNil sets the value for LogoUrl to be an explicit nil

### UnsetLogoUrl
`func (o *SimilarBusiness) UnsetLogoUrl()`

UnsetLogoUrl ensures that no value is present for LogoUrl, not even an explicit nil
### GetTrustScore

`func (o *SimilarBusiness) GetTrustScore() float32`

GetTrustScore returns the TrustScore field if non-nil, zero value otherwise.

### GetTrustScoreOk

`func (o *SimilarBusiness) GetTrustScoreOk() (*float32, bool)`

GetTrustScoreOk returns a tuple with the TrustScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustScore

`func (o *SimilarBusiness) SetTrustScore(v float32)`

SetTrustScore sets TrustScore field to given value.

### HasTrustScore

`func (o *SimilarBusiness) HasTrustScore() bool`

HasTrustScore returns a boolean if a field has been set.

### SetTrustScoreNil

`func (o *SimilarBusiness) SetTrustScoreNil(b bool)`

 SetTrustScoreNil sets the value for TrustScore to be an explicit nil

### UnsetTrustScore
`func (o *SimilarBusiness) UnsetTrustScore()`

UnsetTrustScore ensures that no value is present for TrustScore, not even an explicit nil
### GetStars

`func (o *SimilarBusiness) GetStars() float32`

GetStars returns the Stars field if non-nil, zero value otherwise.

### GetStarsOk

`func (o *SimilarBusiness) GetStarsOk() (*float32, bool)`

GetStarsOk returns a tuple with the Stars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStars

`func (o *SimilarBusiness) SetStars(v float32)`

SetStars sets Stars field to given value.

### HasStars

`func (o *SimilarBusiness) HasStars() bool`

HasStars returns a boolean if a field has been set.

### SetStarsNil

`func (o *SimilarBusiness) SetStarsNil(b bool)`

 SetStarsNil sets the value for Stars to be an explicit nil

### UnsetStars
`func (o *SimilarBusiness) UnsetStars()`

UnsetStars ensures that no value is present for Stars, not even an explicit nil
### GetReviewCount

`func (o *SimilarBusiness) GetReviewCount() int32`

GetReviewCount returns the ReviewCount field if non-nil, zero value otherwise.

### GetReviewCountOk

`func (o *SimilarBusiness) GetReviewCountOk() (*int32, bool)`

GetReviewCountOk returns a tuple with the ReviewCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewCount

`func (o *SimilarBusiness) SetReviewCount(v int32)`

SetReviewCount sets ReviewCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


