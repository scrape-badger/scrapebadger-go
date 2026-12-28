# Product

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** |  | 
**Name** | **string** |  | 
**ProductCode** | Pointer to **interface{}** |  | [optional] 
**BrandName** | Pointer to **NullableString** |  | [optional] 
**BrandId** | Pointer to **NullableInt64** |  | [optional] 
**Colour** | Pointer to **NullableString** |  | [optional] 
**ColourWayId** | Pointer to **NullableInt64** |  | [optional] 
**Price** | Pointer to [**NullablePrice**](Price.md) |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**ImageUrl** | Pointer to **NullableString** |  | [optional] 
**AdditionalImageUrls** | Pointer to **[]string** |  | [optional] 
**Images** | Pointer to **[]map[string]interface{}** |  | [optional] 
**Variants** | Pointer to [**[]Variant**](Variant.md) |  | [optional] 
**IsSellingFast** | Pointer to **NullableBool** |  | [optional] 
**IsRestockingSoon** | Pointer to **NullableBool** |  | [optional] 
**IsInStock** | Pointer to **NullableBool** |  | [optional] 
**Gender** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **map[string]interface{}** |  | [optional] 
**Ratings** | Pointer to **map[string]interface{}** |  | [optional] 
**Breadcrumbs** | Pointer to **[]map[string]interface{}** |  | [optional] 

## Methods

### NewProduct

`func NewProduct(id int64, name string, ) *Product`

NewProduct instantiates a new Product object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProductWithDefaults

`func NewProductWithDefaults() *Product`

NewProductWithDefaults instantiates a new Product object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Product) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Product) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Product) SetId(v int64)`

SetId sets Id field to given value.


### GetName

`func (o *Product) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Product) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Product) SetName(v string)`

SetName sets Name field to given value.


### GetProductCode

`func (o *Product) GetProductCode() interface{}`

GetProductCode returns the ProductCode field if non-nil, zero value otherwise.

### GetProductCodeOk

`func (o *Product) GetProductCodeOk() (*interface{}, bool)`

GetProductCodeOk returns a tuple with the ProductCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductCode

`func (o *Product) SetProductCode(v interface{})`

SetProductCode sets ProductCode field to given value.

### HasProductCode

`func (o *Product) HasProductCode() bool`

HasProductCode returns a boolean if a field has been set.

### SetProductCodeNil

`func (o *Product) SetProductCodeNil(b bool)`

 SetProductCodeNil sets the value for ProductCode to be an explicit nil

### UnsetProductCode
`func (o *Product) UnsetProductCode()`

UnsetProductCode ensures that no value is present for ProductCode, not even an explicit nil
### GetBrandName

`func (o *Product) GetBrandName() string`

GetBrandName returns the BrandName field if non-nil, zero value otherwise.

### GetBrandNameOk

`func (o *Product) GetBrandNameOk() (*string, bool)`

GetBrandNameOk returns a tuple with the BrandName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandName

`func (o *Product) SetBrandName(v string)`

SetBrandName sets BrandName field to given value.

### HasBrandName

`func (o *Product) HasBrandName() bool`

HasBrandName returns a boolean if a field has been set.

### SetBrandNameNil

`func (o *Product) SetBrandNameNil(b bool)`

 SetBrandNameNil sets the value for BrandName to be an explicit nil

### UnsetBrandName
`func (o *Product) UnsetBrandName()`

UnsetBrandName ensures that no value is present for BrandName, not even an explicit nil
### GetBrandId

`func (o *Product) GetBrandId() int64`

GetBrandId returns the BrandId field if non-nil, zero value otherwise.

### GetBrandIdOk

`func (o *Product) GetBrandIdOk() (*int64, bool)`

GetBrandIdOk returns a tuple with the BrandId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandId

`func (o *Product) SetBrandId(v int64)`

SetBrandId sets BrandId field to given value.

### HasBrandId

`func (o *Product) HasBrandId() bool`

HasBrandId returns a boolean if a field has been set.

### SetBrandIdNil

`func (o *Product) SetBrandIdNil(b bool)`

 SetBrandIdNil sets the value for BrandId to be an explicit nil

### UnsetBrandId
`func (o *Product) UnsetBrandId()`

UnsetBrandId ensures that no value is present for BrandId, not even an explicit nil
### GetColour

`func (o *Product) GetColour() string`

GetColour returns the Colour field if non-nil, zero value otherwise.

### GetColourOk

`func (o *Product) GetColourOk() (*string, bool)`

GetColourOk returns a tuple with the Colour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColour

`func (o *Product) SetColour(v string)`

SetColour sets Colour field to given value.

### HasColour

`func (o *Product) HasColour() bool`

HasColour returns a boolean if a field has been set.

### SetColourNil

`func (o *Product) SetColourNil(b bool)`

 SetColourNil sets the value for Colour to be an explicit nil

### UnsetColour
`func (o *Product) UnsetColour()`

UnsetColour ensures that no value is present for Colour, not even an explicit nil
### GetColourWayId

`func (o *Product) GetColourWayId() int64`

GetColourWayId returns the ColourWayId field if non-nil, zero value otherwise.

### GetColourWayIdOk

`func (o *Product) GetColourWayIdOk() (*int64, bool)`

GetColourWayIdOk returns a tuple with the ColourWayId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColourWayId

`func (o *Product) SetColourWayId(v int64)`

SetColourWayId sets ColourWayId field to given value.

### HasColourWayId

`func (o *Product) HasColourWayId() bool`

HasColourWayId returns a boolean if a field has been set.

### SetColourWayIdNil

`func (o *Product) SetColourWayIdNil(b bool)`

 SetColourWayIdNil sets the value for ColourWayId to be an explicit nil

### UnsetColourWayId
`func (o *Product) UnsetColourWayId()`

UnsetColourWayId ensures that no value is present for ColourWayId, not even an explicit nil
### GetPrice

`func (o *Product) GetPrice() Price`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *Product) GetPriceOk() (*Price, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *Product) SetPrice(v Price)`

