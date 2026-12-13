# AllegroRatings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** |  | 
**TotalResults** | **int32** |  | 
**TotalPages** | **int32** |  | 
**Page** | **int32** |  | 
**NextPage** | **NullableInt32** |  | 
**SellerId** | **string** |  | 
**Ratings** | [**[]AllegroRating**](AllegroRating.md) |  | 

## Methods

### NewAllegroRatings

`func NewAllegroRatings(market string, totalResults int32, totalPages int32, page int32, nextPage NullableInt32, sellerId string, ratings []AllegroRating, ) *AllegroRatings`

NewAllegroRatings instantiates a new AllegroRatings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroRatingsWithDefaults

`func NewAllegroRatingsWithDefaults() *AllegroRatings`

NewAllegroRatingsWithDefaults instantiates a new AllegroRatings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *AllegroRatings) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *AllegroRatings) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *AllegroRatings) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetTotalResults

`func (o *AllegroRatings) GetTotalResults() int32`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *AllegroRatings) GetTotalResultsOk() (*int32, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *AllegroRatings) SetTotalResults(v int32)`

SetTotalResults sets TotalResults field to given value.


### GetTotalPages

`func (o *AllegroRatings) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *AllegroRatings) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *AllegroRatings) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.


### GetPage

`func (o *AllegroRatings) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *AllegroRatings) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *AllegroRatings) SetPage(v int32)`

SetPage sets Page field to given value.


### GetNextPage

`func (o *AllegroRatings) GetNextPage() int32`

GetNextPage returns the NextPage field if non-nil, zero value otherwise.

### GetNextPageOk

`func (o *AllegroRatings) GetNextPageOk() (*int32, bool)`

GetNextPageOk returns a tuple with the NextPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPage

`func (o *AllegroRatings) SetNextPage(v int32)`

SetNextPage sets NextPage field to given value.


### SetNextPageNil

`func (o *AllegroRatings) SetNextPageNil(b bool)`

 SetNextPageNil sets the value for NextPage to be an explicit nil

### UnsetNextPage
`func (o *AllegroRatings) UnsetNextPage()`

UnsetNextPage ensures that no value is present for NextPage, not even an explicit nil
### GetSellerId

`func (o *AllegroRatings) GetSellerId() string`

GetSellerId returns the SellerId field if non-nil, zero value otherwise.

### GetSellerIdOk

`func (o *AllegroRatings) GetSellerIdOk() (*string, bool)`

GetSellerIdOk returns a tuple with the SellerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerId

`func (o *AllegroRatings) SetSellerId(v string)`

SetSellerId sets SellerId field to given value.


### GetRatings

`func (o *AllegroRatings) GetRatings() []AllegroRating`

GetRatings returns the Ratings field if non-nil, zero value otherwise.

### GetRatingsOk

`func (o *AllegroRatings) GetRatingsOk() (*[]AllegroRating, bool)`

GetRatingsOk returns a tuple with the Ratings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatings

`func (o *AllegroRatings) SetRatings(v []AllegroRating)`

SetRatings sets Ratings field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


