# KayakHotelReviews

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** | The country site asked. | 
**HotelId** | **int64** |  | 
**TotalResults** | **int64** | Results of the search before filters. | 
**Page** | **int64** | The page, from 1. | 
**HasMore** | **bool** | There is a next page. | 
**Summary** | [**NullableKayakReviewSummary**](KayakReviewSummary.md) | Comes with the first page. | 
**Reviews** | [**[]KayakReview**](KayakReview.md) |  | 

## Methods

### NewKayakHotelReviews

`func NewKayakHotelReviews(market string, hotelId int64, totalResults int64, page int64, hasMore bool, summary NullableKayakReviewSummary, reviews []KayakReview, ) *KayakHotelReviews`

NewKayakHotelReviews instantiates a new KayakHotelReviews object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakHotelReviewsWithDefaults

`func NewKayakHotelReviewsWithDefaults() *KayakHotelReviews`

NewKayakHotelReviewsWithDefaults instantiates a new KayakHotelReviews object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *KayakHotelReviews) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *KayakHotelReviews) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *KayakHotelReviews) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetHotelId

`func (o *KayakHotelReviews) GetHotelId() int64`

GetHotelId returns the HotelId field if non-nil, zero value otherwise.

### GetHotelIdOk

`func (o *KayakHotelReviews) GetHotelIdOk() (*int64, bool)`

GetHotelIdOk returns a tuple with the HotelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHotelId

`func (o *KayakHotelReviews) SetHotelId(v int64)`

SetHotelId sets HotelId field to given value.


### GetTotalResults

`func (o *KayakHotelReviews) GetTotalResults() int64`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *KayakHotelReviews) GetTotalResultsOk() (*int64, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *KayakHotelReviews) SetTotalResults(v int64)`

SetTotalResults sets TotalResults field to given value.


### GetPage

`func (o *KayakHotelReviews) GetPage() int64`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *KayakHotelReviews) GetPageOk() (*int64, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *KayakHotelReviews) SetPage(v int64)`

SetPage sets Page field to given value.


### GetHasMore

`func (o *KayakHotelReviews) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *KayakHotelReviews) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *KayakHotelReviews) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.


### GetSummary

`func (o *KayakHotelReviews) GetSummary() KayakReviewSummary`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *KayakHotelReviews) GetSummaryOk() (*KayakReviewSummary, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *KayakHotelReviews) SetSummary(v KayakReviewSummary)`

SetSummary sets Summary field to given value.


### SetSummaryNil

`func (o *KayakHotelReviews) SetSummaryNil(b bool)`

 SetSummaryNil sets the value for Summary to be an explicit nil

### UnsetSummary
`func (o *KayakHotelReviews) UnsetSummary()`

UnsetSummary ensures that no value is present for Summary, not even an explicit nil
### GetReviews

`func (o *KayakHotelReviews) GetReviews() []KayakReview`

GetReviews returns the Reviews field if non-nil, zero value otherwise.

### GetReviewsOk

`func (o *KayakHotelReviews) GetReviewsOk() (*[]KayakReview, bool)`

GetReviewsOk returns a tuple with the Reviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviews

`func (o *KayakHotelReviews) SetReviews(v []KayakReview)`

SetReviews sets Reviews field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


