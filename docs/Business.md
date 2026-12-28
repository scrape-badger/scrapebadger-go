# Business

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Trustpilot business unit id. | 
**Name** | **string** |  | 
**Domain** | **string** | The name to pass to the other endpoints. | 
**TrustpilotUrl** | **string** |  | 
**WebsiteUrl** | Pointer to **NullableString** |  | [optional] 
**LogoUrl** | Pointer to **NullableString** |  | [optional] 
**TrustScore** | Pointer to **NullableFloat64** | TrustScore, 1.0-5.0. | [optional] 
**Stars** | Pointer to **NullableFloat64** | Star rating shown, in half stars. | [optional] 
**ReviewCount** | **int64** |  | 
**ReviewCountLast12Months** | Pointer to **NullableInt64** |  | [optional] 
**RatingDistribution** | Pointer to [**NullableRatingDistribution**](RatingDistribution.md) |  | [optional] 
**Categories** | [**[]Category**](Category.md) |  | 
**CategoryPath** | [**[]CategoryLevel**](CategoryLevel.md) | The primary category&#39;s path, top level first. | 
**CountryCode** | Pointer to **NullableString** |  | [optional] 
**IsClaimed** | **bool** |  | 
**ClaimedAt** | Pointer to **NullableString** |  | [optional] 
**IsClosed** | **bool** |  | 
**IsTemporarilyClosed** | **bool** |  | 
**IsCollectingReviews** | **bool** |  | 
**Verification** | [**Verification**](Verification.md) |  | 
**ReplyBehavior** | Pointer to [**NullableReplyBehavior**](ReplyBehavior.md) |  | [optional] 
**Contact** | [**Contact**](Contact.md) |  | 

## Methods

### NewBusiness

`func NewBusiness(id string, name string, domain string, trustpilotUrl string, reviewCount int64, categories []Category, categoryPath []CategoryLevel, isClaimed bool, isClosed bool, isTemporarilyClosed bool, isCollectingReviews bool, verification Verification, contact Contact, ) *Business`

NewBusiness instantiates a new Business object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBusinessWithDefaults

`func NewBusinessWithDefaults() *Business`

NewBusinessWithDefaults instantiates a new Business object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Business) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Business) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Business) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *Business) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Business) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Business) SetName(v string)`

SetName sets Name field to given value.


### GetDomain

`func (o *Business) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *Business) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *Business) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetTrustpilotUrl

`func (o *Business) GetTrustpilotUrl() string`

GetTrustpilotUrl returns the TrustpilotUrl field if non-nil, zero value otherwise.

### GetTrustpilotUrlOk

`func (o *Business) GetTrustpilotUrlOk() (*string, bool)`

GetTrustpilotUrlOk returns a tuple with the TrustpilotUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustpilotUrl

`func (o *Business) SetTrustpilotUrl(v string)`

SetTrustpilotUrl sets TrustpilotUrl field to given value.


### GetWebsiteUrl

