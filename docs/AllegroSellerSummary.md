# AllegroSellerSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Market** | **string** |  | 
**SellerId** | **string** |  | 
**Login** | **string** |  | 
**Company** | **NullableBool** |  | 
**SuperSeller** | **NullableBool** |  | 
**Recommended** | **int32** |  | 
**NotRecommended** | **int32** |  | 
**UniqueRecommended** | **int32** |  | 
**UniqueNotRecommended** | **int32** |  | 
**RecommendedPercent** | **NullableFloat32** |  | 
**Received** | **int32** |  | 
**Removed** | **int32** |  | 
**RemovedByAdmin** | **NullableInt32** |  | 
**RemovedByBuyer** | **NullableInt32** |  | 
**RemovedAfterCompensation** | **NullableInt32** |  | 
**Excluded** | **int32** |  | 
**CreatedAt** | **NullableString** |  | 
**CreatedUtc** | **NullableFloat32** |  | 

## Methods

### NewAllegroSellerSummary

`func NewAllegroSellerSummary(market string, sellerId string, login string, company NullableBool, superSeller NullableBool, recommended int32, notRecommended int32, uniqueRecommended int32, uniqueNotRecommended int32, recommendedPercent NullableFloat32, received int32, removed int32, removedByAdmin NullableInt32, removedByBuyer NullableInt32, removedAfterCompensation NullableInt32, excluded int32, createdAt NullableString, createdUtc NullableFloat32, ) *AllegroSellerSummary`

NewAllegroSellerSummary instantiates a new AllegroSellerSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroSellerSummaryWithDefaults

`func NewAllegroSellerSummaryWithDefaults() *AllegroSellerSummary`

NewAllegroSellerSummaryWithDefaults instantiates a new AllegroSellerSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMarket

