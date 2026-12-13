# AllegroItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OfferId** | **string** |  | 
**ProductId** | **string** |  | 
**Title** | **string** |  | 
**Url** | **string** |  | 
**Price** | **string** |  | 
**Currency** | **string** |  | 
**Seller** | **string** |  | 
**SellerId** | **string** |  | 
**SuperSeller** | **NullableBool** |  | 
**Rating** | **NullableFloat32** |  | 
**RatingCount** | **NullableInt32** |  | 
**Parameters** | **map[string][]string** |  | 
**LargeImage** | Pointer to **string** |  | [optional] [default to ""]
**BundleLabel** | Pointer to **string** |  | [optional] [default to ""]
**VariantsLabel** | Pointer to **string** |  | [optional] [default to ""]
**DispatchLabels** | Pointer to **[]string** |  | [optional] 
**SmartLabels** | Pointer to **[]string** |  | [optional] 
**EnergyLabelIcon** | Pointer to **string** |  | [optional] [default to ""]
**PromotionEmphasized** | Pointer to **NullableBool** |  | [optional] 
**ProductName** | **string** |  | 
**RepresentativeOfferId** | **string** |  | 
**ProductUrl** | **string** |  | 
**ProductSlug** | **string** |  | 
**SellerTitle** | **string** |  | 
**SellerBrand** | **string** |  | 
**SellerLogo** | **string** |  | 
**NavigationTree** | **string** |  | 
**UnitPrices** | **[]string** |  | 
**Badges** | **map[string][]string** |  | 
**PopularityTooltip** | **string** |  | 
**Position** | **int32** |  | 
**Images** | **[]string** |  | 
**Company** | **NullableBool** |  | 
**SellerUrl** | **string** |  | 
**PositiveFeedbackPercent** | **NullableFloat32** |  | 
**CategoryId** | **string** |  | 
**CategoryPath** | **[]string** |  | 
**NavigationCategoryId** | **string** |  | 
**FreeDelivery** | **NullableBool** |  | 
**FreeReturn** | **NullableBool** |  | 
**BestPriceGuarantee** | **NullableBool** |  | 
**Featured** | **NullableBool** |  | 
**Image** | **string** |  | 
**Shipping** | **NullableString** |  | 
**PriceWithDelivery** | **NullableString** |  | 
**Delivery** | **string** |  | 
**Popularity** | **string** |  | 
**OfferCount** | **NullableInt32** |  | 
**Sponsored** | **bool** |  | 
**Promoted** | **bool** |  | 

## Methods

### NewAllegroItem

`func NewAllegroItem(offerId string, productId string, title string, url string, price string, currency string, seller string, sellerId string, superSeller NullableBool, rating NullableFloat32, ratingCount NullableInt32, parameters map[string][]string, productName string, representativeOfferId string, productUrl string, productSlug string, sellerTitle string, sellerBrand string, sellerLogo string, navigationTree string, unitPrices []string, badges map[string][]string, popularityTooltip string, position int32, images []string, company NullableBool, sellerUrl string, positiveFeedbackPercent NullableFloat32, categoryId string, categoryPath []string, navigationCategoryId string, freeDelivery NullableBool, freeReturn NullableBool, bestPriceGuarantee NullableBool, featured NullableBool, image string, shipping NullableString, priceWithDelivery NullableString, delivery string, popularity string, offerCount NullableInt32, sponsored bool, promoted bool, ) *AllegroItem`

NewAllegroItem instantiates a new AllegroItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroItemWithDefaults

`func NewAllegroItemWithDefaults() *AllegroItem`

NewAllegroItemWithDefaults instantiates a new AllegroItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOfferId

`func (o *AllegroItem) GetOfferId() string`

GetOfferId returns the OfferId field if non-nil, zero value otherwise.

### GetOfferIdOk

`func (o *AllegroItem) GetOfferIdOk() (*string, bool)`