SetPrice sets Price field to given value.

### HasPrice

`func (o *Product) HasPrice() bool`

HasPrice returns a boolean if a field has been set.

### SetPriceNil

`func (o *Product) SetPriceNil(b bool)`

 SetPriceNil sets the value for Price to be an explicit nil

### UnsetPrice
`func (o *Product) UnsetPrice()`

UnsetPrice ensures that no value is present for Price, not even an explicit nil
### GetUrl

`func (o *Product) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *Product) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *Product) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *Product) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *Product) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *Product) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetImageUrl

`func (o *Product) GetImageUrl() string`

GetImageUrl returns the ImageUrl field if non-nil, zero value otherwise.

### GetImageUrlOk

`func (o *Product) GetImageUrlOk() (*string, bool)`

GetImageUrlOk returns a tuple with the ImageUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageUrl

`func (o *Product) SetImageUrl(v string)`

SetImageUrl sets ImageUrl field to given value.

### HasImageUrl

`func (o *Product) HasImageUrl() bool`

HasImageUrl returns a boolean if a field has been set.

### SetImageUrlNil

`func (o *Product) SetImageUrlNil(b bool)`

 SetImageUrlNil sets the value for ImageUrl to be an explicit nil

### UnsetImageUrl
`func (o *Product) UnsetImageUrl()`

UnsetImageUrl ensures that no value is present for ImageUrl, not even an explicit nil
### GetAdditionalImageUrls

`func (o *Product) GetAdditionalImageUrls() []string`

GetAdditionalImageUrls returns the AdditionalImageUrls field if non-nil, zero value otherwise.

### GetAdditionalImageUrlsOk

`func (o *Product) GetAdditionalImageUrlsOk() (*[]string, bool)`

GetAdditionalImageUrlsOk returns a tuple with the AdditionalImageUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalImageUrls

`func (o *Product) SetAdditionalImageUrls(v []string)`

SetAdditionalImageUrls sets AdditionalImageUrls field to given value.

### HasAdditionalImageUrls

`func (o *Product) HasAdditionalImageUrls() bool`

HasAdditionalImageUrls returns a boolean if a field has been set.

### GetImages

`func (o *Product) GetImages() []map[string]interface{}`

GetImages returns the Images field if non-nil, zero value otherwise.

### GetImagesOk

`func (o *Product) GetImagesOk() (*[]map[string]interface{}, bool)`

GetImagesOk returns a tuple with the Images field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImages

`func (o *Product) SetImages(v []map[string]interface{})`

SetImages sets Images field to given value.

### HasImages

`func (o *Product) HasImages() bool`

HasImages returns a boolean if a field has been set.

### GetVariants

`func (o *Product) GetVariants() []Variant`

GetVariants returns the Variants field if non-nil, zero value otherwise.

### GetVariantsOk

`func (o *Product) GetVariantsOk() (*[]Variant, bool)`

GetVariantsOk returns a tuple with the Variants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariants

`func (o *Product) SetVariants(v []Variant)`

SetVariants sets Variants field to given value.

### HasVariants

`func (o *Product) HasVariants() bool`

HasVariants returns a boolean if a field has been set.

### GetIsSellingFast

`func (o *Product) GetIsSellingFast() bool`

GetIsSellingFast returns the IsSellingFast field if non-nil, zero value otherwise.

### GetIsSellingFastOk

`func (o *Product) GetIsSellingFastOk() (*bool, bool)`

GetIsSellingFastOk returns a tuple with the IsSellingFast field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSellingFast

`func (o *Product) SetIsSellingFast(v bool)`

SetIsSellingFast sets IsSellingFast field to given value.

### HasIsSellingFast

`func (o *Product) HasIsSellingFast() bool`

HasIsSellingFast returns a boolean if a field has been set.

### SetIsSellingFastNil

`func (o *Product) SetIsSellingFastNil(b bool)`

 SetIsSellingFastNil sets the value for IsSellingFast to be an explicit nil

### UnsetIsSellingFast
`func (o *Product) UnsetIsSellingFast()`

UnsetIsSellingFast ensures that no value is present for IsSellingFast, not even an explicit nil
### GetIsRestockingSoon

`func (o *Product) GetIsRestockingSoon() bool`

GetIsRestockingSoon returns the IsRestockingSoon field if non-nil, zero value otherwise.

### GetIsRestockingSoonOk

`func (o *Product) GetIsRestockingSoonOk() (*bool, bool)`

GetIsRestockingSoonOk returns a tuple with the IsRestockingSoon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRestockingSoon

`func (o *Product) SetIsRestockingSoon(v bool)`

SetIsRestockingSoon sets IsRestockingSoon field to given value.

### HasIsRestockingSoon

`func (o *Product) HasIsRestockingSoon() bool`

HasIsRestockingSoon returns a boolean if a field has been set.

### SetIsRestockingSoonNil

`func (o *Product) SetIsRestockingSoonNil(b bool)`

 SetIsRestockingSoonNil sets the value for IsRestockingSoon to be an explicit nil

### UnsetIsRestockingSoon
`func (o *Product) UnsetIsRestockingSoon()`

UnsetIsRestockingSoon ensures that no value is present for IsRestockingSoon, not even an explicit nil
### GetIsInStock

`func (o *Product) GetIsInStock() bool`

GetIsInStock returns the IsInStock field if non-nil, zero value otherwise.

### GetIsInStockOk

`func (o *Product) GetIsInStockOk() (*bool, bool)`

GetIsInStockOk returns a tuple with the IsInStock field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsInStock

`func (o *Product) SetIsInStock(v bool)`

SetIsInStock sets IsInStock field to given value.

### HasIsInStock

`func (o *Product) HasIsInStock() bool`

HasIsInStock returns a boolean if a field has been set.

### SetIsInStockNil

`func (o *Product) SetIsInStockNil(b bool)`

 SetIsInStockNil sets the value for IsInStock to be an explicit nil

### UnsetIsInStock
`func (o *Product) UnsetIsInStock()`

UnsetIsInStock ensures that no value is present for IsInStock, not even an explicit nil
### GetGender

`func (o *Product) GetGender() string`

GetGender returns the Gender field if non-nil, zero value otherwise.

### GetGenderOk

`func (o *Product) GetGenderOk() (*string, bool)`

GetGenderOk returns a tuple with the Gender field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGender

`func (o *Product) SetGender(v string)`

SetGender sets Gender field to given value.

### HasGender

`func (o *Product) HasGender() bool`

HasGender returns a boolean if a field has been set.

### SetGenderNil

`func (o *Product) SetGenderNil(b bool)`

 SetGenderNil sets the value for Gender to be an explicit nil

### UnsetGender
`func (o *Product) UnsetGender()`

UnsetGender ensures that no value is present for Gender, not even an explicit nil
### GetDescription

`func (o *Product) GetDescription() map[string]interface{}`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *Product) GetDescriptionOk() (*map[string]interface{}, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *Product) SetDescription(v map[string]interface{})`

