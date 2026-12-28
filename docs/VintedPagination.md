# VintedPagination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CurrentPage** | **int64** |  | 
**TotalPages** | **int64** |  | 
**TotalEntries** | **int64** |  | 
**PerPage** | **int64** |  | 
**Time** | Pointer to **NullableInt64** |  | [optional] 

## Methods

### NewVintedPagination

`func NewVintedPagination(currentPage int64, totalPages int64, totalEntries int64, perPage int64, ) *VintedPagination`

NewVintedPagination instantiates a new VintedPagination object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewVintedPaginationWithDefaults

`func NewVintedPaginationWithDefaults() *VintedPagination`

NewVintedPaginationWithDefaults instantiates a new VintedPagination object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCurrentPage

`func (o *VintedPagination) GetCurrentPage() int64`

GetCurrentPage returns the CurrentPage field if non-nil, zero value otherwise.

### GetCurrentPageOk

`func (o *VintedPagination) GetCurrentPageOk() (*int64, bool)`

GetCurrentPageOk returns a tuple with the CurrentPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPage

`func (o *VintedPagination) SetCurrentPage(v int64)`

SetCurrentPage sets CurrentPage field to given value.


### GetTotalPages

`func (o *VintedPagination) GetTotalPages() int64`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *VintedPagination) GetTotalPagesOk() (*int64, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *VintedPagination) SetTotalPages(v int64)`

SetTotalPages sets TotalPages field to given value.


### GetTotalEntries

`func (o *VintedPagination) GetTotalEntries() int64`

GetTotalEntries returns the TotalEntries field if non-nil, zero value otherwise.

### GetTotalEntriesOk

`func (o *VintedPagination) GetTotalEntriesOk() (*int64, bool)`

GetTotalEntriesOk returns a tuple with the TotalEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalEntries

`func (o *VintedPagination) SetTotalEntries(v int64)`

SetTotalEntries sets TotalEntries field to given value.


### GetPerPage

`func (o *VintedPagination) GetPerPage() int64`

GetPerPage returns the PerPage field if non-nil, zero value otherwise.

### GetPerPageOk

`func (o *VintedPagination) GetPerPageOk() (*int64, bool)`

GetPerPageOk returns a tuple with the PerPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPerPage

`func (o *VintedPagination) SetPerPage(v int64)`

SetPerPage sets PerPage field to given value.


### GetTime

`func (o *VintedPagination) GetTime() int64`

GetTime returns the Time field if non-nil, zero value otherwise.

### GetTimeOk

`func (o *VintedPagination) GetTimeOk() (*int64, bool)`

GetTimeOk returns a tuple with the Time field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTime

`func (o *VintedPagination) SetTime(v int64)`

SetTime sets Time field to given value.

### HasTime

`func (o *VintedPagination) HasTime() bool`

HasTime returns a boolean if a field has been set.

### SetTimeNil

`func (o *VintedPagination) SetTimeNil(b bool)`

 SetTimeNil sets the value for Time to be an explicit nil

### UnsetTime
`func (o *VintedPagination) UnsetTime()`

UnsetTime ensures that no value is present for Time, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