GetOfferIdOk returns a tuple with the OfferId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfferId

`func (o *AllegroItem) SetOfferId(v string)`

SetOfferId sets OfferId field to given value.


### GetProductId

`func (o *AllegroItem) GetProductId() string`

GetProductId returns the ProductId field if non-nil, zero value otherwise.

### GetProductIdOk

`func (o *AllegroItem) GetProductIdOk() (*string, bool)`

GetProductIdOk returns a tuple with the ProductId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductId

`func (o *AllegroItem) SetProductId(v string)`

SetProductId sets ProductId field to given value.


### GetTitle

`func (o *AllegroItem) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AllegroItem) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AllegroItem) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetUrl

`func (o *AllegroItem) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *AllegroItem) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *AllegroItem) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetPrice

`func (o *AllegroItem) GetPrice() string`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *AllegroItem) GetPriceOk() (*string, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *AllegroItem) SetPrice(v string)`

SetPrice sets Price field to given value.


### GetCurrency

`func (o *AllegroItem) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *AllegroItem) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *AllegroItem) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetSeller

`func (o *AllegroItem) GetSeller() string`

GetSeller returns the Seller field if non-nil, zero value otherwise.

### GetSellerOk

`func (o *AllegroItem) GetSellerOk() (*string, bool)`

GetSellerOk returns a tuple with the Seller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeller

`func (o *AllegroItem) SetSeller(v string)`

SetSeller sets Seller field to given value.


### GetSellerId

`func (o *AllegroItem) GetSellerId() string`

GetSellerId returns the SellerId field if non-nil, zero value otherwise.

### GetSellerIdOk

`func (o *AllegroItem) GetSellerIdOk() (*string, bool)`

GetSellerIdOk returns a tuple with the SellerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerId

`func (o *AllegroItem) SetSellerId(v string)`

SetSellerId sets SellerId field to given value.


### GetSuperSeller

`func (o *AllegroItem) GetSuperSeller() bool`

GetSuperSeller returns the SuperSeller field if non-nil, zero value otherwise.

### GetSuperSellerOk

`func (o *AllegroItem) GetSuperSellerOk() (*bool, bool)`

GetSuperSellerOk returns a tuple with the SuperSeller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuperSeller

`func (o *AllegroItem) SetSuperSeller(v bool)`

SetSuperSeller sets SuperSeller field to given value.


### SetSuperSellerNil

`func (o *AllegroItem) SetSuperSellerNil(b bool)`

 SetSuperSellerNil sets the value for SuperSeller to be an explicit nil

### UnsetSuperSeller
`func (o *AllegroItem) UnsetSuperSeller()`

UnsetSuperSeller ensures that no value is present for SuperSeller, not even an explicit nil
### GetRating

