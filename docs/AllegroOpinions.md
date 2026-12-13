# AllegroOpinions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** |  | 
**TotalResults** | **int32** |  | 
**TotalPages** | **int32** |  | 
**Page** | **int32** |  | 
**NextPage** | **NullableInt32** |  | 
**ProductId** | **string** |  | 
**Reviews** | [**[]AllegroOpinion**](AllegroOpinion.md) |  | 
**Features** | [**[]AllegroFeature**](AllegroFeature.md) |  | 

## Methods

### NewAllegroOpinions

`func NewAllegroOpinions(market string, totalResults int32, totalPages int32, page int32, nextPage NullableInt32, productId string, reviews []AllegroOpinion, features []AllegroFeature, ) *AllegroOpinions`

NewAllegroOpinions instantiates a new AllegroOpinions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroOpinionsWithDefaults

`func NewAllegroOpinionsWithDefaults() *AllegroOpinions`

NewAllegroOpinionsWithDefaults instantiates a new AllegroOpinions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *AllegroOpinions) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *AllegroOpinions) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *AllegroOpinions) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetTotalResults

`func (o *AllegroOpinions) GetTotalResults() int32`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *AllegroOpinions) GetTotalResultsOk() (*int32, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *AllegroOpinions) SetTotalResults(v int32)`

SetTotalResults sets TotalResults field to given value.


### GetTotalPages

`func (o *AllegroOpinions) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *AllegroOpinions) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *AllegroOpinions) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.


### GetPage

`func (o *AllegroOpinions) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *AllegroOpinions) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *AllegroOpinions) SetPage(v int32)`

SetPage sets Page field to given value.


### GetNextPage

`func (o *AllegroOpinions) GetNextPage() int32`

GetNextPage returns the NextPage field if non-nil, zero value otherwise.

### GetNextPageOk

`func (o *AllegroOpinions) GetNextPageOk() (*int32, bool)`

GetNextPageOk returns a tuple with the NextPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPage

`func (o *AllegroOpinions) SetNextPage(v int32)`

SetNextPage sets NextPage field to given value.


### SetNextPageNil

`func (o *AllegroOpinions) SetNextPageNil(b bool)`

 SetNextPageNil sets the value for NextPage to be an explicit nil

### UnsetNextPage
`func (o *AllegroOpinions) UnsetNextPage()`

UnsetNextPage ensures that no value is present for NextPage, not even an explicit nil
### GetProductId

`func (o *AllegroOpinions) GetProductId() string`

GetProductId returns the ProductId field if non-nil, zero value otherwise.

### GetProductIdOk

`func (o *AllegroOpinions) GetProductIdOk() (*string, bool)`

GetProductIdOk returns a tuple with the ProductId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductId

`func (o *AllegroOpinions) SetProductId(v string)`

SetProductId sets ProductId field to given value.


### GetReviews

`func (o *AllegroOpinions) GetReviews() []AllegroOpinion`

GetReviews returns the Reviews field if non-nil, zero value otherwise.

### GetReviewsOk

`func (o *AllegroOpinions) GetReviewsOk() (*[]AllegroOpinion, bool)`

GetReviewsOk returns a tuple with the Reviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviews

`func (o *AllegroOpinions) SetReviews(v []AllegroOpinion)`

SetReviews sets Reviews field to given value.


### GetFeatures

`func (o *AllegroOpinions) GetFeatures() []AllegroFeature`

GetFeatures returns the Features field if non-nil, zero value otherwise.

### GetFeaturesOk

`func (o *AllegroOpinions) GetFeaturesOk() (*[]AllegroFeature, bool)`

GetFeaturesOk returns a tuple with the Features field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatures

`func (o *AllegroOpinions) SetFeatures(v []AllegroFeature)`

SetFeatures sets Features field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


