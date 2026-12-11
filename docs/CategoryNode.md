# CategoryNode

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Subcategories** | [**[]CategoryLevel**](CategoryLevel.md) |  | 

## Methods

### NewCategoryNode

`func NewCategoryNode(id string, name string, subcategories []CategoryLevel, ) *CategoryNode`

NewCategoryNode instantiates a new CategoryNode object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCategoryNodeWithDefaults

`func NewCategoryNodeWithDefaults() *CategoryNode`

NewCategoryNodeWithDefaults instantiates a new CategoryNode object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CategoryNode) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CategoryNode) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CategoryNode) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *CategoryNode) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CategoryNode) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CategoryNode) SetName(v string)`

SetName sets Name field to given value.


### GetSubcategories

`func (o *CategoryNode) GetSubcategories() []CategoryLevel`

GetSubcategories returns the Subcategories field if non-nil, zero value otherwise.

### GetSubcategoriesOk

`func (o *CategoryNode) GetSubcategoriesOk() (*[]CategoryLevel, bool)`

GetSubcategoriesOk returns a tuple with the Subcategories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubcategories

`func (o *CategoryNode) SetSubcategories(v []CategoryLevel)`

SetSubcategories sets Subcategories field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


