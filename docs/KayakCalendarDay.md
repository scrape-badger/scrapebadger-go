# KayakCalendarDay

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Date** | **string** |  | 
**Price** | **float64** | Kayak&#39;s average for the day, so a search can find a lower one. | 
**Level** | **NullableString** | Low, medium or high beside the other days. | 

## Methods

### NewKayakCalendarDay

`func NewKayakCalendarDay(date string, price float64, level NullableString, ) *KayakCalendarDay`

NewKayakCalendarDay instantiates a new KayakCalendarDay object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakCalendarDayWithDefaults

`func NewKayakCalendarDayWithDefaults() *KayakCalendarDay`

NewKayakCalendarDayWithDefaults instantiates a new KayakCalendarDay object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDate

`func (o *KayakCalendarDay) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *KayakCalendarDay) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *KayakCalendarDay) SetDate(v string)`

SetDate sets Date field to given value.


### GetPrice

`func (o *KayakCalendarDay) GetPrice() float64`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *KayakCalendarDay) GetPriceOk() (*float64, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *KayakCalendarDay) SetPrice(v float64)`

SetPrice sets Price field to given value.


### GetLevel

`func (o *KayakCalendarDay) GetLevel() string`

GetLevel returns the Level field if non-nil, zero value otherwise.

### GetLevelOk

`func (o *KayakCalendarDay) GetLevelOk() (*string, bool)`

GetLevelOk returns a tuple with the Level field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLevel

`func (o *KayakCalendarDay) SetLevel(v string)`

SetLevel sets Level field to given value.


### SetLevelNil

`func (o *KayakCalendarDay) SetLevelNil(b bool)`

 SetLevelNil sets the value for Level to be an explicit nil

### UnsetLevel
`func (o *KayakCalendarDay) UnsetLevel()`

UnsetLevel ensures that no value is present for Level, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