`func (o *Business) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *Business) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *Business) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.

### HasWebsiteUrl

`func (o *Business) HasWebsiteUrl() bool`

HasWebsiteUrl returns a boolean if a field has been set.

### SetWebsiteUrlNil

`func (o *Business) SetWebsiteUrlNil(b bool)`

 SetWebsiteUrlNil sets the value for WebsiteUrl to be an explicit nil

### UnsetWebsiteUrl
`func (o *Business) UnsetWebsiteUrl()`

UnsetWebsiteUrl ensures that no value is present for WebsiteUrl, not even an explicit nil
### GetLogoUrl

`func (o *Business) GetLogoUrl() string`

GetLogoUrl returns the LogoUrl field if non-nil, zero value otherwise.

### GetLogoUrlOk

`func (o *Business) GetLogoUrlOk() (*string, bool)`

GetLogoUrlOk returns a tuple with the LogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoUrl

`func (o *Business) SetLogoUrl(v string)`

SetLogoUrl sets LogoUrl field to given value.

### HasLogoUrl

`func (o *Business) HasLogoUrl() bool`

HasLogoUrl returns a boolean if a field has been set.

### SetLogoUrlNil

`func (o *Business) SetLogoUrlNil(b bool)`

 SetLogoUrlNil sets the value for LogoUrl to be an explicit nil

### UnsetLogoUrl
`func (o *Business) UnsetLogoUrl()`

UnsetLogoUrl ensures that no value is present for LogoUrl, not even an explicit nil
### GetTrustScore

`func (o *Business) GetTrustScore() float64`

GetTrustScore returns the TrustScore field if non-nil, zero value otherwise.

### GetTrustScoreOk

`func (o *Business) GetTrustScoreOk() (*float64, bool)`

GetTrustScoreOk returns a tuple with the TrustScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustScore

`func (o *Business) SetTrustScore(v float64)`

SetTrustScore sets TrustScore field to given value.

### HasTrustScore

`func (o *Business) HasTrustScore() bool`

HasTrustScore returns a boolean if a field has been set.

### SetTrustScoreNil

`func (o *Business) SetTrustScoreNil(b bool)`

 SetTrustScoreNil sets the value for TrustScore to be an explicit nil

### UnsetTrustScore
`func (o *Business) UnsetTrustScore()`

UnsetTrustScore ensures that no value is present for TrustScore, not even an explicit nil
### GetStars

`func (o *Business) GetStars() float64`

GetStars returns the Stars field if non-nil, zero value otherwise.

### GetStarsOk

`func (o *Business) GetStarsOk() (*float64, bool)`

GetStarsOk returns a tuple with the Stars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStars

`func (o *Business) SetStars(v float64)`

SetStars sets Stars field to given value.

### HasStars

`func (o *Business) HasStars() bool`

HasStars returns a boolean if a field has been set.

### SetStarsNil

`func (o *Business) SetStarsNil(b bool)`

 SetStarsNil sets the value for Stars to be an explicit nil

### UnsetStars
`func (o *Business) UnsetStars()`

UnsetStars ensures that no value is present for Stars, not even an explicit nil
### GetReviewCount

`func (o *Business) GetReviewCount() int64`

GetReviewCount returns the ReviewCount field if non-nil, zero value otherwise.

### GetReviewCountOk

`func (o *Business) GetReviewCountOk() (*int64, bool)`

GetReviewCountOk returns a tuple with the ReviewCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewCount

`func (o *Business) SetReviewCount(v int64)`

SetReviewCount sets ReviewCount field to given value.


### GetReviewCountLast12Months

`func (o *Business) GetReviewCountLast12Months() int64`

GetReviewCountLast12Months returns the ReviewCountLast12Months field if non-nil, zero value otherwise.

### GetReviewCountLast12MonthsOk

`func (o *Business) GetReviewCountLast12MonthsOk() (*int64, bool)`

GetReviewCountLast12MonthsOk returns a tuple with the ReviewCountLast12Months field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewCountLast12Months

`func (o *Business) SetReviewCountLast12Months(v int64)`

SetReviewCountLast12Months sets ReviewCountLast12Months field to given value.

### HasReviewCountLast12Months

`func (o *Business) HasReviewCountLast12Months() bool`

HasReviewCountLast12Months returns a boolean if a field has been set.

### SetReviewCountLast12MonthsNil

`func (o *Business) SetReviewCountLast12MonthsNil(b bool)`

 SetReviewCountLast12MonthsNil sets the value for ReviewCountLast12Months to be an explicit nil

### UnsetReviewCountLast12Months
`func (o *Business) UnsetReviewCountLast12Months()`

UnsetReviewCountLast12Months ensures that no value is present for ReviewCountLast12Months, not even an explicit nil
### GetRatingDistribution

`func (o *Business) GetRatingDistribution() RatingDistribution`

GetRatingDistribution returns the RatingDistribution field if non-nil, zero value otherwise.

### GetRatingDistributionOk

`func (o *Business) GetRatingDistributionOk() (*RatingDistribution, bool)`

GetRatingDistributionOk returns a tuple with the RatingDistribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatingDistribution

`func (o *Business) SetRatingDistribution(v RatingDistribution)`

SetRatingDistribution sets RatingDistribution field to given value.

### HasRatingDistribution

`func (o *Business) HasRatingDistribution() bool`

HasRatingDistribution returns a boolean if a field has been set.

### SetRatingDistributionNil

`func (o *Business) SetRatingDistributionNil(b bool)`

 SetRatingDistributionNil sets the value for RatingDistribution to be an explicit nil

### UnsetRatingDistribution
`func (o *Business) UnsetRatingDistribution()`

UnsetRatingDistribution ensures that no value is present for RatingDistribution, not even an explicit nil
### GetCategories

`func (o *Business) GetCategories() []Category`

GetCategories returns the Categories field if non-nil, zero value otherwise.

### GetCategoriesOk

`func (o *Business) GetCategoriesOk() (*[]Category, bool)`

GetCategoriesOk returns a tuple with the Categories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategories

`func (o *Business) SetCategories(v []Category)`

SetCategories sets Categories field to given value.


### GetCategoryPath

`func (o *Business) GetCategoryPath() []CategoryLevel`

GetCategoryPath returns the CategoryPath field if non-nil, zero value otherwise.

### GetCategoryPathOk

`func (o *Business) GetCategoryPathOk() (*[]CategoryLevel, bool)`

GetCategoryPathOk returns a tuple with the CategoryPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategoryPath

`func (o *Business) SetCategoryPath(v []CategoryLevel)`

SetCategoryPath sets CategoryPath field to given value.


### GetCountryCode

`func (o *Business) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *Business) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *Business) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.

### HasCountryCode

`func (o *Business) HasCountryCode() bool`

HasCountryCode returns a boolean if a field has been set.

### SetCountryCodeNil

`func (o *Business) SetCountryCodeNil(b bool)`

 SetCountryCodeNil sets the value for CountryCode to be an explicit nil

