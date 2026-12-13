# AllegroRating

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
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