`func (o *AllegroSellerSummary) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *AllegroSellerSummary) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *AllegroSellerSummary) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetSellerId

`func (o *AllegroSellerSummary) GetSellerId() string`

GetSellerId returns the SellerId field if non-nil, zero value otherwise.

### GetSellerIdOk

`func (o *AllegroSellerSummary) GetSellerIdOk() (*string, bool)`

GetSellerIdOk returns a tuple with the SellerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerId

`func (o *AllegroSellerSummary) SetSellerId(v string)`

SetSellerId sets SellerId field to given value.


### GetLogin

`func (o *AllegroSellerSummary) GetLogin() string`

GetLogin returns the Login field if non-nil, zero value otherwise.

### GetLoginOk

`func (o *AllegroSellerSummary) GetLoginOk() (*string, bool)`

GetLoginOk returns a tuple with the Login field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogin

`func (o *AllegroSellerSummary) SetLogin(v string)`

SetLogin sets Login field to given value.


### GetCompany

`func (o *AllegroSellerSummary) GetCompany() bool`

GetCompany returns the Company field if non-nil, zero value otherwise.

### GetCompanyOk

`func (o *AllegroSellerSummary) GetCompanyOk() (*bool, bool)`

GetCompanyOk returns a tuple with the Company field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompany

`func (o *AllegroSellerSummary) SetCompany(v bool)`

SetCompany sets Company field to given value.


### SetCompanyNil

`func (o *AllegroSellerSummary) SetCompanyNil(b bool)`

 SetCompanyNil sets the value for Company to be an explicit nil

### UnsetCompany
`func (o *AllegroSellerSummary) UnsetCompany()`

UnsetCompany ensures that no value is present for Company, not even an explicit nil
### GetSuperSeller

`func (o *AllegroSellerSummary) GetSuperSeller() bool`

GetSuperSeller returns the SuperSeller field if non-nil, zero value otherwise.

### GetSuperSellerOk

`func (o *AllegroSellerSummary) GetSuperSellerOk() (*bool, bool)`

GetSuperSellerOk returns a tuple with the SuperSeller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuperSeller

`func (o *AllegroSellerSummary) SetSuperSeller(v bool)`

SetSuperSeller sets SuperSeller field to given value.


### SetSuperSellerNil

`func (o *AllegroSellerSummary) SetSuperSellerNil(b bool)`

 SetSuperSellerNil sets the value for SuperSeller to be an explicit nil

### UnsetSuperSeller
`func (o *AllegroSellerSummary) UnsetSuperSeller()`

UnsetSuperSeller ensures that no value is present for SuperSeller, not even an explicit nil
### GetRecommended

`func (o *AllegroSellerSummary) GetRecommended() int32`

GetRecommended returns the Recommended field if non-nil, zero value otherwise.

### GetRecommendedOk

`func (o *AllegroSellerSummary) GetRecommendedOk() (*int32, bool)`

GetRecommendedOk returns a tuple with the Recommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommended

`func (o *AllegroSellerSummary) SetRecommended(v int32)`

SetRecommended sets Recommended field to given value.


### GetNotRecommended

`func (o *AllegroSellerSummary) GetNotRecommended() int32`

GetNotRecommended returns the NotRecommended field if non-nil, zero value otherwise.

### GetNotRecommendedOk

`func (o *AllegroSellerSummary) GetNotRecommendedOk() (*int32, bool)`

GetNotRecommendedOk returns a tuple with the NotRecommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotRecommended

`func (o *AllegroSellerSummary) SetNotRecommended(v int32)`

SetNotRecommended sets NotRecommended field to given value.


### GetUniqueRecommended

`func (o *AllegroSellerSummary) GetUniqueRecommended() int32`

GetUniqueRecommended returns the UniqueRecommended field if non-nil, zero value otherwise.

### GetUniqueRecommendedOk

`func (o *AllegroSellerSummary) GetUniqueRecommendedOk() (*int32, bool)`

GetUniqueRecommendedOk returns a tuple with the UniqueRecommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUniqueRecommended

`func (o *AllegroSellerSummary) SetUniqueRecommended(v int32)`

SetUniqueRecommended sets UniqueRecommended field to given value.


### GetUniqueNotRecommended

`func (o *AllegroSellerSummary) GetUniqueNotRecommended() int32`

GetUniqueNotRecommended returns the UniqueNotRecommended field if non-nil, zero value otherwise.

### GetUniqueNotRecommendedOk

`func (o *AllegroSellerSummary) GetUniqueNotRecommendedOk() (*int32, bool)`

GetUniqueNotRecommendedOk returns a tuple with the UniqueNotRecommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUniqueNotRecommended

`func (o *AllegroSellerSummary) SetUniqueNotRecommended(v int32)`

SetUniqueNotRecommended sets UniqueNotRecommended field to given value.


### GetRecommendedPercent

`func (o *AllegroSellerSummary) GetRecommendedPercent() float32`

GetRecommendedPercent returns the RecommendedPercent field if non-nil, zero value otherwise.

### GetRecommendedPercentOk

`func (o *AllegroSellerSummary) GetRecommendedPercentOk() (*float32, bool)`

GetRecommendedPercentOk returns a tuple with the RecommendedPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommendedPercent

`func (o *AllegroSellerSummary) SetRecommendedPercent(v float32)`

SetRecommendedPercent sets RecommendedPercent field to given value.


### SetRecommendedPercentNil

`func (o *AllegroSellerSummary) SetRecommendedPercentNil(b bool)`

 SetRecommendedPercentNil sets the value for RecommendedPercent to be an explicit nil

### UnsetRecommendedPercent
`func (o *AllegroSellerSummary) UnsetRecommendedPercent()`

UnsetRecommendedPercent ensures that no value is present for RecommendedPercent, not even an explicit nil
### GetReceived

`func (o *AllegroSellerSummary) GetReceived() int32`

GetReceived returns the Received field if non-nil, zero value otherwise.

### GetReceivedOk

`func (o *AllegroSellerSummary) GetReceivedOk() (*int32, bool)`

GetReceivedOk returns a tuple with the Received field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReceived

`func (o *AllegroSellerSummary) SetReceived(v int32)`

SetReceived sets Received field to given value.


### GetRemoved

`func (o *AllegroSellerSummary) GetRemoved() int32`

GetRemoved returns the Removed field if non-nil, zero value otherwise.

### GetRemovedOk

`func (o *AllegroSellerSummary) GetRemovedOk() (*int32, bool)`

GetRemovedOk returns a tuple with the Removed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemoved

`func (o *AllegroSellerSummary) SetRemoved(v int32)`

SetRemoved sets Removed field to given value.


### GetRemovedByAdmin

`func (o *AllegroSellerSummary) GetRemovedByAdmin() int32`

GetRemovedByAdmin returns the RemovedByAdmin field if non-nil, zero value otherwise.

### GetRemovedByAdminOk

`func (o *AllegroSellerSummary) GetRemovedByAdminOk() (*int32, bool)`

GetRemovedByAdminOk returns a tuple with the RemovedByAdmin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemovedByAdmin

`func (o *AllegroSellerSummary) SetRemovedByAdmin(v int32)`

SetRemovedByAdmin sets RemovedByAdmin field to given value.


### SetRemovedByAdminNil

`func (o *AllegroSellerSummary) SetRemovedByAdminNil(b bool)`

 SetRemovedByAdminNil sets the value for RemovedByAdmin to be an explicit nil

### UnsetRemovedByAdmin
`func (o *AllegroSellerSummary) UnsetRemovedByAdmin()`

UnsetRemovedByAdmin ensures that no value is present for RemovedByAdmin, not even an explicit nil
### GetRemovedByBuyer

`func (o *AllegroSellerSummary) GetRemovedByBuyer() int32`

GetRemovedByBuyer returns the RemovedByBuyer field if non-nil, zero value otherwise.

### GetRemovedByBuyerOk

`func (o *AllegroSellerSummary) GetRemovedByBuyerOk() (*int32, bool)`

GetRemovedByBuyerOk returns a tuple with the RemovedByBuyer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemovedByBuyer

`func (o *AllegroSellerSummary) SetRemovedByBuyer(v int32)`

SetRemovedByBuyer sets RemovedByBuyer field to given value.


### SetRemovedByBuyerNil

`func (o *AllegroSellerSummary) SetRemovedByBuyerNil(b bool)`

 SetRemovedByBuyerNil sets the value for RemovedByBuyer to be an explicit nil

### UnsetRemovedByBuyer
`func (o *AllegroSellerSummary) UnsetRemovedByBuyer()`

UnsetRemovedByBuyer ensures that no value is present for RemovedByBuyer, not even an explicit nil
### GetRemovedAfterCompensation

`func (o *AllegroSellerSummary) GetRemovedAfterCompensation() int32`

GetRemovedAfterCompensation returns the RemovedAfterCompensation field if non-nil, zero value otherwise.

### GetRemovedAfterCompensationOk

`func (o *AllegroSellerSummary) GetRemovedAfterCompensationOk() (*int32, bool)`

GetRemovedAfterCompensationOk returns a tuple with the RemovedAfterCompensation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemovedAfterCompensation

`func (o *AllegroSellerSummary) SetRemovedAfterCompensation(v int32)`

SetRemovedAfterCompensation sets RemovedAfterCompensation field to given value.


### SetRemovedAfterCompensationNil

`func (o *AllegroSellerSummary) SetRemovedAfterCompensationNil(b bool)`

 SetRemovedAfterCompensationNil sets the value for RemovedAfterCompensation to be an explicit nil

### UnsetRemovedAfterCompensation
`func (o *AllegroSellerSummary) UnsetRemovedAfterCompensation()`

UnsetRemovedAfterCompensation ensures that no value is present for RemovedAfterCompensation, not even an explicit nil
### GetExcluded

`func (o *AllegroSellerSummary) GetExcluded() int32`

GetExcluded returns the Excluded field if non-nil, zero value otherwise.

### GetExcludedOk

`func (o *AllegroSellerSummary) GetExcludedOk() (*int32, bool)`

GetExcludedOk returns a tuple with the Excluded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcluded

`func (o *AllegroSellerSummary) SetExcluded(v int32)`

SetExcluded sets Excluded field to given value.


### GetCreatedAt

`func (o *AllegroSellerSummary) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AllegroSellerSummary) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AllegroSellerSummary) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### SetCreatedAtNil

`func (o *AllegroSellerSummary) SetCreatedAtNil(b bool)`

 SetCreatedAtNil sets the value for CreatedAt to be an explicit nil

### UnsetCreatedAt
`func (o *AllegroSellerSummary) UnsetCreatedAt()`

UnsetCreatedAt ensures that no value is present for CreatedAt, not even an explicit nil
### GetCreatedUtc

`func (o *AllegroSellerSummary) GetCreatedUtc() float32`

GetCreatedUtc returns the CreatedUtc field if non-nil, zero value otherwise.

### GetCreatedUtcOk

`func (o *AllegroSellerSummary) GetCreatedUtcOk() (*float32, bool)`

GetCreatedUtcOk returns a tuple with the CreatedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedUtc

`func (o *AllegroSellerSummary) SetCreatedUtc(v float32)`

SetCreatedUtc sets CreatedUtc field to given value.


### SetCreatedUtcNil

`func (o *AllegroSellerSummary) SetCreatedUtcNil(b bool)`

 SetCreatedUtcNil sets the value for CreatedUtc to be an explicit nil

### UnsetCreatedUtc
`func (o *AllegroSellerSummary) UnsetCreatedUtc()`

UnsetCreatedUtc ensures that no value is present for CreatedUtc, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


