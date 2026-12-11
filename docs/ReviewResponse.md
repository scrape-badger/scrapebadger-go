# ReviewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Business** | [**BusinessRef**](BusinessRef.md) |  | 
**Review** | [**Review**](Review.md) |  | 

## Methods

### NewReviewResponse

`func NewReviewResponse(business BusinessRef, review Review, ) *ReviewResponse`

NewReviewResponse instantiates a new ReviewResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReviewResponseWithDefaults

`func NewReviewResponseWithDefaults() *ReviewResponse`

NewReviewResponseWithDefaults instantiates a new ReviewResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBusiness

`func (o *ReviewResponse) GetBusiness() BusinessRef`

GetBusiness returns the Business field if non-nil, zero value otherwise.

### GetBusinessOk

`func (o *ReviewResponse) GetBusinessOk() (*BusinessRef, bool)`

GetBusinessOk returns a tuple with the Business field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusiness

`func (o *ReviewResponse) SetBusiness(v BusinessRef)`

SetBusiness sets Business field to given value.


### GetReview

`func (o *ReviewResponse) GetReview() Review`

GetReview returns the Review field if non-nil, zero value otherwise.

### GetReviewOk

`func (o *ReviewResponse) GetReviewOk() (*Review, bool)`

GetReviewOk returns a tuple with the Review field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReview

`func (o *ReviewResponse) SetReview(v Review)`

SetReview sets Review field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