SetDescription sets Description field to given value.

### HasDescription

`func (o *Product) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *Product) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *Product) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetRatings

`func (o *Product) GetRatings() map[string]interface{}`

GetRatings returns the Ratings field if non-nil, zero value otherwise.

### GetRatingsOk

`func (o *Product) GetRatingsOk() (*map[string]interface{}, bool)`

GetRatingsOk returns a tuple with the Ratings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatings

`func (o *Product) SetRatings(v map[string]interface{})`

SetRatings sets Ratings field to given value.

### HasRatings

`func (o *Product) HasRatings() bool`

HasRatings returns a boolean if a field has been set.

### SetRatingsNil

`func (o *Product) SetRatingsNil(b bool)`

 SetRatingsNil sets the value for Ratings to be an explicit nil

### UnsetRatings
`func (o *Product) UnsetRatings()`

UnsetRatings ensures that no value is present for Ratings, not even an explicit nil
### GetBreadcrumbs

`func (o *Product) GetBreadcrumbs() []map[string]interface{}`

GetBreadcrumbs returns the Breadcrumbs field if non-nil, zero value otherwise.

### GetBreadcrumbsOk

`func (o *Product) GetBreadcrumbsOk() (*[]map[string]interface{}, bool)`

GetBreadcrumbsOk returns a tuple with the Breadcrumbs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumbs

`func (o *Product) SetBreadcrumbs(v []map[string]interface{})`

SetBreadcrumbs sets Breadcrumbs field to given value.

### HasBreadcrumbs

`func (o *Product) HasBreadcrumbs() bool`

HasBreadcrumbs returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


