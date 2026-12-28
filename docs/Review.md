# Review

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Url** | **string** |  | 
**Title** | Pointer to **NullableString** |  | [optional] 
**Text** | **string** |  | 
**Rating** | **int64** |  | 
**Language** | Pointer to **NullableString** |  | [optional] 
**PublishedAt** | Pointer to **NullableString** |  | [optional] 
**ExperiencedAt** | Pointer to **NullableString** | Date of the experience. | [optional] 
**UpdatedAt** | Pointer to **NullableString** |  | [optional] 
**Likes** | **int64** |  | 
**Source** | Pointer to **NullableString** | How the review was collected, e.g. Organic, Invitation. | [optional] 
**IsVerified** | **bool** |  | 
**VerificationLevel** | Pointer to **NullableString** |  | [optional] 
**VerificationSource** | Pointer to **NullableString** |  | [optional] 
**Consumer** | [**Consumer**](Consumer.md) |  | 
**Reply** | Pointer to [**NullableReply**](Reply.md) | The business&#39;s public reply. | [optional] 

## Methods

### NewReview

`func NewReview(id string, url string, text string, rating int64, likes int64, isVerified bool, consumer Consumer, ) *Review`

NewReview instantiates a new Review object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReviewWithDefaults

`func NewReviewWithDefaults() *Review`

NewReviewWithDefaults instantiates a new Review object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Review) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Review) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Review) SetId(v string)`

SetId sets Id field to given value.


### GetUrl

`func (o *Review) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *Review) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *Review) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetTitle

`func (o *Review) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *Review) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *Review) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *Review) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### SetTitleNil

`func (o *Review) SetTitleNil(b bool)`

 SetTitleNil sets the value for Title to be an explicit nil

### UnsetTitle
`func (o *Review) UnsetTitle()`

UnsetTitle ensures that no value is present for Title, not even an explicit nil
### GetText

`func (o *Review) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *Review) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *Review) SetText(v string)`

SetText sets Text field to given value.


### GetRating

`func (o *Review) GetRating() int64`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *Review) GetRatingOk() (*int64, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *Review) SetRating(v int64)`

SetRating sets Rating field to given value.


### GetLanguage

`func (o *Review) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *Review) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *Review) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *Review) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### SetLanguageNil

`func (o *Review) SetLanguageNil(b bool)`

 SetLanguageNil sets the value for Language to be an explicit nil

### UnsetLanguage
`func (o *Review) UnsetLanguage()`

UnsetLanguage ensures that no value is present for Language, not even an explicit nil
### GetPublishedAt

`func (o *Review) GetPublishedAt() string`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *Review) GetPublishedAtOk() (*string, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *Review) SetPublishedAt(v string)`

SetPublishedAt sets PublishedAt field to given value.

### HasPublishedAt

`func (o *Review) HasPublishedAt() bool`

HasPublishedAt returns a boolean if a field has been set.

### SetPublishedAtNil

`func (o *Review) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *Review) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetExperiencedAt

`func (o *Review) GetExperiencedAt() string`

GetExperiencedAt returns the ExperiencedAt field if non-nil, zero value otherwise.

### GetExperiencedAtOk

`func (o *Review) GetExperiencedAtOk() (*string, bool)`

GetExperiencedAtOk returns a tuple with the ExperiencedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExperiencedAt

`func (o *Review) SetExperiencedAt(v string)`

SetExperiencedAt sets ExperiencedAt field to given value.

### HasExperiencedAt

`func (o *Review) HasExperiencedAt() bool`

HasExperiencedAt returns a boolean if a field has been set.

### SetExperiencedAtNil

`func (o *Review) SetExperiencedAtNil(b bool)`

 SetExperiencedAtNil sets the value for ExperiencedAt to be an explicit nil

### UnsetExperiencedAt
`func (o *Review) UnsetExperiencedAt()`

UnsetExperiencedAt ensures that no value is present for ExperiencedAt, not even an explicit nil
### GetUpdatedAt

`func (o *Review) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Review) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Review) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *Review) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### SetUpdatedAtNil

`func (o *Review) SetUpdatedAtNil(b bool)`

 SetUpdatedAtNil sets the value for UpdatedAt to be an explicit nil

