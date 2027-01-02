# KayakHotelCalendar

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**Destination** | [**KayakPlaceRef**](KayakPlaceRef.md) |  | 
**Days** | [**[]KayakHotelCalendarDay**](KayakHotelCalendarDay.md) | The days Kayak has rated, in order. A day that is missing has no rating. | 

## Methods

### NewKayakHotelCalendar

`func NewKayakHotelCalendar(market string, destination KayakPlaceRef, days []KayakHotelCalendarDay, ) *KayakHotelCalendar`

NewKayakHotelCalendar instantiates a new KayakHotelCalendar object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakHotelCalendarWithDefaults

`func NewKayakHotelCalendarWithDefaults() *KayakHotelCalendar`

NewKayakHotelCalendarWithDefaults instantiates a new KayakHotelCalendar object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakHotelCalendar) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakHotelCalendar) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakHotelCalendar) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetDestination

`func (o *KayakHotelCalendar) GetDestination() KayakPlaceRef`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *KayakHotelCalendar) GetDestinationOk() (*KayakPlaceRef, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *KayakHotelCalendar) SetDestination(v KayakPlaceRef)`

SetDestination sets Destination field to given value.


### GetDays

`func (o *KayakHotelCalendar) GetDays() []KayakHotelCalendarDay`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *KayakHotelCalendar) GetDaysOk() (*[]KayakHotelCalendarDay, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *KayakHotelCalendar) SetDays(v []KayakHotelCalendarDay)`

SetDays sets Days field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