### UnsetCountryCode
`func (o *Business) UnsetCountryCode()`

UnsetCountryCode ensures that no value is present for CountryCode, not even an explicit nil
### GetIsClaimed

`func (o *Business) GetIsClaimed() bool`

GetIsClaimed returns the IsClaimed field if non-nil, zero value otherwise.

### GetIsClaimedOk

`func (o *Business) GetIsClaimedOk() (*bool, bool)`

GetIsClaimedOk returns a tuple with the IsClaimed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsClaimed

`func (o *Business) SetIsClaimed(v bool)`

SetIsClaimed sets IsClaimed field to given value.


### GetClaimedAt

`func (o *Business) GetClaimedAt() string`

GetClaimedAt returns the ClaimedAt field if non-nil, zero value otherwise.

### GetClaimedAtOk

`func (o *Business) GetClaimedAtOk() (*string, bool)`

GetClaimedAtOk returns a tuple with the ClaimedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaimedAt

`func (o *Business) SetClaimedAt(v string)`

SetClaimedAt sets ClaimedAt field to given value.

### HasClaimedAt

`func (o *Business) HasClaimedAt() bool`

HasClaimedAt returns a boolean if a field has been set.

### SetClaimedAtNil

`func (o *Business) SetClaimedAtNil(b bool)`

 SetClaimedAtNil sets the value for ClaimedAt to be an explicit nil

### UnsetClaimedAt
`func (o *Business) UnsetClaimedAt()`

UnsetClaimedAt ensures that no value is present for ClaimedAt, not even an explicit nil
### GetIsClosed

`func (o *Business) GetIsClosed() bool`

GetIsClosed returns the IsClosed field if non-nil, zero value otherwise.

### GetIsClosedOk

`func (o *Business) GetIsClosedOk() (*bool, bool)`

GetIsClosedOk returns a tuple with the IsClosed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsClosed

`func (o *Business) SetIsClosed(v bool)`

SetIsClosed sets IsClosed field to given value.


### GetIsTemporarilyClosed

`func (o *Business) GetIsTemporarilyClosed() bool`

GetIsTemporarilyClosed returns the IsTemporarilyClosed field if non-nil, zero value otherwise.

### GetIsTemporarilyClosedOk

`func (o *Business) GetIsTemporarilyClosedOk() (*bool, bool)`

GetIsTemporarilyClosedOk returns a tuple with the IsTemporarilyClosed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsTemporarilyClosed

`func (o *Business) SetIsTemporarilyClosed(v bool)`

SetIsTemporarilyClosed sets IsTemporarilyClosed field to given value.


### GetIsCollectingReviews

`func (o *Business) GetIsCollectingReviews() bool`

GetIsCollectingReviews returns the IsCollectingReviews field if non-nil, zero value otherwise.

### GetIsCollectingReviewsOk

`func (o *Business) GetIsCollectingReviewsOk() (*bool, bool)`

GetIsCollectingReviewsOk returns a tuple with the IsCollectingReviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCollectingReviews

`func (o *Business) SetIsCollectingReviews(v bool)`

SetIsCollectingReviews sets IsCollectingReviews field to given value.


### GetVerification

`func (o *Business) GetVerification() Verification`

GetVerification returns the Verification field if non-nil, zero value otherwise.

### GetVerificationOk

`func (o *Business) GetVerificationOk() (*Verification, bool)`

GetVerificationOk returns a tuple with the Verification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerification

`func (o *Business) SetVerification(v Verification)`

SetVerification sets Verification field to given value.


### GetReplyBehavior

`func (o *Business) GetReplyBehavior() ReplyBehavior`

GetReplyBehavior returns the ReplyBehavior field if non-nil, zero value otherwise.

### GetReplyBehaviorOk

`func (o *Business) GetReplyBehaviorOk() (*ReplyBehavior, bool)`

GetReplyBehaviorOk returns a tuple with the ReplyBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyBehavior

`func (o *Business) SetReplyBehavior(v ReplyBehavior)`

SetReplyBehavior sets ReplyBehavior field to given value.

### HasReplyBehavior

`func (o *Business) HasReplyBehavior() bool`

HasReplyBehavior returns a boolean if a field has been set.

### SetReplyBehaviorNil

`func (o *Business) SetReplyBehaviorNil(b bool)`

 SetReplyBehaviorNil sets the value for ReplyBehavior to be an explicit nil

### UnsetReplyBehavior
`func (o *Business) UnsetReplyBehavior()`

UnsetReplyBehavior ensures that no value is present for ReplyBehavior, not even an explicit nil
### GetContact

`func (o *Business) GetContact() Contact`

GetContact returns the Contact field if non-nil, zero value otherwise.

### GetContactOk

`func (o *Business) GetContactOk() (*Contact, bool)`

GetContactOk returns a tuple with the Contact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContact

`func (o *Business) SetContact(v Contact)`

SetContact sets Contact field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


