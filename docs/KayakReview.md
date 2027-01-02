# KayakReview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Score** | **float64** |  | 
**Label** | **NullableString** |  | 
**Author** | **NullableString** |  | 
**Date** | **NullableString** |  | 
**Positive** | **NullableString** |  | 
**Negative** | **NullableString** |  | 
**Text** | **NullableString** |  | 
**Source** | **NullableString** |  | 

## Methods

### NewKayakReview

`func NewKayakReview(id string, score float64, label NullableString, author NullableString, date NullableString, positive NullableString, negative NullableString, text NullableString, source NullableString, ) *KayakReview`

NewKayakReview instantiates a new KayakReview object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakReviewWithDefaults

`func NewKayakReviewWithDefaults() *KayakReview`

NewKayakReviewWithDefaults instantiates a new KayakReview object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *KayakReview) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *KayakReview) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *KayakReview) SetId(v string)`

SetId sets Id field to given value.


### GetScore

`func (o *KayakReview) GetScore() float64`

GetScore returns the Score field if non-nil, zero value otherwise.

### GetScoreOk

`func (o *KayakReview) GetScoreOk() (*float64, bool)`

GetScoreOk returns a tuple with the Score field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScore

`func (o *KayakReview) SetScore(v float64)`

SetScore sets Score field to given value.


### GetLabel

`func (o *KayakReview) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *KayakReview) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *KayakReview) SetLabel(v string)`

SetLabel sets Label field to given value.


### SetLabelNil

`func (o *KayakReview) SetLabelNil(b bool)`

 SetLabelNil sets the value for Label to be an explicit nil

### UnsetLabel
`func (o *KayakReview) UnsetLabel()`

UnsetLabel ensures that no value is present for Label, not even an explicit nil
### GetAuthor

`func (o *KayakReview) GetAuthor() string`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *KayakReview) GetAuthorOk() (*string, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *KayakReview) SetAuthor(v string)`

SetAuthor sets Author field to given value.


### SetAuthorNil

`func (o *KayakReview) SetAuthorNil(b bool)`

 SetAuthorNil sets the value for Author to be an explicit nil

### UnsetAuthor
`func (o *KayakReview) UnsetAuthor()`

UnsetAuthor ensures that no value is present for Author, not even an explicit nil
### GetDate

`func (o *KayakReview) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *KayakReview) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *KayakReview) SetDate(v string)`

SetDate sets Date field to given value.


### SetDateNil

`func (o *KayakReview) SetDateNil(b bool)`

 SetDateNil sets the value for Date to be an explicit nil

### UnsetDate
`func (o *KayakReview) UnsetDate()`

UnsetDate ensures that no value is present for Date, not even an explicit nil
### GetPositive

`func (o *KayakReview) GetPositive() string`

GetPositive returns the Positive field if non-nil, zero value otherwise.

### GetPositiveOk

`func (o *KayakReview) GetPositiveOk() (*string, bool)`

GetPositiveOk returns a tuple with the Positive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPositive

`func (o *KayakReview) SetPositive(v string)`

SetPositive sets Positive field to given value.


### SetPositiveNil

`func (o *KayakReview) SetPositiveNil(b bool)`

 SetPositiveNil sets the value for Positive to be an explicit nil

### UnsetPositive
`func (o *KayakReview) UnsetPositive()`

UnsetPositive ensures that no value is present for Positive, not even an explicit nil
### GetNegative

`func (o *KayakReview) GetNegative() string`

GetNegative returns the Negative field if non-nil, zero value otherwise.

### GetNegativeOk

`func (o *KayakReview) GetNegativeOk() (*string, bool)`

GetNegativeOk returns a tuple with the Negative field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNegative

`func (o *KayakReview) SetNegative(v string)`

SetNegative sets Negative field to given value.


### SetNegativeNil

`func (o *KayakReview) SetNegativeNil(b bool)`

 SetNegativeNil sets the value for Negative to be an explicit nil

### UnsetNegative
`func (o *KayakReview) UnsetNegative()`

UnsetNegative ensures that no value is present for Negative, not even an explicit nil
### GetText

`func (o *KayakReview) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *KayakReview) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *KayakReview) SetText(v string)`

SetText sets Text field to given value.


### SetTextNil

`func (o *KayakReview) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *KayakReview) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetSource

`func (o *KayakReview) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *KayakReview) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *KayakReview) SetSource(v string)`

SetSource sets Source field to given value.


### SetSourceNil

`func (o *KayakReview) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *KayakReview) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


