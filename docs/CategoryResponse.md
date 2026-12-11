# CategoryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Category** | [**CategoryInfo**](CategoryInfo.md) |  | 
**Country** | **string** |  | 
**Page** | **int32** |  | 
**TotalPages** | **int32** |  | 
**TotalResults** | **int32** |  | 
**HasMore** | **bool** |  | 
**Businesses** | [**[]CategoryBusiness**](CategoryBusiness.md) |  | 

## Methods

### NewCategoryResponse

`func NewCategoryResponse(category CategoryInfo, country string, page int32, totalPages int32, totalResults int32, hasMore bool, businesses []CategoryBusiness, ) *CategoryResponse`

NewCategoryResponse instantiates a new CategoryResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCategoryResponseWithDefaults

`func NewCategoryResponseWithDefaults() *CategoryResponse`

NewCategoryResponseWithDefaults instantiates a new CategoryResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCategory

`func (o *CategoryResponse) GetCategory() CategoryInfo`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *CategoryResponse) GetCategoryOk() (*CategoryInfo, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *CategoryResponse) SetCategory(v CategoryInfo)`

SetCategory sets Category field to given value.


### GetCountry

`func (o *CategoryResponse) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *CategoryResponse) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *CategoryResponse) SetCountry(v string)`

SetCountry sets Country field to given value.


### GetPage

`func (o *CategoryResponse) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *CategoryResponse) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *CategoryResponse) SetPage(v int32)`

SetPage sets Page field to given value.


### GetTotalPages

`func (o *CategoryResponse) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *CategoryResponse) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *CategoryResponse) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.


### GetTotalResults

`func (o *CategoryResponse) GetTotalResults() int32`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *CategoryResponse) GetTotalResultsOk() (*int32, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *CategoryResponse) SetTotalResults(v int32)`

SetTotalResults sets TotalResults field to given value.


### GetHasMore

`func (o *CategoryResponse) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *CategoryResponse) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *CategoryResponse) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.


### GetBusinesses

`func (o *CategoryResponse) GetBusinesses() []CategoryBusiness`

GetBusinesses returns the Businesses field if non-nil, zero value otherwise.

### GetBusinessesOk

`func (o *CategoryResponse) GetBusinessesOk() (*[]CategoryBusiness, bool)`

GetBusinessesOk returns a tuple with the Businesses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinesses

`func (o *CategoryResponse) SetBusinesses(v []CategoryBusiness)`

SetBusinesses sets Businesses field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


