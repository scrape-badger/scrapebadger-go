# KayakRating

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Score** | **float64** |  | 
**Label** | **NullableString** |  | 
**ReviewCount** | **int64** |  | 

## Methods

### NewKayakRating

`func NewKayakRating(score float64, label NullableString, reviewCount int64, ) *KayakRating`

NewKayakRating instantiates a new KayakRating object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakRatingWithDefaults

`func NewKayakRatingWithDefaults() *KayakRating`

NewKayakRatingWithDefaults instantiates a new KayakRating object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetScore

`func (o *KayakRating) GetScore() float64`

GetScore returns the Score field if non-nil, zero value otherwise.

### GetScoreOk

`func (o *KayakRating) GetScoreOk() (*float64, bool)`

GetScoreOk returns a tuple with the Score field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScore

`func (o *KayakRating) SetScore(v float64)`

SetScore sets Score field to given value.


### GetLabel

`func (o *KayakRating) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *KayakRating) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *KayakRating) SetLabel(v string)`

SetLabel sets Label field to given value.


### SetLabelNil

`func (o *KayakRating) SetLabelNil(b bool)`

 SetLabelNil sets the value for Label to be an explicit nil

### UnsetLabel
`func (o *KayakRating) UnsetLabel()`

UnsetLabel ensures that no value is present for Label, not even an explicit nil
### GetReviewCount

`func (o *KayakRating) GetReviewCount() int64`

GetReviewCount returns the ReviewCount field if non-nil, zero value otherwise.

### GetReviewCountOk

`func (o *KayakRating) GetReviewCountOk() (*int64, bool)`

GetReviewCountOk returns a tuple with the ReviewCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewCount

`func (o *KayakRating) SetReviewCount(v int64)`

SetReviewCount sets ReviewCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


