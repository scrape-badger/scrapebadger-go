# KayakBagAllowance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **string** | Included, fee, not_allowed or unknown. | 
**Price** | **NullableFloat64** | The fee for the first bag, null without one. | 

## Methods

### NewKayakBagAllowance

`func NewKayakBagAllowance(status string, price NullableFloat64, ) *KayakBagAllowance`

NewKayakBagAllowance instantiates a new KayakBagAllowance object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakBagAllowanceWithDefaults

`func NewKayakBagAllowanceWithDefaults() *KayakBagAllowance`

NewKayakBagAllowanceWithDefaults instantiates a new KayakBagAllowance object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *KayakBagAllowance) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *KayakBagAllowance) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *KayakBagAllowance) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetPrice

`func (o *KayakBagAllowance) GetPrice() float64`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *KayakBagAllowance) GetPriceOk() (*float64, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *KayakBagAllowance) SetPrice(v float64)`

SetPrice sets Price field to given value.


### SetPriceNil

`func (o *KayakBagAllowance) SetPriceNil(b bool)`

 SetPriceNil sets the value for Price to be an explicit nil

### UnsetPrice
`func (o *KayakBagAllowance) UnsetPrice()`

UnsetPrice ensures that no value is present for Price, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


