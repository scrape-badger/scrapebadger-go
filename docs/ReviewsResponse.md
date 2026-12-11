# ReviewsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Business** | [**BusinessRef**](BusinessRef.md) |  | 
**Reviews** | [**[]Review**](Review.md) |  | 
**Page** | **int32** |  | 
**TotalPages** | **int32** | Pages reachable, at most 10. | 
**TotalReviews** | **int32** | Reviews matching the filters. | 
**HasMore** | **bool** |  | 
**Filters** | [**AppliedFilters**](AppliedFilters.md) | The filters Trustpilot applied. | 

## Methods

### NewReviewsResponse

`func NewReviewsResponse(business BusinessRef, reviews []Review, page int32, totalPages int32, totalReviews int32, hasMore bool, filters AppliedFilters, ) *ReviewsResponse`

NewReviewsResponse instantiates a new ReviewsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReviewsResponseWithDefaults

`func NewReviewsResponseWithDefaults() *ReviewsResponse`

NewReviewsResponseWithDefaults instantiates a new ReviewsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBusiness

`func (o *ReviewsResponse) GetBusiness() BusinessRef`

GetBusiness returns the Business field if non-nil, zero value otherwise.

### GetBusinessOk

`func (o *ReviewsResponse) GetBusinessOk() (*BusinessRef, bool)`

GetBusinessOk returns a tuple with the Business field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusiness

`func (o *ReviewsResponse) SetBusiness(v BusinessRef)`

SetBusiness sets Business field to given value.


### GetReviews

`func (o *ReviewsResponse) GetReviews() []Review`

GetReviews returns the Reviews field if non-nil, zero value otherwise.

### GetReviewsOk

`func (o *ReviewsResponse) GetReviewsOk() (*[]Review, bool)`

GetReviewsOk returns a tuple with the Reviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviews

`func (o *ReviewsResponse) SetReviews(v []Review)`

SetReviews sets Reviews field to given value.


### GetPage

`func (o *ReviewsResponse) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *ReviewsResponse) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *ReviewsResponse) SetPage(v int32)`

SetPage sets Page field to given value.


### GetTotalPages

`func (o *ReviewsResponse) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *ReviewsResponse) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *ReviewsResponse) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.


### GetTotalReviews

`func (o *ReviewsResponse) GetTotalReviews() int32`

GetTotalReviews returns the TotalReviews field if non-nil, zero value otherwise.

### GetTotalReviewsOk

`func (o *ReviewsResponse) GetTotalReviewsOk() (*int32, bool)`

GetTotalReviewsOk returns a tuple with the TotalReviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalReviews

`func (o *ReviewsResponse) SetTotalReviews(v int32)`

SetTotalReviews sets TotalReviews field to given value.


### GetHasMore

`func (o *ReviewsResponse) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *ReviewsResponse) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *ReviewsResponse) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.


### GetFilters

`func (o *ReviewsResponse) GetFilters() AppliedFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *ReviewsResponse) GetFiltersOk() (*AppliedFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *ReviewsResponse) SetFilters(v AppliedFilters)`

SetFilters sets Filters field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


