# AllegroRating

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TranslatedComment** | Pointer to **string** |  | [optional] [default to ""]
**TranslationLanguage** | Pointer to **string** |  | [optional] [default to ""]
**SellerReply** | Pointer to [**NullableAllegroSellerReply**](AllegroSellerReply.md) |  | [optional] 
**EditedAt** | Pointer to **NullableString** |  | [optional] 
**EditedUtc** | Pointer to **NullableFloat32** |  | [optional] 
**ExclusionCode** | Pointer to **string** |  | [optional] [default to ""]
**ExclusionDescription** | Pointer to **string** |  | [optional] [default to ""]
**Id** | **string** |  | 
**Recommended** | **bool** |  | 
**Comment** | **string** |  | 
**Language** | **string** |  | 
**RatedAgain** | **bool** |  | 
**Excluded** | **bool** |  | 
**Reasons** | **[]string** |  | 
**Offers** | [**[]AllegroRatedOffer**](AllegroRatedOffer.md) |  | 
**CreatedAt** | **string** |  | 
**CreatedUtc** | **float32** |  | 
**UpdatedAt** | **NullableString** |  | 
**UpdatedUtc** | **NullableFloat32** |  | 

## Methods

### NewAllegroRating

`func NewAllegroRating(id string, recommended bool, comment string, language string, ratedAgain bool, excluded bool, reasons []string, offers []AllegroRatedOffer, createdAt string, createdUtc float32, updatedAt NullableString, updatedUtc NullableFloat32, ) *AllegroRating`

NewAllegroRating instantiates a new AllegroRating object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroRatingWithDefaults

`func NewAllegroRatingWithDefaults() *AllegroRating`

NewAllegroRatingWithDefaults instantiates a new AllegroRating object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTranslatedComment

`func (o *AllegroRating) GetTranslatedComment() string`

GetTranslatedComment returns the TranslatedComment field if non-nil, zero value otherwise.

### GetTranslatedCommentOk

`func (o *AllegroRating) GetTranslatedCommentOk() (*string, bool)`

GetTranslatedCommentOk returns a tuple with the TranslatedComment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslatedComment

`func (o *AllegroRating) SetTranslatedComment(v string)`

SetTranslatedComment sets TranslatedComment field to given value.

### HasTranslatedComment

`func (o *AllegroRating) HasTranslatedComment() bool`

HasTranslatedComment returns a boolean if a field has been set.

### GetTranslationLanguage

`func (o *AllegroRating) GetTranslationLanguage() string`

GetTranslationLanguage returns the TranslationLanguage field if non-nil, zero value otherwise.

### GetTranslationLanguageOk

`func (o *AllegroRating) GetTranslationLanguageOk() (*string, bool)`

GetTranslationLanguageOk returns a tuple with the TranslationLanguage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslationLanguage

`func (o *AllegroRating) SetTranslationLanguage(v string)`

SetTranslationLanguage sets TranslationLanguage field to given value.

### HasTranslationLanguage

`func (o *AllegroRating) HasTranslationLanguage() bool`

HasTranslationLanguage returns a boolean if a field has been set.

### GetSellerReply

`func (o *AllegroRating) GetSellerReply() AllegroSellerReply`

GetSellerReply returns the SellerReply field if non-nil, zero value otherwise.

### GetSellerReplyOk

`func (o *AllegroRating) GetSellerReplyOk() (*AllegroSellerReply, bool)`

GetSellerReplyOk returns a tuple with the SellerReply field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerReply

`func (o *AllegroRating) SetSellerReply(v AllegroSellerReply)`

SetSellerReply sets SellerReply field to given value.

### HasSellerReply

`func (o *AllegroRating) HasSellerReply() bool`

HasSellerReply returns a boolean if a field has been set.

### SetSellerReplyNil

`func (o *AllegroRating) SetSellerReplyNil(b bool)`

 SetSellerReplyNil sets the value for SellerReply to be an explicit nil

### UnsetSellerReply
`func (o *AllegroRating) UnsetSellerReply()`

UnsetSellerReply ensures that no value is present for SellerReply, not even an explicit nil
### GetEditedAt

`func (o *AllegroRating) GetEditedAt() string`

GetEditedAt returns the EditedAt field if non-nil, zero value otherwise.

### GetEditedAtOk

