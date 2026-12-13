# AllegroReview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rating** | **float32** |  | 
**Body** | **string** |  | 
**PublishedAt** | **string** |  | 
**PublishedUtc** | **float32** |  | 
**Id** | **string** |  | 
**Source** | **string** |  | 
**Seller** | **string** |  | 
**Language** | **string** |  | 
**Pros** | **string** |  | 
**Cons** | **string** |  | 
**Flags** | **[]string** |  | 
**Helpful** | **NullableInt32** |  | 

## Methods

### NewAllegroReview

`func NewAllegroReview(rating float32, body string, publishedAt string, publishedUtc float32, id string, source string, seller string, language string, pros string, cons string, flags []string, helpful NullableInt32, ) *AllegroReview`

NewAllegroReview instantiates a new AllegroReview object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroReviewWithDefaults

`func NewAllegroReviewWithDefaults() *AllegroReview`

NewAllegroReviewWithDefaults instantiates a new AllegroReview object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRating

`func (o *AllegroReview) GetRating() float32`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *AllegroReview) GetRatingOk() (*float32, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *AllegroReview) SetRating(v float32)`

SetRating sets Rating field to given value.


### GetBody

`func (o *AllegroReview) GetBody() string`

GetBody returns the Body field if non-nil, zero value otherwise.

### GetBodyOk

`func (o *AllegroReview) GetBodyOk() (*string, bool)`

GetBodyOk returns a tuple with the Body field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBody

`func (o *AllegroReview) SetBody(v string)`

SetBody sets Body field to given value.


### GetPublishedAt

`func (o *AllegroReview) GetPublishedAt() string`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *AllegroReview) GetPublishedAtOk() (*string, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *AllegroReview) SetPublishedAt(v string)`

SetPublishedAt sets PublishedAt field to given value.


### GetPublishedUtc

`func (o *AllegroReview) GetPublishedUtc() float32`

GetPublishedUtc returns the PublishedUtc field if non-nil, zero value otherwise.

### GetPublishedUtcOk

`func (o *AllegroReview) GetPublishedUtcOk() (*float32, bool)`

GetPublishedUtcOk returns a tuple with the PublishedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedUtc

`func (o *AllegroReview) SetPublishedUtc(v float32)`

SetPublishedUtc sets PublishedUtc field to given value.


### GetId

`func (o *AllegroReview) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllegroReview) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllegroReview) SetId(v string)`

SetId sets Id field to given value.


### GetSource

`func (o *AllegroReview) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *AllegroReview) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *AllegroReview) SetSource(v string)`

SetSource sets Source field to given value.


### GetSeller

`func (o *AllegroReview) GetSeller() string`

GetSeller returns the Seller field if non-nil, zero value otherwise.

### GetSellerOk

`func (o *AllegroReview) GetSellerOk() (*string, bool)`

GetSellerOk returns a tuple with the Seller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeller

`func (o *AllegroReview) SetSeller(v string)`

SetSeller sets Seller field to given value.


### GetLanguage

`func (o *AllegroReview) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *AllegroReview) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *AllegroReview) SetLanguage(v string)`

SetLanguage sets Language field to given value.


### GetPros

`func (o *AllegroReview) GetPros() string`

GetPros returns the Pros field if non-nil, zero value otherwise.

### GetProsOk

`func (o *AllegroReview) GetProsOk() (*string, bool)`

GetProsOk returns a tuple with the Pros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPros

`func (o *AllegroReview) SetPros(v string)`

SetPros sets Pros field to given value.


### GetCons

`func (o *AllegroReview) GetCons() string`

GetCons returns the Cons field if non-nil, zero value otherwise.

### GetConsOk

`func (o *AllegroReview) GetConsOk() (*string, bool)`

GetConsOk returns a tuple with the Cons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCons

`func (o *AllegroReview) SetCons(v string)`

SetCons sets Cons field to given value.


### GetFlags

`func (o *AllegroReview) GetFlags() []string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *AllegroReview) GetFlagsOk() (*[]string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *AllegroReview) SetFlags(v []string)`

SetFlags sets Flags field to given value.


### GetHelpful

`func (o *AllegroReview) GetHelpful() int32`

GetHelpful returns the Helpful field if non-nil, zero value otherwise.

### GetHelpfulOk

`func (o *AllegroReview) GetHelpfulOk() (*int32, bool)`

GetHelpfulOk returns a tuple with the Helpful field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHelpful

`func (o *AllegroReview) SetHelpful(v int32)`

SetHelpful sets Helpful field to given value.


### SetHelpfulNil

`func (o *AllegroReview) SetHelpfulNil(b bool)`

 SetHelpfulNil sets the value for Helpful to be an explicit nil

### UnsetHelpful
`func (o *AllegroReview) UnsetHelpful()`

UnsetHelpful ensures that no value is present for Helpful, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


