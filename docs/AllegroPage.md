# AllegroPage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SuggestedCategoryPath** | Pointer to [**[]AllegroCategoryNode**](AllegroCategoryNode.md) | Localized suggested category hierarchy, from root to leaf. | [optional] 
**SearchPhrase** | **string** |  | 
**Order** | **string** |  | 
**AvailableCount** | **NullableInt32** |  | 
**ProductsCount** | **NullableInt32** |  | 
**AppliedFiltersCount** | **NullableInt32** |  | 
**ProductsListing** | **NullableBool** |  | 
**ResultSetTooLarge** | **NullableBool** |  | 
**Market** | **string** |  | 
**Page** | **int32** |  | 
**TotalResults** | **int32** |  | 
**TotalPages** | **int32** |  | 
**NextPage** | **NullableInt32** |  | 
**Items** | [**[]AllegroItem**](AllegroItem.md) |  | 

## Methods

### NewAllegroPage

`func NewAllegroPage(searchPhrase string, order string, availableCount NullableInt32, productsCount NullableInt32, appliedFiltersCount NullableInt32, productsListing NullableBool, resultSetTooLarge NullableBool, market string, page int32, totalResults int32, totalPages int32, nextPage NullableInt32, items []AllegroItem, ) *AllegroPage`

NewAllegroPage instantiates a new AllegroPage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroPageWithDefaults

`func NewAllegroPageWithDefaults() *AllegroPage`

NewAllegroPageWithDefaults instantiates a new AllegroPage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuggestedCategoryPath

`func (o *AllegroPage) GetSuggestedCategoryPath() []AllegroCategoryNode`

GetSuggestedCategoryPath returns the SuggestedCategoryPath field if non-nil, zero value otherwise.

### GetSuggestedCategoryPathOk

`func (o *AllegroPage) GetSuggestedCategoryPathOk() (*[]AllegroCategoryNode, bool)`

GetSuggestedCategoryPathOk returns a tuple with the SuggestedCategoryPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuggestedCategoryPath

`func (o *AllegroPage) SetSuggestedCategoryPath(v []AllegroCategoryNode)`

SetSuggestedCategoryPath sets SuggestedCategoryPath field to given value.

### HasSuggestedCategoryPath

`func (o *AllegroPage) HasSuggestedCategoryPath() bool`

HasSuggestedCategoryPath returns a boolean if a field has been set.

### GetSearchPhrase

`func (o *AllegroPage) GetSearchPhrase() string`

GetSearchPhrase returns the SearchPhrase field if non-nil, zero value otherwise.

### GetSearchPhraseOk

`func (o *AllegroPage) GetSearchPhraseOk() (*string, bool)`

GetSearchPhraseOk returns a tuple with the SearchPhrase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchPhrase

`func (o *AllegroPage) SetSearchPhrase(v string)`

SetSearchPhrase sets SearchPhrase field to given value.


### GetOrder

`func (o *AllegroPage) GetOrder() string`

GetOrder returns the Order field if non-nil, zero value otherwise.

### GetOrderOk

`func (o *AllegroPage) GetOrderOk() (*string, bool)`

GetOrderOk returns a tuple with the Order field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrder

`func (o *AllegroPage) SetOrder(v string)`

SetOrder sets Order field to given value.


### GetAvailableCount

`func (o *AllegroPage) GetAvailableCount() int32`

GetAvailableCount returns the AvailableCount field if non-nil, zero value otherwise.

### GetAvailableCountOk

`func (o *AllegroPage) GetAvailableCountOk() (*int32, bool)`

GetAvailableCountOk returns a tuple with the AvailableCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailableCount

`func (o *AllegroPage) SetAvailableCount(v int32)`

SetAvailableCount sets AvailableCount field to given value.


### SetAvailableCountNil

`func (o *AllegroPage) SetAvailableCountNil(b bool)`

 SetAvailableCountNil sets the value for AvailableCount to be an explicit nil

### UnsetAvailableCount
`func (o *AllegroPage) UnsetAvailableCount()`

UnsetAvailableCount ensures that no value is present for AvailableCount, not even an explicit nil
### GetProductsCount

`func (o *AllegroPage) GetProductsCount() int32`

GetProductsCount returns the ProductsCount field if non-nil, zero value otherwise.

### GetProductsCountOk

`func (o *AllegroPage) GetProductsCountOk() (*int32, bool)`

GetProductsCountOk returns a tuple with the ProductsCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductsCount

`func (o *AllegroPage) SetProductsCount(v int32)`

SetProductsCount sets ProductsCount field to given value.


### SetProductsCountNil

`func (o *AllegroPage) SetProductsCountNil(b bool)`

 SetProductsCountNil sets the value for ProductsCount to be an explicit nil

