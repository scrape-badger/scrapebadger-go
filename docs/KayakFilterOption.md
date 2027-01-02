# KayakFilterOption

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Count** | **int64** |  | 
**Price** | **NullableFloat64** |  | 

## Methods

### NewKayakFilterOption

`func NewKayakFilterOption(id string, name string, count int64, price NullableFloat64, ) *KayakFilterOption`

NewKayakFilterOption instantiates a new KayakFilterOption object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakFilterOptionWithDefaults

`func NewKayakFilterOptionWithDefaults() *KayakFilterOption`

NewKayakFilterOptionWithDefaults instantiates a new KayakFilterOption object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *KayakFilterOption) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *KayakFilterOption) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *KayakFilterOption) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *KayakFilterOption) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *KayakFilterOption) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *KayakFilterOption) SetName(v string)`

SetName sets Name field to given value.


### GetCount

`func (o *KayakFilterOption) GetCount() int64`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *KayakFilterOption) GetCountOk() (*int64, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *KayakFilterOption) SetCount(v int64)`

SetCount sets Count field to given value.


### GetPrice

`func (o *KayakFilterOption) GetPrice() float64`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *KayakFilterOption) GetPriceOk() (*float64, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *KayakFilterOption) SetPrice(v float64)`

SetPrice sets Price field to given value.


### SetPriceNil

`func (o *KayakFilterOption) SetPriceNil(b bool)`

 SetPriceNil sets the value for Price to be an explicit nil

### UnsetPrice
`func (o *KayakFilterOption) UnsetPrice()`

UnsetPrice ensures that no value is present for Price, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