`func (o *AllegroRating) GetEditedAtOk() (*string, bool)`

GetEditedAtOk returns a tuple with the EditedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEditedAt

`func (o *AllegroRating) SetEditedAt(v string)`

SetEditedAt sets EditedAt field to given value.

### HasEditedAt

`func (o *AllegroRating) HasEditedAt() bool`

HasEditedAt returns a boolean if a field has been set.

### SetEditedAtNil

`func (o *AllegroRating) SetEditedAtNil(b bool)`

 SetEditedAtNil sets the value for EditedAt to be an explicit nil

### UnsetEditedAt
`func (o *AllegroRating) UnsetEditedAt()`

UnsetEditedAt ensures that no value is present for EditedAt, not even an explicit nil
### GetEditedUtc

`func (o *AllegroRating) GetEditedUtc() float32`

GetEditedUtc returns the EditedUtc field if non-nil, zero value otherwise.

### GetEditedUtcOk

`func (o *AllegroRating) GetEditedUtcOk() (*float32, bool)`

GetEditedUtcOk returns a tuple with the EditedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEditedUtc

`func (o *AllegroRating) SetEditedUtc(v float32)`

SetEditedUtc sets EditedUtc field to given value.

### HasEditedUtc

`func (o *AllegroRating) HasEditedUtc() bool`

HasEditedUtc returns a boolean if a field has been set.

### SetEditedUtcNil

`func (o *AllegroRating) SetEditedUtcNil(b bool)`

 SetEditedUtcNil sets the value for EditedUtc to be an explicit nil

### UnsetEditedUtc
`func (o *AllegroRating) UnsetEditedUtc()`

UnsetEditedUtc ensures that no value is present for EditedUtc, not even an explicit nil
### GetExclusionCode

`func (o *AllegroRating) GetExclusionCode() string`

GetExclusionCode returns the ExclusionCode field if non-nil, zero value otherwise.

### GetExclusionCodeOk

`func (o *AllegroRating) GetExclusionCodeOk() (*string, bool)`

GetExclusionCodeOk returns a tuple with the ExclusionCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExclusionCode

`func (o *AllegroRating) SetExclusionCode(v string)`

SetExclusionCode sets ExclusionCode field to given value.

### HasExclusionCode

`func (o *AllegroRating) HasExclusionCode() bool`

HasExclusionCode returns a boolean if a field has been set.

### GetExclusionDescription

`func (o *AllegroRating) GetExclusionDescription() string`

GetExclusionDescription returns the ExclusionDescription field if non-nil, zero value otherwise.

### GetExclusionDescriptionOk

`func (o *AllegroRating) GetExclusionDescriptionOk() (*string, bool)`

GetExclusionDescriptionOk returns a tuple with the ExclusionDescription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExclusionDescription

`func (o *AllegroRating) SetExclusionDescription(v string)`

SetExclusionDescription sets ExclusionDescription field to given value.

### HasExclusionDescription

`func (o *AllegroRating) HasExclusionDescription() bool`

HasExclusionDescription returns a boolean if a field has been set.

### GetId

`func (o *AllegroRating) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllegroRating) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllegroRating) SetId(v string)`

SetId sets Id field to given value.


### GetRecommended

`func (o *AllegroRating) GetRecommended() bool`

GetRecommended returns the Recommended field if non-nil, zero value otherwise.

### GetRecommendedOk

`func (o *AllegroRating) GetRecommendedOk() (*bool, bool)`

GetRecommendedOk returns a tuple with the Recommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommended

`func (o *AllegroRating) SetRecommended(v bool)`

SetRecommended sets Recommended field to given value.


### GetComment

`func (o *AllegroRating) GetComment() string`

GetComment returns the Comment field if non-nil, zero value otherwise.

### GetCommentOk

`func (o *AllegroRating) GetCommentOk() (*string, bool)`

GetCommentOk returns a tuple with the Comment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComment

`func (o *AllegroRating) SetComment(v string)`

SetComment sets Comment field to given value.


### GetLanguage

`func (o *AllegroRating) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *AllegroRating) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *AllegroRating) SetLanguage(v string)`

SetLanguage sets Language field to given value.


### GetRatedAgain

`func (o *AllegroRating) GetRatedAgain() bool`

