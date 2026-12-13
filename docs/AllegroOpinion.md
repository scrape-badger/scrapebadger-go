# AllegroOpinion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rating** | **float32** |  | 
**Body** | **string** |  | 
**PublishedAt** | **string** |  | 
**PublishedUtc** | **float32** |  | 
**FeatureMentions** | Pointer to [**[]AllegroFeatureMention**](AllegroFeatureMention.md) |  | [optional] 
**HelpfulPercent** | Pointer to **NullableFloat32** |  | [optional] 
**UnhelpfulPercent** | Pointer to **NullableFloat32** |  | [optional] 
**Flags** | **[]string** |  | 
**TranslatedBody** | **string** |  | 
**TranslatedPros** | **string** |  | 
**TranslatedCons** | **string** |  | 
**Id** | **string** |  | 
**RatingPercent** | **int32** |  | 
**Pros** | **string** |  | 
**Cons** | **string** |  | 
**Language** | **string** |  | 
**Source** | **string** |  | 
**Seller** | **string** |  | 
**Helpful** | **int32** |  | 
**Unhelpful** | **int32** |  | 

## Methods

### NewAllegroOpinion

`func NewAllegroOpinion(rating float32, body string, publishedAt string, publishedUtc float32, flags []string, translatedBody string, translatedPros string, translatedCons string, id string, ratingPercent int32, pros string, cons string, language string, source string, seller string, helpful int32, unhelpful int32, ) *AllegroOpinion`

NewAllegroOpinion instantiates a new AllegroOpinion object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroOpinionWithDefaults

`func NewAllegroOpinionWithDefaults() *AllegroOpinion`

NewAllegroOpinionWithDefaults instantiates a new AllegroOpinion object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRating

`func (o *AllegroOpinion) GetRating() float32`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *AllegroOpinion) GetRatingOk() (*float32, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *AllegroOpinion) SetRating(v float32)`

SetRating sets Rating field to given value.


### GetBody

`func (o *AllegroOpinion) GetBody() string`

GetBody returns the Body field if non-nil, zero value otherwise.

### GetBodyOk

`func (o *AllegroOpinion) GetBodyOk() (*string, bool)`

GetBodyOk returns a tuple with the Body field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBody

`func (o *AllegroOpinion) SetBody(v string)`

SetBody sets Body field to given value.


### GetPublishedAt

`func (o *AllegroOpinion) GetPublishedAt() string`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *AllegroOpinion) GetPublishedAtOk() (*string, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *AllegroOpinion) SetPublishedAt(v string)`

SetPublishedAt sets PublishedAt field to given value.


### GetPublishedUtc

`func (o *AllegroOpinion) GetPublishedUtc() float32`

GetPublishedUtc returns the PublishedUtc field if non-nil, zero value otherwise.

### GetPublishedUtcOk

`func (o *AllegroOpinion) GetPublishedUtcOk() (*float32, bool)`

GetPublishedUtcOk returns a tuple with the PublishedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedUtc

`func (o *AllegroOpinion) SetPublishedUtc(v float32)`

SetPublishedUtc sets PublishedUtc field to given value.


### GetFeatureMentions

`func (o *AllegroOpinion) GetFeatureMentions() []AllegroFeatureMention`

GetFeatureMentions returns the FeatureMentions field if non-nil, zero value otherwise.

### GetFeatureMentionsOk

`func (o *AllegroOpinion) GetFeatureMentionsOk() (*[]AllegroFeatureMention, bool)`

GetFeatureMentionsOk returns a tuple with the FeatureMentions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatureMentions

`func (o *AllegroOpinion) SetFeatureMentions(v []AllegroFeatureMention)`

SetFeatureMentions sets FeatureMentions field to given value.

### HasFeatureMentions

`func (o *AllegroOpinion) HasFeatureMentions() bool`

HasFeatureMentions returns a boolean if a field has been set.

### GetHelpfulPercent

`func (o *AllegroOpinion) GetHelpfulPercent() float32`

GetHelpfulPercent returns the HelpfulPercent field if non-nil, zero value otherwise.

### GetHelpfulPercentOk

`func (o *AllegroOpinion) GetHelpfulPercentOk() (*float32, bool)`

GetHelpfulPercentOk returns a tuple with the HelpfulPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHelpfulPercent

`func (o *AllegroOpinion) SetHelpfulPercent(v float32)`

SetHelpfulPercent sets HelpfulPercent field to given value.

### HasHelpfulPercent

`func (o *AllegroOpinion) HasHelpfulPercent() bool`

HasHelpfulPercent returns a boolean if a field has been set.

### SetHelpfulPercentNil

`func (o *AllegroOpinion) SetHelpfulPercentNil(b bool)`

 SetHelpfulPercentNil sets the value for HelpfulPercent to be an explicit nil

### UnsetHelpfulPercent
`func (o *AllegroOpinion) UnsetHelpfulPercent()`

UnsetHelpfulPercent ensures that no value is present for HelpfulPercent, not even an explicit nil
### GetUnhelpfulPercent

`func (o *AllegroOpinion) GetUnhelpfulPercent() float32`

GetUnhelpfulPercent returns the UnhelpfulPercent field if non-nil, zero value otherwise.

### GetUnhelpfulPercentOk

`func (o *AllegroOpinion) GetUnhelpfulPercentOk() (*float32, bool)`

GetUnhelpfulPercentOk returns a tuple with the UnhelpfulPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnhelpfulPercent

`func (o *AllegroOpinion) SetUnhelpfulPercent(v float32)`

SetUnhelpfulPercent sets UnhelpfulPercent field to given value.