### UnsetUpdatedAt
`func (o *Review) UnsetUpdatedAt()`

UnsetUpdatedAt ensures that no value is present for UpdatedAt, not even an explicit nil
### GetLikes

`func (o *Review) GetLikes() int64`

GetLikes returns the Likes field if non-nil, zero value otherwise.

### GetLikesOk

`func (o *Review) GetLikesOk() (*int64, bool)`

GetLikesOk returns a tuple with the Likes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLikes

`func (o *Review) SetLikes(v int64)`

SetLikes sets Likes field to given value.


### GetSource

`func (o *Review) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *Review) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *Review) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *Review) HasSource() bool`

HasSource returns a boolean if a field has been set.

### SetSourceNil

`func (o *Review) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *Review) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil
### GetIsVerified

`func (o *Review) GetIsVerified() bool`

GetIsVerified returns the IsVerified field if non-nil, zero value otherwise.

### GetIsVerifiedOk

`func (o *Review) GetIsVerifiedOk() (*bool, bool)`

GetIsVerifiedOk returns a tuple with the IsVerified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsVerified

`func (o *Review) SetIsVerified(v bool)`

SetIsVerified sets IsVerified field to given value.


### GetVerificationLevel

`func (o *Review) GetVerificationLevel() string`

GetVerificationLevel returns the VerificationLevel field if non-nil, zero value otherwise.

### GetVerificationLevelOk

`func (o *Review) GetVerificationLevelOk() (*string, bool)`

GetVerificationLevelOk returns a tuple with the VerificationLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerificationLevel

`func (o *Review) SetVerificationLevel(v string)`

SetVerificationLevel sets VerificationLevel field to given value.

### HasVerificationLevel

`func (o *Review) HasVerificationLevel() bool`

HasVerificationLevel returns a boolean if a field has been set.

### SetVerificationLevelNil

`func (o *Review) SetVerificationLevelNil(b bool)`

 SetVerificationLevelNil sets the value for VerificationLevel to be an explicit nil

### UnsetVerificationLevel
`func (o *Review) UnsetVerificationLevel()`

UnsetVerificationLevel ensures that no value is present for VerificationLevel, not even an explicit nil
### GetVerificationSource

`func (o *Review) GetVerificationSource() string`

GetVerificationSource returns the VerificationSource field if non-nil, zero value otherwise.

### GetVerificationSourceOk

`func (o *Review) GetVerificationSourceOk() (*string, bool)`

GetVerificationSourceOk returns a tuple with the VerificationSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerificationSource

`func (o *Review) SetVerificationSource(v string)`

SetVerificationSource sets VerificationSource field to given value.

### HasVerificationSource

`func (o *Review) HasVerificationSource() bool`

HasVerificationSource returns a boolean if a field has been set.

### SetVerificationSourceNil

`func (o *Review) SetVerificationSourceNil(b bool)`

 SetVerificationSourceNil sets the value for VerificationSource to be an explicit nil

### UnsetVerificationSource
`func (o *Review) UnsetVerificationSource()`

UnsetVerificationSource ensures that no value is present for VerificationSource, not even an explicit nil
### GetConsumer

`func (o *Review) GetConsumer() Consumer`

GetConsumer returns the Consumer field if non-nil, zero value otherwise.

### GetConsumerOk

`func (o *Review) GetConsumerOk() (*Consumer, bool)`

GetConsumerOk returns a tuple with the Consumer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsumer

`func (o *Review) SetConsumer(v Consumer)`

SetConsumer sets Consumer field to given value.


### GetReply

`func (o *Review) GetReply() Reply`

GetReply returns the Reply field if non-nil, zero value otherwise.

### GetReplyOk

`func (o *Review) GetReplyOk() (*Reply, bool)`

GetReplyOk returns a tuple with the Reply field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReply

`func (o *Review) SetReply(v Reply)`

SetReply sets Reply field to given value.

### HasReply

`func (o *Review) HasReply() bool`

HasReply returns a boolean if a field has been set.

### SetReplyNil

`func (o *Review) SetReplyNil(b bool)`

 SetReplyNil sets the value for Reply to be an explicit nil

### UnsetReply
`func (o *Review) UnsetReply()`

UnsetReply ensures that no value is present for Reply, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


