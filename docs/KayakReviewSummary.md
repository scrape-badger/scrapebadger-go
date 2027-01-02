# KayakReviewSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Score** | **NullableFloat64** |  | 
**TotalReviews** | **int64** |  | 
**Travelers** | [**KayakTravelerCounts**](KayakTravelerCounts.md) |  | 
**Pros** | [**[]KayakCountedText**](KayakCountedText.md) |  | 
**Cons** | [**[]KayakCountedText**](KayakCountedText.md) |  | 
**Topics** | [**[]KayakCountedText**](KayakCountedText.md) |  | 

## Methods

### NewKayakReviewSummary

`func NewKayakReviewSummary(score NullableFloat64, totalReviews int64, travelers KayakTravelerCounts, pros []KayakCountedText, cons []KayakCountedText, topics []KayakCountedText, ) *KayakReviewSummary`

NewKayakReviewSummary instantiates a new KayakReviewSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakReviewSummaryWithDefaults

`func NewKayakReviewSummaryWithDefaults() *KayakReviewSummary`

NewKayakReviewSummaryWithDefaults instantiates a new KayakReviewSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetScore

`func (o *KayakReviewSummary) GetScore() float64`

GetScore returns the Score field if non-nil, zero value otherwise.

### GetScoreOk

`func (o *KayakReviewSummary) GetScoreOk() (*float64, bool)`

GetScoreOk returns a tuple with the Score field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScore

`func (o *KayakReviewSummary) SetScore(v float64)`

SetScore sets Score field to given value.


### SetScoreNil

`func (o *KayakReviewSummary) SetScoreNil(b bool)`

 SetScoreNil sets the value for Score to be an explicit nil

### UnsetScore
`func (o *KayakReviewSummary) UnsetScore()`

UnsetScore ensures that no value is present for Score, not even an explicit nil
### GetTotalReviews

`func (o *KayakReviewSummary) GetTotalReviews() int64`

GetTotalReviews returns the TotalReviews field if non-nil, zero value otherwise.

### GetTotalReviewsOk

`func (o *KayakReviewSummary) GetTotalReviewsOk() (*int64, bool)`

GetTotalReviewsOk returns a tuple with the TotalReviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalReviews

`func (o *KayakReviewSummary) SetTotalReviews(v int64)`

SetTotalReviews sets TotalReviews field to given value.


### GetTravelers

`func (o *KayakReviewSummary) GetTravelers() KayakTravelerCounts`

GetTravelers returns the Travelers field if non-nil, zero value otherwise.

### GetTravelersOk

`func (o *KayakReviewSummary) GetTravelersOk() (*KayakTravelerCounts, bool)`

GetTravelersOk returns a tuple with the Travelers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTravelers

`func (o *KayakReviewSummary) SetTravelers(v KayakTravelerCounts)`

SetTravelers sets Travelers field to given value.


### GetPros

`func (o *KayakReviewSummary) GetPros() []KayakCountedText`

GetPros returns the Pros field if non-nil, zero value otherwise.

### GetProsOk

`func (o *KayakReviewSummary) GetProsOk() (*[]KayakCountedText, bool)`

GetProsOk returns a tuple with the Pros field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPros

`func (o *KayakReviewSummary) SetPros(v []KayakCountedText)`

SetPros sets Pros field to given value.


### GetCons

`func (o *KayakReviewSummary) GetCons() []KayakCountedText`

GetCons returns the Cons field if non-nil, zero value otherwise.

### GetConsOk

`func (o *KayakReviewSummary) GetConsOk() (*[]KayakCountedText, bool)`

GetConsOk returns a tuple with the Cons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCons

`func (o *KayakReviewSummary) SetCons(v []KayakCountedText)`

SetCons sets Cons field to given value.


### GetTopics

`func (o *KayakReviewSummary) GetTopics() []KayakCountedText`

GetTopics returns the Topics field if non-nil, zero value otherwise.

### GetTopicsOk

`func (o *KayakReviewSummary) GetTopicsOk() (*[]KayakCountedText, bool)`

GetTopicsOk returns a tuple with the Topics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopics

`func (o *KayakReviewSummary) SetTopics(v []KayakCountedText)`

SetTopics sets Topics field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


