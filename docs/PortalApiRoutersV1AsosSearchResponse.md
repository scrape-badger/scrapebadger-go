# PortalApiRoutersV1AsosSearchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** |  | 
**SearchTerm** | Pointer to **NullableString** |  | [optional] 
**CategoryName** | Pointer to **NullableString** |  | [optional] 
**TotalResults** | **int64** |  | 
**Offset** | **int64** |  | 
**Limit** | **int64** |  | 
**NextOffset** | Pointer to **NullableInt64** |  | [optional] 
**Products** | [**[]Product**](Product.md) |  | 
**Facets** | Pointer to **[]map[string]interface{}** |  | [optional] 

## Methods

### NewPortalApiRoutersV1AsosSearchResponse

`func NewPortalApiRoutersV1AsosSearchResponse(market string, totalResults int64, offset int64, limit int64, products []Product, ) *PortalApiRoutersV1AsosSearchResponse`

NewPortalApiRoutersV1AsosSearchResponse instantiates a new PortalApiRoutersV1AsosSearchResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPortalApiRoutersV1AsosSearchResponseWithDefaults

`func NewPortalApiRoutersV1AsosSearchResponseWithDefaults() *PortalApiRoutersV1AsosSearchResponse`

NewPortalApiRoutersV1AsosSearchResponseWithDefaults instantiates a new PortalApiRoutersV1AsosSearchResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *PortalApiRoutersV1AsosSearchResponse) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *PortalApiRoutersV1AsosSearchResponse) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetSearchTerm

`func (o *PortalApiRoutersV1AsosSearchResponse) GetSearchTerm() string`

GetSearchTerm returns the SearchTerm field if non-nil, zero value otherwise.

### GetSearchTermOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetSearchTermOk() (*string, bool)`

GetSearchTermOk returns a tuple with the SearchTerm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchTerm

`func (o *PortalApiRoutersV1AsosSearchResponse) SetSearchTerm(v string)`

SetSearchTerm sets SearchTerm field to given value.

### HasSearchTerm

`func (o *PortalApiRoutersV1AsosSearchResponse) HasSearchTerm() bool`

HasSearchTerm returns a boolean if a field has been set.

### SetSearchTermNil

`func (o *PortalApiRoutersV1AsosSearchResponse) SetSearchTermNil(b bool)`

 SetSearchTermNil sets the value for SearchTerm to be an explicit nil

### UnsetSearchTerm
`func (o *PortalApiRoutersV1AsosSearchResponse) UnsetSearchTerm()`

UnsetSearchTerm ensures that no value is present for SearchTerm, not even an explicit nil
### GetCategoryName

`func (o *PortalApiRoutersV1AsosSearchResponse) GetCategoryName() string`

GetCategoryName returns the CategoryName field if non-nil, zero value otherwise.

### GetCategoryNameOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetCategoryNameOk() (*string, bool)`

GetCategoryNameOk returns a tuple with the CategoryName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategoryName

`func (o *PortalApiRoutersV1AsosSearchResponse) SetCategoryName(v string)`

SetCategoryName sets CategoryName field to given value.

### HasCategoryName

`func (o *PortalApiRoutersV1AsosSearchResponse) HasCategoryName() bool`

HasCategoryName returns a boolean if a field has been set.

### SetCategoryNameNil

`func (o *PortalApiRoutersV1AsosSearchResponse) SetCategoryNameNil(b bool)`

 SetCategoryNameNil sets the value for CategoryName to be an explicit nil

### UnsetCategoryName
`func (o *PortalApiRoutersV1AsosSearchResponse) UnsetCategoryName()`

UnsetCategoryName ensures that no value is present for CategoryName, not even an explicit nil
### GetTotalResults

`func (o *PortalApiRoutersV1AsosSearchResponse) GetTotalResults() int64`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetTotalResultsOk() (*int64, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *PortalApiRoutersV1AsosSearchResponse) SetTotalResults(v int64)`

SetTotalResults sets TotalResults field to given value.


### GetOffset

`func (o *PortalApiRoutersV1AsosSearchResponse) GetOffset() int64`

GetOffset returns the Offset field if non-nil, zero value otherwise.

### GetOffsetOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetOffsetOk() (*int64, bool)`

GetOffsetOk returns a tuple with the Offset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffset

`func (o *PortalApiRoutersV1AsosSearchResponse) SetOffset(v int64)`

SetOffset sets Offset field to given value.


### GetLimit

`func (o *PortalApiRoutersV1AsosSearchResponse) GetLimit() int64`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetLimitOk() (*int64, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *PortalApiRoutersV1AsosSearchResponse) SetLimit(v int64)`

SetLimit sets Limit field to given value.


### GetNextOffset

`func (o *PortalApiRoutersV1AsosSearchResponse) GetNextOffset() int64`

GetNextOffset returns the NextOffset field if non-nil, zero value otherwise.

### GetNextOffsetOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetNextOffsetOk() (*int64, bool)`

GetNextOffsetOk returns a tuple with the NextOffset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextOffset

`func (o *PortalApiRoutersV1AsosSearchResponse) SetNextOffset(v int64)`

SetNextOffset sets NextOffset field to given value.

### HasNextOffset

`func (o *PortalApiRoutersV1AsosSearchResponse) HasNextOffset() bool`

HasNextOffset returns a boolean if a field has been set.

### SetNextOffsetNil

`func (o *PortalApiRoutersV1AsosSearchResponse) SetNextOffsetNil(b bool)`

 SetNextOffsetNil sets the value for NextOffset to be an explicit nil

### UnsetNextOffset
`func (o *PortalApiRoutersV1AsosSearchResponse) UnsetNextOffset()`

UnsetNextOffset ensures that no value is present for NextOffset, not even an explicit nil
### GetProducts

`func (o *PortalApiRoutersV1AsosSearchResponse) GetProducts() []Product`

GetProducts returns the Products field if non-nil, zero value otherwise.

### GetProductsOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetProductsOk() (*[]Product, bool)`

GetProductsOk returns a tuple with the Products field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProducts

`func (o *PortalApiRoutersV1AsosSearchResponse) SetProducts(v []Product)`

SetProducts sets Products field to given value.


### GetFacets

`func (o *PortalApiRoutersV1AsosSearchResponse) GetFacets() []map[string]interface{}`

GetFacets returns the Facets field if non-nil, zero value otherwise.

### GetFacetsOk

`func (o *PortalApiRoutersV1AsosSearchResponse) GetFacetsOk() (*[]map[string]interface{}, bool)`

GetFacetsOk returns a tuple with the Facets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFacets

`func (o *PortalApiRoutersV1AsosSearchResponse) SetFacets(v []map[string]interface{})`

SetFacets sets Facets field to given value.

### HasFacets

`func (o *PortalApiRoutersV1AsosSearchResponse) HasFacets() bool`

HasFacets returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


