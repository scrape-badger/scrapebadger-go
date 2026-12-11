# CategoryInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**ParentId** | Pointer to **NullableString** |  | [optional] 
**BusinessCount** | Pointer to **NullableInt32** |  | [optional] 
**Subcategories** | [**[]CategoryLevel**](CategoryLevel.md) |  | 

## Methods

### NewCategoryInfo

`func NewCategoryInfo(id string, name string, subcategories []CategoryLevel, ) *CategoryInfo`

NewCategoryInfo instantiates a new CategoryInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCategoryInfoWithDefaults

`func NewCategoryInfoWithDefaults() *CategoryInfo`

NewCategoryInfoWithDefaults instantiates a new CategoryInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CategoryInfo) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CategoryInfo) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CategoryInfo) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *CategoryInfo) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CategoryInfo) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CategoryInfo) SetName(v string)`

SetName sets Name field to given value.


### GetParentId

`func (o *CategoryInfo) GetParentId() string`

GetParentId returns the ParentId field if non-nil, zero value otherwise.

### GetParentIdOk

`func (o *CategoryInfo) GetParentIdOk() (*string, bool)`

GetParentIdOk returns a tuple with the ParentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentId

`func (o *CategoryInfo) SetParentId(v string)`

SetParentId sets ParentId field to given value.

### HasParentId

`func (o *CategoryInfo) HasParentId() bool`

HasParentId returns a boolean if a field has been set.

### SetParentIdNil

`func (o *CategoryInfo) SetParentIdNil(b bool)`

 SetParentIdNil sets the value for ParentId to be an explicit nil

### UnsetParentId
`func (o *CategoryInfo) UnsetParentId()`

UnsetParentId ensures that no value is present for ParentId, not even an explicit nil
### GetBusinessCount

`func (o *CategoryInfo) GetBusinessCount() int32`

GetBusinessCount returns the BusinessCount field if non-nil, zero value otherwise.

### GetBusinessCountOk

`func (o *CategoryInfo) GetBusinessCountOk() (*int32, bool)`

GetBusinessCountOk returns a tuple with the BusinessCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinessCount

`func (o *CategoryInfo) SetBusinessCount(v int32)`

SetBusinessCount sets BusinessCount field to given value.

### HasBusinessCount

`func (o *CategoryInfo) HasBusinessCount() bool`

HasBusinessCount returns a boolean if a field has been set.

### SetBusinessCountNil

`func (o *CategoryInfo) SetBusinessCountNil(b bool)`

 SetBusinessCountNil sets the value for BusinessCount to be an explicit nil

### UnsetBusinessCount
`func (o *CategoryInfo) UnsetBusinessCount()`

UnsetBusinessCount ensures that no value is present for BusinessCount, not even an explicit nil
### GetSubcategories

`func (o *CategoryInfo) GetSubcategories() []CategoryLevel`

GetSubcategories returns the Subcategories field if non-nil, zero value otherwise.

### GetSubcategoriesOk

`func (o *CategoryInfo) GetSubcategoriesOk() (*[]CategoryLevel, bool)`

GetSubcategoriesOk returns a tuple with the Subcategories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubcategories

`func (o *CategoryInfo) SetSubcategories(v []CategoryLevel)`

SetSubcategories sets Subcategories field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