GetRatedAgain returns the RatedAgain field if non-nil, zero value otherwise.

### GetRatedAgainOk

`func (o *AllegroRating) GetRatedAgainOk() (*bool, bool)`

GetRatedAgainOk returns a tuple with the RatedAgain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatedAgain

`func (o *AllegroRating) SetRatedAgain(v bool)`

SetRatedAgain sets RatedAgain field to given value.


### GetExcluded

`func (o *AllegroRating) GetExcluded() bool`

GetExcluded returns the Excluded field if non-nil, zero value otherwise.

### GetExcludedOk

`func (o *AllegroRating) GetExcludedOk() (*bool, bool)`

GetExcludedOk returns a tuple with the Excluded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcluded

`func (o *AllegroRating) SetExcluded(v bool)`

SetExcluded sets Excluded field to given value.


### GetReasons

`func (o *AllegroRating) GetReasons() []string`

GetReasons returns the Reasons field if non-nil, zero value otherwise.

### GetReasonsOk

`func (o *AllegroRating) GetReasonsOk() (*[]string, bool)`

GetReasonsOk returns a tuple with the Reasons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReasons

`func (o *AllegroRating) SetReasons(v []string)`

SetReasons sets Reasons field to given value.


### SetReasonsNil

`func (o *AllegroRating) SetReasonsNil(b bool)`

 SetReasonsNil sets the value for Reasons to be an explicit nil

### UnsetReasons
`func (o *AllegroRating) UnsetReasons()`

UnsetReasons ensures that no value is present for Reasons, not even an explicit nil
### GetOffers

`func (o *AllegroRating) GetOffers() []AllegroRatedOffer`

GetOffers returns the Offers field if non-nil, zero value otherwise.

### GetOffersOk

`func (o *AllegroRating) GetOffersOk() (*[]AllegroRatedOffer, bool)`

GetOffersOk returns a tuple with the Offers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffers

`func (o *AllegroRating) SetOffers(v []AllegroRatedOffer)`

SetOffers sets Offers field to given value.


### SetOffersNil

`func (o *AllegroRating) SetOffersNil(b bool)`

 SetOffersNil sets the value for Offers to be an explicit nil

### UnsetOffers
`func (o *AllegroRating) UnsetOffers()`

UnsetOffers ensures that no value is present for Offers, not even an explicit nil
### GetCreatedAt

`func (o *AllegroRating) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AllegroRating) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AllegroRating) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetCreatedUtc

`func (o *AllegroRating) GetCreatedUtc() float32`

GetCreatedUtc returns the CreatedUtc field if non-nil, zero value otherwise.

### GetCreatedUtcOk

`func (o *AllegroRating) GetCreatedUtcOk() (*float32, bool)`

GetCreatedUtcOk returns a tuple with the CreatedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedUtc

`func (o *AllegroRating) SetCreatedUtc(v float32)`

SetCreatedUtc sets CreatedUtc field to given value.


### GetUpdatedAt

`func (o *AllegroRating) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *AllegroRating) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *AllegroRating) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### SetUpdatedAtNil

`func (o *AllegroRating) SetUpdatedAtNil(b bool)`

 SetUpdatedAtNil sets the value for UpdatedAt to be an explicit nil

### UnsetUpdatedAt
`func (o *AllegroRating) UnsetUpdatedAt()`

UnsetUpdatedAt ensures that no value is present for UpdatedAt, not even an explicit nil
### GetUpdatedUtc

`func (o *AllegroRating) GetUpdatedUtc() float32`

GetUpdatedUtc returns the UpdatedUtc field if non-nil, zero value otherwise.

### GetUpdatedUtcOk

`func (o *AllegroRating) GetUpdatedUtcOk() (*float32, bool)`

GetUpdatedUtcOk returns a tuple with the UpdatedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedUtc

`func (o *AllegroRating) SetUpdatedUtc(v float32)`

SetUpdatedUtc sets UpdatedUtc field to given value.


### SetUpdatedUtcNil

`func (o *AllegroRating) SetUpdatedUtcNil(b bool)`

 SetUpdatedUtcNil sets the value for UpdatedUtc to be an explicit nil

### UnsetUpdatedUtc
`func (o *AllegroRating) UnsetUpdatedUtc()`

UnsetUpdatedUtc ensures that no value is present for UpdatedUtc, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