### HasUnhelpfulPercent

`func (o *AllegroOpinion) HasUnhelpfulPercent() bool`

HasUnhelpfulPercent returns a boolean if a field has been set.

### SetUnhelpfulPercentNil

`func (o *AllegroOpinion) SetUnhelpfulPercentNil(b bool)`

 SetUnhelpfulPercentNil sets the value for UnhelpfulPercent to be an explicit nil

### UnsetUnhelpfulPercent
`func (o *AllegroOpinion) UnsetUnhelpfulPercent()`

UnsetUnhelpfulPercent ensures that no value is present for UnhelpfulPercent, not even an explicit nil
### GetFlags

`func (o *AllegroOpinion) GetFlags() []string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *AllegroOpinion) GetFlagsOk() (*[]string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *AllegroOpinion) SetFlags(v []string)`

SetFlags sets Flags field to given value.


### GetTranslatedBody

`func (o *AllegroOpinion) GetTranslatedBody() string`

GetTranslatedBody returns the TranslatedBody field if non-nil, zero value otherwise.

### GetTranslatedBodyOk

`func (o *AllegroOpinion) GetTranslatedBodyOk() (*string, bool)`

GetTranslatedBodyOk returns a tuple with the TranslatedBody field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslatedBody

`func (o *AllegroOpinion) SetTranslatedBody(v string)`

SetTranslatedBody sets TranslatedBody field to given value.


### GetTranslatedPros

`func (o *AllegroOpinion) GetTranslatedPros() string`

GetTranslatedPros returns the TranslatedPros field if non-nil, zero value otherwise.

### GetTranslatedProsOk

`func (o *AllegroOpinion) GetTranslatedProsOk() (*string, bool)`

GetTranslatedProsOk returns a tuple with the TranslatedPros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslatedPros

`func (o *AllegroOpinion) SetTranslatedPros(v string)`

SetTranslatedPros sets TranslatedPros field to given value.


### GetTranslatedCons

`func (o *AllegroOpinion) GetTranslatedCons() string`

GetTranslatedCons returns the TranslatedCons field if non-nil, zero value otherwise.

### GetTranslatedConsOk

`func (o *AllegroOpinion) GetTranslatedConsOk() (*string, bool)`

GetTranslatedConsOk returns a tuple with the TranslatedCons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslatedCons

`func (o *AllegroOpinion) SetTranslatedCons(v string)`

SetTranslatedCons sets TranslatedCons field to given value.


### GetId

`func (o *AllegroOpinion) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllegroOpinion) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllegroOpinion) SetId(v string)`

SetId sets Id field to given value.


### GetRatingPercent

`func (o *AllegroOpinion) GetRatingPercent() int32`

GetRatingPercent returns the RatingPercent field if non-nil, zero value otherwise.

### GetRatingPercentOk

`func (o *AllegroOpinion) GetRatingPercentOk() (*int32, bool)`

GetRatingPercentOk returns a tuple with the RatingPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatingPercent

`func (o *AllegroOpinion) SetRatingPercent(v int32)`

SetRatingPercent sets RatingPercent field to given value.


### GetPros

`func (o *AllegroOpinion) GetPros() string`

GetPros returns the Pros field if non-nil, zero value otherwise.

### GetProsOk

`func (o *AllegroOpinion) GetProsOk() (*string, bool)`

GetProsOk returns a tuple with the Pros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPros

`func (o *AllegroOpinion) SetPros(v string)`

SetPros sets Pros field to given value.


### GetCons

`func (o *AllegroOpinion) GetCons() string`

GetCons returns the Cons field if non-nil, zero value otherwise.

### GetConsOk

`func (o *AllegroOpinion) GetConsOk() (*string, bool)`

GetConsOk returns a tuple with the Cons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCons

`func (o *AllegroOpinion) SetCons(v string)`

SetCons sets Cons field to given value.


### GetLanguage

`func (o *AllegroOpinion) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *AllegroOpinion) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *AllegroOpinion) SetLanguage(v string)`

SetLanguage sets Language field to given value.


### GetSource

`func (o *AllegroOpinion) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *AllegroOpinion) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *AllegroOpinion) SetSource(v string)`

SetSource sets Source field to given value.


### GetSeller

`func (o *AllegroOpinion) GetSeller() string`

GetSeller returns the Seller field if non-nil, zero value otherwise.

### GetSellerOk

`func (o *AllegroOpinion) GetSellerOk() (*string, bool)`

GetSellerOk returns a tuple with the Seller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeller

`func (o *AllegroOpinion) SetSeller(v string)`

SetSeller sets Seller field to given value.


### GetHelpful

`func (o *AllegroOpinion) GetHelpful() int32`

GetHelpful returns the Helpful field if non-nil, zero value otherwise.

### GetHelpfulOk

`func (o *AllegroOpinion) GetHelpfulOk() (*int32, bool)`

GetHelpfulOk returns a tuple with the Helpful field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHelpful

`func (o *AllegroOpinion) SetHelpful(v int32)`

SetHelpful sets Helpful field to given value.


### GetUnhelpful

`func (o *AllegroOpinion) GetUnhelpful() int32`

GetUnhelpful returns the Unhelpful field if non-nil, zero value otherwise.

### GetUnhelpfulOk

`func (o *AllegroOpinion) GetUnhelpfulOk() (*int32, bool)`

GetUnhelpfulOk returns a tuple with the Unhelpful field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnhelpful

`func (o *AllegroOpinion) SetUnhelpful(v int32)`

SetUnhelpful sets Unhelpful field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