### UnsetProductsCount
`func (o *AllegroPage) UnsetProductsCount()`

UnsetProductsCount ensures that no value is present for ProductsCount, not even an explicit nil
### GetAppliedFiltersCount

`func (o *AllegroPage) GetAppliedFiltersCount() int32`

GetAppliedFiltersCount returns the AppliedFiltersCount field if non-nil, zero value otherwise.

### GetAppliedFiltersCountOk

`func (o *AllegroPage) GetAppliedFiltersCountOk() (*int32, bool)`

GetAppliedFiltersCountOk returns a tuple with the AppliedFiltersCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppliedFiltersCount

`func (o *AllegroPage) SetAppliedFiltersCount(v int32)`

SetAppliedFiltersCount sets AppliedFiltersCount field to given value.


### SetAppliedFiltersCountNil

`func (o *AllegroPage) SetAppliedFiltersCountNil(b bool)`

 SetAppliedFiltersCountNil sets the value for AppliedFiltersCount to be an explicit nil

### UnsetAppliedFiltersCount
`func (o *AllegroPage) UnsetAppliedFiltersCount()`

UnsetAppliedFiltersCount ensures that no value is present for AppliedFiltersCount, not even an explicit nil
### GetProductsListing

`func (o *AllegroPage) GetProductsListing() bool`

GetProductsListing returns the ProductsListing field if non-nil, zero value otherwise.

### GetProductsListingOk

`func (o *AllegroPage) GetProductsListingOk() (*bool, bool)`

GetProductsListingOk returns a tuple with the ProductsListing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductsListing

`func (o *AllegroPage) SetProductsListing(v bool)`

SetProductsListing sets ProductsListing field to given value.


### SetProductsListingNil

`func (o *AllegroPage) SetProductsListingNil(b bool)`

 SetProductsListingNil sets the value for ProductsListing to be an explicit nil

### UnsetProductsListing
`func (o *AllegroPage) UnsetProductsListing()`

UnsetProductsListing ensures that no value is present for ProductsListing, not even an explicit nil
### GetResultSetTooLarge

`func (o *AllegroPage) GetResultSetTooLarge() bool`

GetResultSetTooLarge returns the ResultSetTooLarge field if non-nil, zero value otherwise.

### GetResultSetTooLargeOk

`func (o *AllegroPage) GetResultSetTooLargeOk() (*bool, bool)`

GetResultSetTooLargeOk returns a tuple with the ResultSetTooLarge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResultSetTooLarge

`func (o *AllegroPage) SetResultSetTooLarge(v bool)`

SetResultSetTooLarge sets ResultSetTooLarge field to given value.


### SetResultSetTooLargeNil

`func (o *AllegroPage) SetResultSetTooLargeNil(b bool)`

 SetResultSetTooLargeNil sets the value for ResultSetTooLarge to be an explicit nil

### UnsetResultSetTooLarge
`func (o *AllegroPage) UnsetResultSetTooLarge()`

UnsetResultSetTooLarge ensures that no value is present for ResultSetTooLarge, not even an explicit nil
### GetMarket

`func (o *AllegroPage) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *AllegroPage) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *AllegroPage) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetPage

`func (o *AllegroPage) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *AllegroPage) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *AllegroPage) SetPage(v int32)`

SetPage sets Page field to given value.


### GetTotalResults

`func (o *AllegroPage) GetTotalResults() int32`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *AllegroPage) GetTotalResultsOk() (*int32, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *AllegroPage) SetTotalResults(v int32)`

SetTotalResults sets TotalResults field to given value.


### GetTotalPages

`func (o *AllegroPage) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *AllegroPage) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *AllegroPage) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.


### GetNextPage

`func (o *AllegroPage) GetNextPage() int32`

GetNextPage returns the NextPage field if non-nil, zero value otherwise.

### GetNextPageOk

`func (o *AllegroPage) GetNextPageOk() (*int32, bool)`

GetNextPageOk returns a tuple with the NextPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPage

`func (o *AllegroPage) SetNextPage(v int32)`

SetNextPage sets NextPage field to given value.


### SetNextPageNil

`func (o *AllegroPage) SetNextPageNil(b bool)`

 SetNextPageNil sets the value for NextPage to be an explicit nil

### UnsetNextPage
`func (o *AllegroPage) UnsetNextPage()`

UnsetNextPage ensures that no value is present for NextPage, not even an explicit nil
### GetItems

`func (o *AllegroPage) GetItems() []AllegroItem`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *AllegroPage) GetItemsOk() (*[]AllegroItem, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *AllegroPage) SetItems(v []AllegroItem)`

SetItems sets Items field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


