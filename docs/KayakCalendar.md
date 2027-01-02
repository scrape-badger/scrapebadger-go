# KayakCalendar

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**Currency** | **string** | The currency of every price, as ISO 4217. | 
**Days** | [**[]KayakCalendarDay**](KayakCalendarDay.md) |  | 

## Methods

### NewKayakCalendar

`func NewKayakCalendar(market string, currency string, days []KayakCalendarDay, ) *KayakCalendar`

NewKayakCalendar instantiates a new KayakCalendar object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakCalendarWithDefaults

`func NewKayakCalendarWithDefaults() *KayakCalendar`

NewKayakCalendarWithDefaults instantiates a new KayakCalendar object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakCalendar) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakCalendar) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakCalendar) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetCurrency

`func (o *KayakCalendar) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *KayakCalendar) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *KayakCalendar) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetDays

`func (o *KayakCalendar) GetDays() []KayakCalendarDay`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *KayakCalendar) GetDaysOk() (*[]KayakCalendarDay, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *KayakCalendar) SetDays(v []KayakCalendarDay)`

SetDays sets Days field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


