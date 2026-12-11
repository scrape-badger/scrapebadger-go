# AppliedFilters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Languages** | **string** |  | 
**Stars** | **[]int32** |  | 
**Date** | Pointer to **NullableString** |  | [optional] 
**Sort** | **string** |  | 
**Verified** | **bool** |  | 
**Replies** | **bool** |  | 
**Search** | Pointer to **NullableString** |  | [optional] 
**Topics** | **[]string** |  | 

## Methods

### NewAppliedFilters

`func NewAppliedFilters(languages string, stars []int32, sort string, verified bool, replies bool, topics []string, ) *AppliedFilters`

NewAppliedFilters instantiates a new AppliedFilters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAppliedFiltersWithDefaults

`func NewAppliedFiltersWithDefaults() *AppliedFilters`

NewAppliedFiltersWithDefaults instantiates a new AppliedFilters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLanguages

`func (o *AppliedFilters) GetLanguages() string`

GetLanguages returns the Languages field if non-nil, zero value otherwise.

### GetLanguagesOk

`func (o *AppliedFilters) GetLanguagesOk() (*string, bool)`

GetLanguagesOk returns a tuple with the Languages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguages

`func (o *AppliedFilters) SetLanguages(v string)`

SetLanguages sets Languages field to given value.


### GetStars

`func (o *AppliedFilters) GetStars() []int32`

GetStars returns the Stars field if non-nil, zero value otherwise.

### GetStarsOk

`func (o *AppliedFilters) GetStarsOk() (*[]int32, bool)`

GetStarsOk returns a tuple with the Stars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStars

`func (o *AppliedFilters) SetStars(v []int32)`

SetStars sets Stars field to given value.


### GetDate

`func (o *AppliedFilters) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *AppliedFilters) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *AppliedFilters) SetDate(v string)`

SetDate sets Date field to given value.

### HasDate

`func (o *AppliedFilters) HasDate() bool`

HasDate returns a boolean if a field has been set.

### SetDateNil

`func (o *AppliedFilters) SetDateNil(b bool)`

 SetDateNil sets the value for Date to be an explicit nil

### UnsetDate
`func (o *AppliedFilters) UnsetDate()`

UnsetDate ensures that no value is present for Date, not even an explicit nil
### GetSort

`func (o *AppliedFilters) GetSort() string`

GetSort returns the Sort field if non-nil, zero value otherwise.

### GetSortOk

`func (o *AppliedFilters) GetSortOk() (*string, bool)`

GetSortOk returns a tuple with the Sort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSort

`func (o *AppliedFilters) SetSort(v string)`

SetSort sets Sort field to given value.


### GetVerified

`func (o *AppliedFilters) GetVerified() bool`

GetVerified returns the Verified field if non-nil, zero value otherwise.

### GetVerifiedOk

`func (o *AppliedFilters) GetVerifiedOk() (*bool, bool)`

GetVerifiedOk returns a tuple with the Verified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerified

`func (o *AppliedFilters) SetVerified(v bool)`

SetVerified sets Verified field to given value.


### GetReplies

`func (o *AppliedFilters) GetReplies() bool`

GetReplies returns the Replies field if non-nil, zero value otherwise.

### GetRepliesOk

`func (o *AppliedFilters) GetRepliesOk() (*bool, bool)`

GetRepliesOk returns a tuple with the Replies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplies

`func (o *AppliedFilters) SetReplies(v bool)`

SetReplies sets Replies field to given value.


### GetSearch

`func (o *AppliedFilters) GetSearch() string`

GetSearch returns the Search field if non-nil, zero value otherwise.

### GetSearchOk

`func (o *AppliedFilters) GetSearchOk() (*string, bool)`

GetSearchOk returns a tuple with the Search field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearch

`func (o *AppliedFilters) SetSearch(v string)`

SetSearch sets Search field to given value.

### HasSearch

`func (o *AppliedFilters) HasSearch() bool`

HasSearch returns a boolean if a field has been set.

### SetSearchNil

`func (o *AppliedFilters) SetSearchNil(b bool)`

 SetSearchNil sets the value for Search to be an explicit nil

### UnsetSearch
`func (o *AppliedFilters) UnsetSearch()`

UnsetSearch ensures that no value is present for Search, not even an explicit nil
### GetTopics

`func (o *AppliedFilters) GetTopics() []string`

GetTopics returns the Topics field if non-nil, zero value otherwise.

### GetTopicsOk

`func (o *AppliedFilters) GetTopicsOk() (*[]string, bool)`

GetTopicsOk returns a tuple with the Topics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopics

`func (o *AppliedFilters) SetTopics(v []string)`

SetTopics sets Topics field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


