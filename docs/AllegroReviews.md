# AllegroReviews

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** |  | 
**OfferId** | **string** |  | 
**ProductId** | **string** |  | 
**Reviews** | [**[]AllegroReview**](AllegroReview.md) |  | 

## Methods

### NewAllegroReviews

`func NewAllegroReviews(market string, offerId string, productId string, reviews []AllegroReview, ) *AllegroReviews`

NewAllegroReviews instantiates a new AllegroReviews object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroReviewsWithDefaults

`func NewAllegroReviewsWithDefaults() *AllegroReviews`

NewAllegroReviewsWithDefaults instantiates a new AllegroReviews object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *AllegroReviews) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *AllegroReviews) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *AllegroReviews) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetOfferId

`func (o *AllegroReviews) GetOfferId() string`

GetOfferId returns the OfferId field if non-nil, zero value otherwise.

### GetOfferIdOk

`func (o *AllegroReviews) GetOfferIdOk() (*string, bool)`

GetOfferIdOk returns a tuple with the OfferId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfferId

`func (o *AllegroReviews) SetOfferId(v string)`

SetOfferId sets OfferId field to given value.


### GetProductId

`func (o *AllegroReviews) GetProductId() string`

GetProductId returns the ProductId field if non-nil, zero value otherwise.

### GetProductIdOk

`func (o *AllegroReviews) GetProductIdOk() (*string, bool)`

GetProductIdOk returns a tuple with the ProductId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductId

`func (o *AllegroReviews) SetProductId(v string)`

SetProductId sets ProductId field to given value.


### GetReviews

`func (o *AllegroReviews) GetReviews() []AllegroReview`

GetReviews returns the Reviews field if non-nil, zero value otherwise.

### GetReviewsOk

`func (o *AllegroReviews) GetReviewsOk() (*[]AllegroReview, bool)`

GetReviewsOk returns a tuple with the Reviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviews

`func (o *AllegroReviews) SetReviews(v []AllegroReview)`

SetReviews sets Reviews field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


