# KayakPhoto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | The same page on Kayak. | 
**Category** | **NullableString** |  | 
**Attribution** | **NullableString** |  | 

## Methods

### NewKayakPhoto

`func NewKayakPhoto(url string, category NullableString, attribution NullableString, ) *KayakPhoto`

NewKayakPhoto instantiates a new KayakPhoto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakPhotoWithDefaults

`func NewKayakPhotoWithDefaults() *KayakPhoto`

NewKayakPhotoWithDefaults instantiates a new KayakPhoto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *KayakPhoto) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *KayakPhoto) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *KayakPhoto) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetCategory

`func (o *KayakPhoto) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *KayakPhoto) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *KayakPhoto) SetCategory(v string)`

SetCategory sets Category field to given value.


### SetCategoryNil

`func (o *KayakPhoto) SetCategoryNil(b bool)`

 SetCategoryNil sets the value for Category to be an explicit nil

### UnsetCategory
`func (o *KayakPhoto) UnsetCategory()`

UnsetCategory ensures that no value is present for Category, not even an explicit nil
### GetAttribution

`func (o *KayakPhoto) GetAttribution() string`

GetAttribution returns the Attribution field if non-nil, zero value otherwise.

### GetAttributionOk

`func (o *KayakPhoto) GetAttributionOk() (*string, bool)`

GetAttributionOk returns a tuple with the Attribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribution

`func (o *KayakPhoto) SetAttribution(v string)`

SetAttribution sets Attribution field to given value.


### SetAttributionNil

`func (o *KayakPhoto) SetAttributionNil(b bool)`

 SetAttributionNil sets the value for Attribution to be an explicit nil

### UnsetAttribution
`func (o *KayakPhoto) UnsetAttribution()`

UnsetAttribution ensures that no value is present for Attribution, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