`func (o *AllegroItem) GetRating() float32`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *AllegroItem) GetRatingOk() (*float32, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *AllegroItem) SetRating(v float32)`

SetRating sets Rating field to given value.


### SetRatingNil

`func (o *AllegroItem) SetRatingNil(b bool)`

 SetRatingNil sets the value for Rating to be an explicit nil

### UnsetRating
`func (o *AllegroItem) UnsetRating()`

UnsetRating ensures that no value is present for Rating, not even an explicit nil
### GetRatingCount

`func (o *AllegroItem) GetRatingCount() int32`

GetRatingCount returns the RatingCount field if non-nil, zero value otherwise.

### GetRatingCountOk

`func (o *AllegroItem) GetRatingCountOk() (*int32, bool)`

GetRatingCountOk returns a tuple with the RatingCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatingCount

`func (o *AllegroItem) SetRatingCount(v int32)`

SetRatingCount sets RatingCount field to given value.


### SetRatingCountNil

`func (o *AllegroItem) SetRatingCountNil(b bool)`

 SetRatingCountNil sets the value for RatingCount to be an explicit nil

### UnsetRatingCount
`func (o *AllegroItem) UnsetRatingCount()`

UnsetRatingCount ensures that no value is present for RatingCount, not even an explicit nil
### GetParameters

`func (o *AllegroItem) GetParameters() map[string][]string`

GetParameters returns the Parameters field if non-nil, zero value otherwise.

### GetParametersOk

`func (o *AllegroItem) GetParametersOk() (*map[string][]string, bool)`

GetParametersOk returns a tuple with the Parameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParameters

`func (o *AllegroItem) SetParameters(v map[string][]string)`

SetParameters sets Parameters field to given value.


### GetLargeImage

`func (o *AllegroItem) GetLargeImage() string`

GetLargeImage returns the LargeImage field if non-nil, zero value otherwise.

### GetLargeImageOk

`func (o *AllegroItem) GetLargeImageOk() (*string, bool)`

GetLargeImageOk returns a tuple with the LargeImage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLargeImage

`func (o *AllegroItem) SetLargeImage(v string)`

SetLargeImage sets LargeImage field to given value.

### HasLargeImage

`func (o *AllegroItem) HasLargeImage() bool`

HasLargeImage returns a boolean if a field has been set.

### GetBundleLabel

`func (o *AllegroItem) GetBundleLabel() string`

GetBundleLabel returns the BundleLabel field if non-nil, zero value otherwise.

### GetBundleLabelOk

`func (o *AllegroItem) GetBundleLabelOk() (*string, bool)`

GetBundleLabelOk returns a tuple with the BundleLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBundleLabel

`func (o *AllegroItem) SetBundleLabel(v string)`

SetBundleLabel sets BundleLabel field to given value.

### HasBundleLabel

`func (o *AllegroItem) HasBundleLabel() bool`

HasBundleLabel returns a boolean if a field has been set.

### GetVariantsLabel

`func (o *AllegroItem) GetVariantsLabel() string`

GetVariantsLabel returns the VariantsLabel field if non-nil, zero value otherwise.

### GetVariantsLabelOk

`func (o *AllegroItem) GetVariantsLabelOk() (*string, bool)`

GetVariantsLabelOk returns a tuple with the VariantsLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariantsLabel

`func (o *AllegroItem) SetVariantsLabel(v string)`

SetVariantsLabel sets VariantsLabel field to given value.

### HasVariantsLabel

`func (o *AllegroItem) HasVariantsLabel() bool`

HasVariantsLabel returns a boolean if a field has been set.

### GetDispatchLabels

`func (o *AllegroItem) GetDispatchLabels() []string`

GetDispatchLabels returns the DispatchLabels field if non-nil, zero value otherwise.

### GetDispatchLabelsOk

`func (o *AllegroItem) GetDispatchLabelsOk() (*[]string, bool)`

GetDispatchLabelsOk returns a tuple with the DispatchLabels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDispatchLabels

`func (o *AllegroItem) SetDispatchLabels(v []string)`

SetDispatchLabels sets DispatchLabels field to given value.

### HasDispatchLabels

`func (o *AllegroItem) HasDispatchLabels() bool`

HasDispatchLabels returns a boolean if a field has been set.

### GetSmartLabels

`func (o *AllegroItem) GetSmartLabels() []string`

GetSmartLabels returns the SmartLabels field if non-nil, zero value otherwise.

### GetSmartLabelsOk

`func (o *AllegroItem) GetSmartLabelsOk() (*[]string, bool)`

GetSmartLabelsOk returns a tuple with the SmartLabels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmartLabels

`func (o *AllegroItem) SetSmartLabels(v []string)`

SetSmartLabels sets SmartLabels field to given value.

### HasSmartLabels

`func (o *AllegroItem) HasSmartLabels() bool`

HasSmartLabels returns a boolean if a field has been set.

### GetEnergyLabelIcon

`func (o *AllegroItem) GetEnergyLabelIcon() string`

GetEnergyLabelIcon returns the EnergyLabelIcon field if non-nil, zero value otherwise.

### GetEnergyLabelIconOk

`func (o *AllegroItem) GetEnergyLabelIconOk() (*string, bool)`

GetEnergyLabelIconOk returns a tuple with the EnergyLabelIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnergyLabelIcon

`func (o *AllegroItem) SetEnergyLabelIcon(v string)`

SetEnergyLabelIcon sets EnergyLabelIcon field to given value.

### HasEnergyLabelIcon

`func (o *AllegroItem) HasEnergyLabelIcon() bool`

HasEnergyLabelIcon returns a boolean if a field has been set.

### GetPromotionEmphasized

`func (o *AllegroItem) GetPromotionEmphasized() bool`

GetPromotionEmphasized returns the PromotionEmphasized field if non-nil, zero value otherwise.

### GetPromotionEmphasizedOk

`func (o *AllegroItem) GetPromotionEmphasizedOk() (*bool, bool)`

GetPromotionEmphasizedOk returns a tuple with the PromotionEmphasized field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromotionEmphasized

`func (o *AllegroItem) SetPromotionEmphasized(v bool)`

SetPromotionEmphasized sets PromotionEmphasized field to given value.

### HasPromotionEmphasized

`func (o *AllegroItem) HasPromotionEmphasized() bool`

HasPromotionEmphasized returns a boolean if a field has been set.

### SetPromotionEmphasizedNil

`func (o *AllegroItem) SetPromotionEmphasizedNil(b bool)`

 SetPromotionEmphasizedNil sets the value for PromotionEmphasized to be an explicit nil

### UnsetPromotionEmphasized
`func (o *AllegroItem) UnsetPromotionEmphasized()`

UnsetPromotionEmphasized ensures that no value is present for PromotionEmphasized, not even an explicit nil
### GetProductName

`func (o *AllegroItem) GetProductName() string`

GetProductName returns the ProductName field if non-nil, zero value otherwise.

### GetProductNameOk

`func (o *AllegroItem) GetProductNameOk() (*string, bool)`

GetProductNameOk returns a tuple with the ProductName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductName

`func (o *AllegroItem) SetProductName(v string)`

SetProductName sets ProductName field to given value.


### GetRepresentativeOfferId

`func (o *AllegroItem) GetRepresentativeOfferId() string`

GetRepresentativeOfferId returns the RepresentativeOfferId field if non-nil, zero value otherwise.

### GetRepresentativeOfferIdOk

`func (o *AllegroItem) GetRepresentativeOfferIdOk() (*string, bool)`

GetRepresentativeOfferIdOk returns a tuple with the RepresentativeOfferId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepresentativeOfferId

`func (o *AllegroItem) SetRepresentativeOfferId(v string)`

SetRepresentativeOfferId sets RepresentativeOfferId field to given value.


### GetProductUrl

`func (o *AllegroItem) GetProductUrl() string`

GetProductUrl returns the ProductUrl field if non-nil, zero value otherwise.

### GetProductUrlOk

`func (o *AllegroItem) GetProductUrlOk() (*string, bool)`

GetProductUrlOk returns a tuple with the ProductUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductUrl

`func (o *AllegroItem) SetProductUrl(v string)`

SetProductUrl sets ProductUrl field to given value.


### GetProductSlug

`func (o *AllegroItem) GetProductSlug() string`

GetProductSlug returns the ProductSlug field if non-nil, zero value otherwise.

### GetProductSlugOk

`func (o *AllegroItem) GetProductSlugOk() (*string, bool)`

GetProductSlugOk returns a tuple with the ProductSlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductSlug

`func (o *AllegroItem) SetProductSlug(v string)`

SetProductSlug sets ProductSlug field to given value.


### GetSellerTitle

`func (o *AllegroItem) GetSellerTitle() string`

GetSellerTitle returns the SellerTitle field if non-nil, zero value otherwise.

### GetSellerTitleOk

`func (o *AllegroItem) GetSellerTitleOk() (*string, bool)`

GetSellerTitleOk returns a tuple with the SellerTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerTitle

`func (o *AllegroItem) SetSellerTitle(v string)`

SetSellerTitle sets SellerTitle field to given value.


### GetSellerBrand

`func (o *AllegroItem) GetSellerBrand() string`

GetSellerBrand returns the SellerBrand field if non-nil, zero value otherwise.

### GetSellerBrandOk

`func (o *AllegroItem) GetSellerBrandOk() (*string, bool)`

GetSellerBrandOk returns a tuple with the SellerBrand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerBrand

`func (o *AllegroItem) SetSellerBrand(v string)`

SetSellerBrand sets SellerBrand field to given value.


### GetSellerLogo

`func (o *AllegroItem) GetSellerLogo() string`

GetSellerLogo returns the SellerLogo field if non-nil, zero value otherwise.

### GetSellerLogoOk

`func (o *AllegroItem) GetSellerLogoOk() (*string, bool)`

GetSellerLogoOk returns a tuple with the SellerLogo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerLogo

`func (o *AllegroItem) SetSellerLogo(v string)`

SetSellerLogo sets SellerLogo field to given value.


### GetNavigationTree

`func (o *AllegroItem) GetNavigationTree() string`

GetNavigationTree returns the NavigationTree field if non-nil, zero value otherwise.

### GetNavigationTreeOk

`func (o *AllegroItem) GetNavigationTreeOk() (*string, bool)`

GetNavigationTreeOk returns a tuple with the NavigationTree field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNavigationTree

`func (o *AllegroItem) SetNavigationTree(v string)`

SetNavigationTree sets NavigationTree field to given value.


### GetUnitPrices

`func (o *AllegroItem) GetUnitPrices() []string`

GetUnitPrices returns the UnitPrices field if non-nil, zero value otherwise.

### GetUnitPricesOk

`func (o *AllegroItem) GetUnitPricesOk() (*[]string, bool)`

GetUnitPricesOk returns a tuple with the UnitPrices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnitPrices

`func (o *AllegroItem) SetUnitPrices(v []string)`

SetUnitPrices sets UnitPrices field to given value.


### GetBadges

`func (o *AllegroItem) GetBadges() map[string][]string`

GetBadges returns the Badges field if non-nil, zero value otherwise.

### GetBadgesOk

`func (o *AllegroItem) GetBadgesOk() (*map[string][]string, bool)`

GetBadgesOk returns a tuple with the Badges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBadges

`func (o *AllegroItem) SetBadges(v map[string][]string)`

SetBadges sets Badges field to given value.


### GetPopularityTooltip

`func (o *AllegroItem) GetPopularityTooltip() string`

GetPopularityTooltip returns the PopularityTooltip field if non-nil, zero value otherwise.

### GetPopularityTooltipOk

`func (o *AllegroItem) GetPopularityTooltipOk() (*string, bool)`

GetPopularityTooltipOk returns a tuple with the PopularityTooltip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPopularityTooltip

`func (o *AllegroItem) SetPopularityTooltip(v string)`

SetPopularityTooltip sets PopularityTooltip field to given value.


### GetPosition

`func (o *AllegroItem) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *AllegroItem) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *AllegroItem) SetPosition(v int32)`

SetPosition sets Position field to given value.


### GetImages

`func (o *AllegroItem) GetImages() []string`

GetImages returns the Images field if non-nil, zero value otherwise.

### GetImagesOk

`func (o *AllegroItem) GetImagesOk() (*[]string, bool)`

GetImagesOk returns a tuple with the Images field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImages

`func (o *AllegroItem) SetImages(v []string)`

SetImages sets Images field to given value.


### GetCompany

`func (o *AllegroItem) GetCompany() bool`

GetCompany returns the Company field if non-nil, zero value otherwise.

### GetCompanyOk

`func (o *AllegroItem) GetCompanyOk() (*bool, bool)`

GetCompanyOk returns a tuple with the Company field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompany

`func (o *AllegroItem) SetCompany(v bool)`

SetCompany sets Company field to given value.


### SetCompanyNil

`func (o *AllegroItem) SetCompanyNil(b bool)`

 SetCompanyNil sets the value for Company to be an explicit nil

### UnsetCompany
`func (o *AllegroItem) UnsetCompany()`

UnsetCompany ensures that no value is present for Company, not even an explicit nil
### GetSellerUrl

`func (o *AllegroItem) GetSellerUrl() string`

GetSellerUrl returns the SellerUrl field if non-nil, zero value otherwise.

### GetSellerUrlOk

`func (o *AllegroItem) GetSellerUrlOk() (*string, bool)`

GetSellerUrlOk returns a tuple with the SellerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerUrl

`func (o *AllegroItem) SetSellerUrl(v string)`

SetSellerUrl sets SellerUrl field to given value.


### GetPositiveFeedbackPercent

`func (o *AllegroItem) GetPositiveFeedbackPercent() float32`

GetPositiveFeedbackPercent returns the PositiveFeedbackPercent field if non-nil, zero value otherwise.

### GetPositiveFeedbackPercentOk

`func (o *AllegroItem) GetPositiveFeedbackPercentOk() (*float32, bool)`

GetPositiveFeedbackPercentOk returns a tuple with the PositiveFeedbackPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPositiveFeedbackPercent

`func (o *AllegroItem) SetPositiveFeedbackPercent(v float32)`

SetPositiveFeedbackPercent sets PositiveFeedbackPercent field to given value.


### SetPositiveFeedbackPercentNil

`func (o *AllegroItem) SetPositiveFeedbackPercentNil(b bool)`

 SetPositiveFeedbackPercentNil sets the value for PositiveFeedbackPercent to be an explicit nil

### UnsetPositiveFeedbackPercent
`func (o *AllegroItem) UnsetPositiveFeedbackPercent()`

UnsetPositiveFeedbackPercent ensures that no value is present for PositiveFeedbackPercent, not even an explicit nil
### GetCategoryId

`func (o *AllegroItem) GetCategoryId() string`

GetCategoryId returns the CategoryId field if non-nil, zero value otherwise.

### GetCategoryIdOk

`func (o *AllegroItem) GetCategoryIdOk() (*string, bool)`

GetCategoryIdOk returns a tuple with the CategoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategoryId

`func (o *AllegroItem) SetCategoryId(v string)`

SetCategoryId sets CategoryId field to given value.


### GetCategoryPath

`func (o *AllegroItem) GetCategoryPath() []string`

GetCategoryPath returns the CategoryPath field if non-nil, zero value otherwise.

### GetCategoryPathOk

`func (o *AllegroItem) GetCategoryPathOk() (*[]string, bool)`

GetCategoryPathOk returns a tuple with the CategoryPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategoryPath

`func (o *AllegroItem) SetCategoryPath(v []string)`

SetCategoryPath sets CategoryPath field to given value.


### GetNavigationCategoryId

`func (o *AllegroItem) GetNavigationCategoryId() string`

GetNavigationCategoryId returns the NavigationCategoryId field if non-nil, zero value otherwise.

### GetNavigationCategoryIdOk

`func (o *AllegroItem) GetNavigationCategoryIdOk() (*string, bool)`

GetNavigationCategoryIdOk returns a tuple with the NavigationCategoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNavigationCategoryId

`func (o *AllegroItem) SetNavigationCategoryId(v string)`

SetNavigationCategoryId sets NavigationCategoryId field to given value.


### GetFreeDelivery

`func (o *AllegroItem) GetFreeDelivery() bool`

GetFreeDelivery returns the FreeDelivery field if non-nil, zero value otherwise.

### GetFreeDeliveryOk

`func (o *AllegroItem) GetFreeDeliveryOk() (*bool, bool)`

GetFreeDeliveryOk returns a tuple with the FreeDelivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreeDelivery

`func (o *AllegroItem) SetFreeDelivery(v bool)`

SetFreeDelivery sets FreeDelivery field to given value.


### SetFreeDeliveryNil

`func (o *AllegroItem) SetFreeDeliveryNil(b bool)`

 SetFreeDeliveryNil sets the value for FreeDelivery to be an explicit nil

### UnsetFreeDelivery
`func (o *AllegroItem) UnsetFreeDelivery()`

UnsetFreeDelivery ensures that no value is present for FreeDelivery, not even an explicit nil
### GetFreeReturn

`func (o *AllegroItem) GetFreeReturn() bool`

GetFreeReturn returns the FreeReturn field if non-nil, zero value otherwise.

### GetFreeReturnOk

`func (o *AllegroItem) GetFreeReturnOk() (*bool, bool)`

GetFreeReturnOk returns a tuple with the FreeReturn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreeReturn

`func (o *AllegroItem) SetFreeReturn(v bool)`

SetFreeReturn sets FreeReturn field to given value.


### SetFreeReturnNil

`func (o *AllegroItem) SetFreeReturnNil(b bool)`

 SetFreeReturnNil sets the value for FreeReturn to be an explicit nil

### UnsetFreeReturn
`func (o *AllegroItem) UnsetFreeReturn()`

UnsetFreeReturn ensures that no value is present for FreeReturn, not even an explicit nil
### GetBestPriceGuarantee

`func (o *AllegroItem) GetBestPriceGuarantee() bool`

GetBestPriceGuarantee returns the BestPriceGuarantee field if non-nil, zero value otherwise.

### GetBestPriceGuaranteeOk

`func (o *AllegroItem) GetBestPriceGuaranteeOk() (*bool, bool)`

GetBestPriceGuaranteeOk returns a tuple with the BestPriceGuarantee field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBestPriceGuarantee

`func (o *AllegroItem) SetBestPriceGuarantee(v bool)`

SetBestPriceGuarantee sets BestPriceGuarantee field to given value.


### SetBestPriceGuaranteeNil

`func (o *AllegroItem) SetBestPriceGuaranteeNil(b bool)`

 SetBestPriceGuaranteeNil sets the value for BestPriceGuarantee to be an explicit nil

### UnsetBestPriceGuarantee
`func (o *AllegroItem) UnsetBestPriceGuarantee()`

UnsetBestPriceGuarantee ensures that no value is present for BestPriceGuarantee, not even an explicit nil
### GetFeatured

`func (o *AllegroItem) GetFeatured() bool`

GetFeatured returns the Featured field if non-nil, zero value otherwise.

### GetFeaturedOk

`func (o *AllegroItem) GetFeaturedOk() (*bool, bool)`

GetFeaturedOk returns a tuple with the Featured field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatured

`func (o *AllegroItem) SetFeatured(v bool)`

SetFeatured sets Featured field to given value.


### SetFeaturedNil

`func (o *AllegroItem) SetFeaturedNil(b bool)`

 SetFeaturedNil sets the value for Featured to be an explicit nil

### UnsetFeatured
`func (o *AllegroItem) UnsetFeatured()`

UnsetFeatured ensures that no value is present for Featured, not even an explicit nil
### GetImage

`func (o *AllegroItem) GetImage() string`

GetImage returns the Image field if non-nil, zero value otherwise.

### GetImageOk

`func (o *AllegroItem) GetImageOk() (*string, bool)`

GetImageOk returns a tuple with the Image field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImage

`func (o *AllegroItem) SetImage(v string)`

SetImage sets Image field to given value.


### GetShipping

`func (o *AllegroItem) GetShipping() string`

GetShipping returns the Shipping field if non-nil, zero value otherwise.

### GetShippingOk

`func (o *AllegroItem) GetShippingOk() (*string, bool)`

GetShippingOk returns a tuple with the Shipping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShipping

`func (o *AllegroItem) SetShipping(v string)`

SetShipping sets Shipping field to given value.


### SetShippingNil

`func (o *AllegroItem) SetShippingNil(b bool)`

 SetShippingNil sets the value for Shipping to be an explicit nil

### UnsetShipping
`func (o *AllegroItem) UnsetShipping()`

UnsetShipping ensures that no value is present for Shipping, not even an explicit nil
### GetPriceWithDelivery

`func (o *AllegroItem) GetPriceWithDelivery() string`

GetPriceWithDelivery returns the PriceWithDelivery field if non-nil, zero value otherwise.

### GetPriceWithDeliveryOk

`func (o *AllegroItem) GetPriceWithDeliveryOk() (*string, bool)`

GetPriceWithDeliveryOk returns a tuple with the PriceWithDelivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriceWithDelivery

`func (o *AllegroItem) SetPriceWithDelivery(v string)`

SetPriceWithDelivery sets PriceWithDelivery field to given value.


### SetPriceWithDeliveryNil

`func (o *AllegroItem) SetPriceWithDeliveryNil(b bool)`

 SetPriceWithDeliveryNil sets the value for PriceWithDelivery to be an explicit nil

### UnsetPriceWithDelivery
`func (o *AllegroItem) UnsetPriceWithDelivery()`

UnsetPriceWithDelivery ensures that no value is present for PriceWithDelivery, not even an explicit nil
### GetDelivery

`func (o *AllegroItem) GetDelivery() string`

GetDelivery returns the Delivery field if non-nil, zero value otherwise.

### GetDeliveryOk

`func (o *AllegroItem) GetDeliveryOk() (*string, bool)`

GetDeliveryOk returns a tuple with the Delivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivery

`func (o *AllegroItem) SetDelivery(v string)`

SetDelivery sets Delivery field to given value.


### GetPopularity

`func (o *AllegroItem) GetPopularity() string`

GetPopularity returns the Popularity field if non-nil, zero value otherwise.

### GetPopularityOk

`func (o *AllegroItem) GetPopularityOk() (*string, bool)`

GetPopularityOk returns a tuple with the Popularity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPopularity

`func (o *AllegroItem) SetPopularity(v string)`

SetPopularity sets Popularity field to given value.


### GetOfferCount

`func (o *AllegroItem) GetOfferCount() int32`

GetOfferCount returns the OfferCount field if non-nil, zero value otherwise.

### GetOfferCountOk

`func (o *AllegroItem) GetOfferCountOk() (*int32, bool)`

GetOfferCountOk returns a tuple with the OfferCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfferCount

`func (o *AllegroItem) SetOfferCount(v int32)`

SetOfferCount sets OfferCount field to given value.


### SetOfferCountNil

`func (o *AllegroItem) SetOfferCountNil(b bool)`

 SetOfferCountNil sets the value for OfferCount to be an explicit nil

### UnsetOfferCount
`func (o *AllegroItem) UnsetOfferCount()`

UnsetOfferCount ensures that no value is present for OfferCount, not even an explicit nil
### GetSponsored

`func (o *AllegroItem) GetSponsored() bool`

GetSponsored returns the Sponsored field if non-nil, zero value otherwise.

### GetSponsoredOk

`func (o *AllegroItem) GetSponsoredOk() (*bool, bool)`

GetSponsoredOk returns a tuple with the Sponsored field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSponsored

`func (o *AllegroItem) SetSponsored(v bool)`

SetSponsored sets Sponsored field to given value.


### GetPromoted

`func (o *AllegroItem) GetPromoted() bool`

GetPromoted returns the Promoted field if non-nil, zero value otherwise.

### GetPromotedOk

`func (o *AllegroItem) GetPromotedOk() (*bool, bool)`

GetPromotedOk returns a tuple with the Promoted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromoted

`func (o *AllegroItem) SetPromoted(v bool)`

SetPromoted sets Promoted field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


