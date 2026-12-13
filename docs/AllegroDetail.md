# AllegroDetail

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
**ProductName** | Pointer to **string** |  | [optional] [default to ""]
**SellerLogo** | Pointer to **string** |  | [optional] [default to ""]
**Pharmacy** | Pointer to **NullableBool** |  | [optional] 
**Auction** | Pointer to **NullableBool** |  | [optional] 
**CategoryId** | Pointer to **string** |  | [optional] [default to ""]
**CategoryName** | Pointer to **string** |  | [optional] [default to ""]
**ShippingCountry** | Pointer to **string** |  | [optional] [default to ""]
**Gallery** | Pointer to [**[]AllegroGalleryImage**](AllegroGalleryImage.md) |  | [optional] 
**ShippingOptions** | [**[]AllegroShippingOption**](AllegroShippingOption.md) |  | 
**ReturnPolicyUrl** | **string** |  | 
**ReturnPolicyCategory** | **string** |  | 
**ReturnMethods** | **[]string** |  | 
**Popularity** | **string** |  | 
**PopularityTooltip** | **string** |  | 
**StockLabel** | **string** |  | 
**StockType** | **string** |  | 
**StockHidden** | **NullableBool** |  | 
**PurchaseLimit** | **NullableInt32** |  | 
**VerifiedInternationalSeller** | **NullableBool** |  | 
**RatingLabel** | **string** |  | 
**ReviewCount** | **NullableInt32** |  | 
**DeletedRatingCount** | **NullableInt32** |  | 
**RatingDistribution** | [**map[string]AllegroRatingBucket**](AllegroRatingBucket.md) |  | 
**Features** | [**[]AllegroFeature**](AllegroFeature.md) |  | 
**Breadcrumbs** | [**[]AllegroBreadcrumb**](AllegroBreadcrumb.md) |  | 
**DeliveryCostLabel** | **string** |  | 
**SellerUrl** | **string** |  | 
**PrivateSeller** | **NullableBool** |  | 
**Market** | **string** |  | 
**Gtin** | **string** |  | 
**Brand** | **string** |  | 
**Description** | **string** |  | 
**Images** | **[]string** |  | 
**Condition** | **string** |  | 
**Availability** | **string** |  | 
**Stock** | **NullableInt32** |  | 
**ReturnDays** | **NullableInt32** |  | 
**SellerRating** | **string** |  | 
**Reviews** | [**[]AllegroReview**](AllegroReview.md) |  | 

## Methods

### NewAllegroDetail

`func NewAllegroDetail(offerId string, productId string, title string, url string, price string, currency string, seller string, sellerId string, superSeller NullableBool, rating NullableFloat32, ratingCount NullableInt32, parameters map[string][]string, shippingOptions []AllegroShippingOption, returnPolicyUrl string, returnPolicyCategory string, returnMethods []string, popularity string, popularityTooltip string, stockLabel string, stockType string, stockHidden NullableBool, purchaseLimit NullableInt32, verifiedInternationalSeller NullableBool, ratingLabel string, reviewCount NullableInt32, deletedRatingCount NullableInt32, ratingDistribution map[string]AllegroRatingBucket, features []AllegroFeature, breadcrumbs []AllegroBreadcrumb, deliveryCostLabel string, sellerUrl string, privateSeller NullableBool, market string, gtin string, brand string, description string, images []string, condition string, availability string, stock NullableInt32, returnDays NullableInt32, sellerRating string, reviews []AllegroReview, ) *AllegroDetail`

NewAllegroDetail instantiates a new AllegroDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroDetailWithDefaults

`func NewAllegroDetailWithDefaults() *AllegroDetail`

NewAllegroDetailWithDefaults instantiates a new AllegroDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOfferId

`func (o *AllegroDetail) GetOfferId() string`

GetOfferId returns the OfferId field if non-nil, zero value otherwise.

### GetOfferIdOk

`func (o *AllegroDetail) GetOfferIdOk() (*string, bool)`

GetOfferIdOk returns a tuple with the OfferId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfferId

`func (o *AllegroDetail) SetOfferId(v string)`

SetOfferId sets OfferId field to given value.


### GetProductId

`func (o *AllegroDetail) GetProductId() string`

GetProductId returns the ProductId field if non-nil, zero value otherwise.

### GetProductIdOk

`func (o *AllegroDetail) GetProductIdOk() (*string, bool)`

GetProductIdOk returns a tuple with the ProductId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductId

`func (o *AllegroDetail) SetProductId(v string)`

SetProductId sets ProductId field to given value.


### GetTitle

`func (o *AllegroDetail) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AllegroDetail) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AllegroDetail) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetUrl

`func (o *AllegroDetail) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *AllegroDetail) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *AllegroDetail) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetPrice

`func (o *AllegroDetail) GetPrice() string`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *AllegroDetail) GetPriceOk() (*string, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *AllegroDetail) SetPrice(v string)`

SetPrice sets Price field to given value.


### GetCurrency

`func (o *AllegroDetail) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *AllegroDetail) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *AllegroDetail) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetSeller

`func (o *AllegroDetail) GetSeller() string`

GetSeller returns the Seller field if non-nil, zero value otherwise.

### GetSellerOk

`func (o *AllegroDetail) GetSellerOk() (*string, bool)`

GetSellerOk returns a tuple with the Seller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeller

`func (o *AllegroDetail) SetSeller(v string)`

SetSeller sets Seller field to given value.


### GetSellerId

`func (o *AllegroDetail) GetSellerId() string`

GetSellerId returns the SellerId field if non-nil, zero value otherwise.

### GetSellerIdOk

`func (o *AllegroDetail) GetSellerIdOk() (*string, bool)`

GetSellerIdOk returns a tuple with the SellerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerId

`func (o *AllegroDetail) SetSellerId(v string)`

SetSellerId sets SellerId field to given value.


### GetSuperSeller

`func (o *AllegroDetail) GetSuperSeller() bool`

GetSuperSeller returns the SuperSeller field if non-nil, zero value otherwise.

### GetSuperSellerOk

`func (o *AllegroDetail) GetSuperSellerOk() (*bool, bool)`

GetSuperSellerOk returns a tuple with the SuperSeller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuperSeller

`func (o *AllegroDetail) SetSuperSeller(v bool)`

SetSuperSeller sets SuperSeller field to given value.


### SetSuperSellerNil

`func (o *AllegroDetail) SetSuperSellerNil(b bool)`

 SetSuperSellerNil sets the value for SuperSeller to be an explicit nil

### UnsetSuperSeller
`func (o *AllegroDetail) UnsetSuperSeller()`

UnsetSuperSeller ensures that no value is present for SuperSeller, not even an explicit nil
### GetRating

`func (o *AllegroDetail) GetRating() float32`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *AllegroDetail) GetRatingOk() (*float32, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *AllegroDetail) SetRating(v float32)`

SetRating sets Rating field to given value.


### SetRatingNil

`func (o *AllegroDetail) SetRatingNil(b bool)`

 SetRatingNil sets the value for Rating to be an explicit nil

### UnsetRating
`func (o *AllegroDetail) UnsetRating()`

UnsetRating ensures that no value is present for Rating, not even an explicit nil
### GetRatingCount

`func (o *AllegroDetail) GetRatingCount() int32`

GetRatingCount returns the RatingCount field if non-nil, zero value otherwise.

### GetRatingCountOk

`func (o *AllegroDetail) GetRatingCountOk() (*int32, bool)`

GetRatingCountOk returns a tuple with the RatingCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatingCount

`func (o *AllegroDetail) SetRatingCount(v int32)`

SetRatingCount sets RatingCount field to given value.


### SetRatingCountNil

`func (o *AllegroDetail) SetRatingCountNil(b bool)`

 SetRatingCountNil sets the value for RatingCount to be an explicit nil

### UnsetRatingCount
`func (o *AllegroDetail) UnsetRatingCount()`

UnsetRatingCount ensures that no value is present for RatingCount, not even an explicit nil
### GetParameters

`func (o *AllegroDetail) GetParameters() map[string][]string`

GetParameters returns the Parameters field if non-nil, zero value otherwise.

### GetParametersOk

`func (o *AllegroDetail) GetParametersOk() (*map[string][]string, bool)`

GetParametersOk returns a tuple with the Parameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParameters

`func (o *AllegroDetail) SetParameters(v map[string][]string)`

SetParameters sets Parameters field to given value.


### GetProductName

`func (o *AllegroDetail) GetProductName() string`

GetProductName returns the ProductName field if non-nil, zero value otherwise.

### GetProductNameOk

`func (o *AllegroDetail) GetProductNameOk() (*string, bool)`

GetProductNameOk returns a tuple with the ProductName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductName

`func (o *AllegroDetail) SetProductName(v string)`

SetProductName sets ProductName field to given value.

### HasProductName

`func (o *AllegroDetail) HasProductName() bool`

HasProductName returns a boolean if a field has been set.

### GetSellerLogo

`func (o *AllegroDetail) GetSellerLogo() string`

GetSellerLogo returns the SellerLogo field if non-nil, zero value otherwise.

### GetSellerLogoOk

`func (o *AllegroDetail) GetSellerLogoOk() (*string, bool)`

GetSellerLogoOk returns a tuple with the SellerLogo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerLogo

`func (o *AllegroDetail) SetSellerLogo(v string)`

SetSellerLogo sets SellerLogo field to given value.

### HasSellerLogo

`func (o *AllegroDetail) HasSellerLogo() bool`

HasSellerLogo returns a boolean if a field has been set.

### GetPharmacy

`func (o *AllegroDetail) GetPharmacy() bool`

GetPharmacy returns the Pharmacy field if non-nil, zero value otherwise.

### GetPharmacyOk

`func (o *AllegroDetail) GetPharmacyOk() (*bool, bool)`

GetPharmacyOk returns a tuple with the Pharmacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPharmacy

`func (o *AllegroDetail) SetPharmacy(v bool)`

SetPharmacy sets Pharmacy field to given value.

### HasPharmacy

`func (o *AllegroDetail) HasPharmacy() bool`

HasPharmacy returns a boolean if a field has been set.

### SetPharmacyNil

`func (o *AllegroDetail) SetPharmacyNil(b bool)`

 SetPharmacyNil sets the value for Pharmacy to be an explicit nil

### UnsetPharmacy
`func (o *AllegroDetail) UnsetPharmacy()`

UnsetPharmacy ensures that no value is present for Pharmacy, not even an explicit nil
### GetAuction

`func (o *AllegroDetail) GetAuction() bool`

GetAuction returns the Auction field if non-nil, zero value otherwise.

### GetAuctionOk

`func (o *AllegroDetail) GetAuctionOk() (*bool, bool)`

GetAuctionOk returns a tuple with the Auction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuction

`func (o *AllegroDetail) SetAuction(v bool)`

SetAuction sets Auction field to given value.

### HasAuction

`func (o *AllegroDetail) HasAuction() bool`

HasAuction returns a boolean if a field has been set.

### SetAuctionNil

`func (o *AllegroDetail) SetAuctionNil(b bool)`

 SetAuctionNil sets the value for Auction to be an explicit nil

### UnsetAuction
`func (o *AllegroDetail) UnsetAuction()`

UnsetAuction ensures that no value is present for Auction, not even an explicit nil
### GetCategoryId

`func (o *AllegroDetail) GetCategoryId() string`

GetCategoryId returns the CategoryId field if non-nil, zero value otherwise.

### GetCategoryIdOk

`func (o *AllegroDetail) GetCategoryIdOk() (*string, bool)`

GetCategoryIdOk returns a tuple with the CategoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategoryId

`func (o *AllegroDetail) SetCategoryId(v string)`

SetCategoryId sets CategoryId field to given value.

### HasCategoryId

`func (o *AllegroDetail) HasCategoryId() bool`

HasCategoryId returns a boolean if a field has been set.

### GetCategoryName

`func (o *AllegroDetail) GetCategoryName() string`

GetCategoryName returns the CategoryName field if non-nil, zero value otherwise.

### GetCategoryNameOk

`func (o *AllegroDetail) GetCategoryNameOk() (*string, bool)`

GetCategoryNameOk returns a tuple with the CategoryName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategoryName

`func (o *AllegroDetail) SetCategoryName(v string)`

SetCategoryName sets CategoryName field to given value.

### HasCategoryName

`func (o *AllegroDetail) HasCategoryName() bool`

HasCategoryName returns a boolean if a field has been set.

### GetShippingCountry

`func (o *AllegroDetail) GetShippingCountry() string`

GetShippingCountry returns the ShippingCountry field if non-nil, zero value otherwise.

### GetShippingCountryOk

`func (o *AllegroDetail) GetShippingCountryOk() (*string, bool)`

GetShippingCountryOk returns a tuple with the ShippingCountry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShippingCountry

`func (o *AllegroDetail) SetShippingCountry(v string)`

SetShippingCountry sets ShippingCountry field to given value.

### HasShippingCountry

`func (o *AllegroDetail) HasShippingCountry() bool`

HasShippingCountry returns a boolean if a field has been set.

### GetGallery

`func (o *AllegroDetail) GetGallery() []AllegroGalleryImage`

GetGallery returns the Gallery field if non-nil, zero value otherwise.

### GetGalleryOk

`func (o *AllegroDetail) GetGalleryOk() (*[]AllegroGalleryImage, bool)`

GetGalleryOk returns a tuple with the Gallery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGallery

`func (o *AllegroDetail) SetGallery(v []AllegroGalleryImage)`

SetGallery sets Gallery field to given value.

### HasGallery

`func (o *AllegroDetail) HasGallery() bool`

HasGallery returns a boolean if a field has been set.

### GetShippingOptions

`func (o *AllegroDetail) GetShippingOptions() []AllegroShippingOption`

GetShippingOptions returns the ShippingOptions field if non-nil, zero value otherwise.

### GetShippingOptionsOk

`func (o *AllegroDetail) GetShippingOptionsOk() (*[]AllegroShippingOption, bool)`

GetShippingOptionsOk returns a tuple with the ShippingOptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShippingOptions

`func (o *AllegroDetail) SetShippingOptions(v []AllegroShippingOption)`

SetShippingOptions sets ShippingOptions field to given value.


### GetReturnPolicyUrl

`func (o *AllegroDetail) GetReturnPolicyUrl() string`

GetReturnPolicyUrl returns the ReturnPolicyUrl field if non-nil, zero value otherwise.

### GetReturnPolicyUrlOk

`func (o *AllegroDetail) GetReturnPolicyUrlOk() (*string, bool)`

GetReturnPolicyUrlOk returns a tuple with the ReturnPolicyUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReturnPolicyUrl

`func (o *AllegroDetail) SetReturnPolicyUrl(v string)`

SetReturnPolicyUrl sets ReturnPolicyUrl field to given value.


### GetReturnPolicyCategory

`func (o *AllegroDetail) GetReturnPolicyCategory() string`

GetReturnPolicyCategory returns the ReturnPolicyCategory field if non-nil, zero value otherwise.

### GetReturnPolicyCategoryOk

`func (o *AllegroDetail) GetReturnPolicyCategoryOk() (*string, bool)`

GetReturnPolicyCategoryOk returns a tuple with the ReturnPolicyCategory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReturnPolicyCategory

`func (o *AllegroDetail) SetReturnPolicyCategory(v string)`

SetReturnPolicyCategory sets ReturnPolicyCategory field to given value.


### GetReturnMethods

`func (o *AllegroDetail) GetReturnMethods() []string`

GetReturnMethods returns the ReturnMethods field if non-nil, zero value otherwise.

### GetReturnMethodsOk

`func (o *AllegroDetail) GetReturnMethodsOk() (*[]string, bool)`

GetReturnMethodsOk returns a tuple with the ReturnMethods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReturnMethods

`func (o *AllegroDetail) SetReturnMethods(v []string)`

SetReturnMethods sets ReturnMethods field to given value.


### GetPopularity

`func (o *AllegroDetail) GetPopularity() string`

GetPopularity returns the Popularity field if non-nil, zero value otherwise.

### GetPopularityOk

`func (o *AllegroDetail) GetPopularityOk() (*string, bool)`

GetPopularityOk returns a tuple with the Popularity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPopularity

`func (o *AllegroDetail) SetPopularity(v string)`

SetPopularity sets Popularity field to given value.


### GetPopularityTooltip

`func (o *AllegroDetail) GetPopularityTooltip() string`

GetPopularityTooltip returns the PopularityTooltip field if non-nil, zero value otherwise.

### GetPopularityTooltipOk

`func (o *AllegroDetail) GetPopularityTooltipOk() (*string, bool)`

GetPopularityTooltipOk returns a tuple with the PopularityTooltip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPopularityTooltip

`func (o *AllegroDetail) SetPopularityTooltip(v string)`

SetPopularityTooltip sets PopularityTooltip field to given value.


### GetStockLabel

`func (o *AllegroDetail) GetStockLabel() string`

GetStockLabel returns the StockLabel field if non-nil, zero value otherwise.

### GetStockLabelOk

`func (o *AllegroDetail) GetStockLabelOk() (*string, bool)`

GetStockLabelOk returns a tuple with the StockLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStockLabel

`func (o *AllegroDetail) SetStockLabel(v string)`

SetStockLabel sets StockLabel field to given value.


### GetStockType

`func (o *AllegroDetail) GetStockType() string`

GetStockType returns the StockType field if non-nil, zero value otherwise.

### GetStockTypeOk

`func (o *AllegroDetail) GetStockTypeOk() (*string, bool)`

GetStockTypeOk returns a tuple with the StockType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStockType

`func (o *AllegroDetail) SetStockType(v string)`

SetStockType sets StockType field to given value.


### GetStockHidden

`func (o *AllegroDetail) GetStockHidden() bool`

GetStockHidden returns the StockHidden field if non-nil, zero value otherwise.

### GetStockHiddenOk

`func (o *AllegroDetail) GetStockHiddenOk() (*bool, bool)`

GetStockHiddenOk returns a tuple with the StockHidden field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStockHidden

`func (o *AllegroDetail) SetStockHidden(v bool)`

SetStockHidden sets StockHidden field to given value.


### SetStockHiddenNil

`func (o *AllegroDetail) SetStockHiddenNil(b bool)`

 SetStockHiddenNil sets the value for StockHidden to be an explicit nil

### UnsetStockHidden
`func (o *AllegroDetail) UnsetStockHidden()`

UnsetStockHidden ensures that no value is present for StockHidden, not even an explicit nil
### GetPurchaseLimit

`func (o *AllegroDetail) GetPurchaseLimit() int32`

GetPurchaseLimit returns the PurchaseLimit field if non-nil, zero value otherwise.

### GetPurchaseLimitOk

`func (o *AllegroDetail) GetPurchaseLimitOk() (*int32, bool)`

GetPurchaseLimitOk returns a tuple with the PurchaseLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurchaseLimit

`func (o *AllegroDetail) SetPurchaseLimit(v int32)`

SetPurchaseLimit sets PurchaseLimit field to given value.


### SetPurchaseLimitNil

`func (o *AllegroDetail) SetPurchaseLimitNil(b bool)`

 SetPurchaseLimitNil sets the value for PurchaseLimit to be an explicit nil

### UnsetPurchaseLimit
`func (o *AllegroDetail) UnsetPurchaseLimit()`

UnsetPurchaseLimit ensures that no value is present for PurchaseLimit, not even an explicit nil
### GetVerifiedInternationalSeller

`func (o *AllegroDetail) GetVerifiedInternationalSeller() bool`

GetVerifiedInternationalSeller returns the VerifiedInternationalSeller field if non-nil, zero value otherwise.

### GetVerifiedInternationalSellerOk

`func (o *AllegroDetail) GetVerifiedInternationalSellerOk() (*bool, bool)`

GetVerifiedInternationalSellerOk returns a tuple with the VerifiedInternationalSeller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerifiedInternationalSeller

`func (o *AllegroDetail) SetVerifiedInternationalSeller(v bool)`

SetVerifiedInternationalSeller sets VerifiedInternationalSeller field to given value.


### SetVerifiedInternationalSellerNil

`func (o *AllegroDetail) SetVerifiedInternationalSellerNil(b bool)`

 SetVerifiedInternationalSellerNil sets the value for VerifiedInternationalSeller to be an explicit nil

### UnsetVerifiedInternationalSeller
`func (o *AllegroDetail) UnsetVerifiedInternationalSeller()`

UnsetVerifiedInternationalSeller ensures that no value is present for VerifiedInternationalSeller, not even an explicit nil
### GetRatingLabel

`func (o *AllegroDetail) GetRatingLabel() string`

GetRatingLabel returns the RatingLabel field if non-nil, zero value otherwise.

### GetRatingLabelOk

`func (o *AllegroDetail) GetRatingLabelOk() (*string, bool)`

GetRatingLabelOk returns a tuple with the RatingLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatingLabel

`func (o *AllegroDetail) SetRatingLabel(v string)`

SetRatingLabel sets RatingLabel field to given value.


### GetReviewCount

`func (o *AllegroDetail) GetReviewCount() int32`

GetReviewCount returns the ReviewCount field if non-nil, zero value otherwise.

### GetReviewCountOk

`func (o *AllegroDetail) GetReviewCountOk() (*int32, bool)`

GetReviewCountOk returns a tuple with the ReviewCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewCount

`func (o *AllegroDetail) SetReviewCount(v int32)`

SetReviewCount sets ReviewCount field to given value.


### SetReviewCountNil

`func (o *AllegroDetail) SetReviewCountNil(b bool)`

 SetReviewCountNil sets the value for ReviewCount to be an explicit nil

### UnsetReviewCount
`func (o *AllegroDetail) UnsetReviewCount()`

UnsetReviewCount ensures that no value is present for ReviewCount, not even an explicit nil
### GetDeletedRatingCount

`func (o *AllegroDetail) GetDeletedRatingCount() int32`

GetDeletedRatingCount returns the DeletedRatingCount field if non-nil, zero value otherwise.

### GetDeletedRatingCountOk

`func (o *AllegroDetail) GetDeletedRatingCountOk() (*int32, bool)`

GetDeletedRatingCountOk returns a tuple with the DeletedRatingCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedRatingCount

`func (o *AllegroDetail) SetDeletedRatingCount(v int32)`

SetDeletedRatingCount sets DeletedRatingCount field to given value.


### SetDeletedRatingCountNil

`func (o *AllegroDetail) SetDeletedRatingCountNil(b bool)`

 SetDeletedRatingCountNil sets the value for DeletedRatingCount to be an explicit nil

### UnsetDeletedRatingCount
`func (o *AllegroDetail) UnsetDeletedRatingCount()`

UnsetDeletedRatingCount ensures that no value is present for DeletedRatingCount, not even an explicit nil
### GetRatingDistribution

`func (o *AllegroDetail) GetRatingDistribution() map[string]AllegroRatingBucket`

GetRatingDistribution returns the RatingDistribution field if non-nil, zero value otherwise.

### GetRatingDistributionOk

`func (o *AllegroDetail) GetRatingDistributionOk() (*map[string]AllegroRatingBucket, bool)`

GetRatingDistributionOk returns a tuple with the RatingDistribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatingDistribution

`func (o *AllegroDetail) SetRatingDistribution(v map[string]AllegroRatingBucket)`

SetRatingDistribution sets RatingDistribution field to given value.


### GetFeatures

`func (o *AllegroDetail) GetFeatures() []AllegroFeature`

GetFeatures returns the Features field if non-nil, zero value otherwise.

### GetFeaturesOk

`func (o *AllegroDetail) GetFeaturesOk() (*[]AllegroFeature, bool)`

GetFeaturesOk returns a tuple with the Features field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatures

`func (o *AllegroDetail) SetFeatures(v []AllegroFeature)`

SetFeatures sets Features field to given value.


### GetBreadcrumbs

`func (o *AllegroDetail) GetBreadcrumbs() []AllegroBreadcrumb`

GetBreadcrumbs returns the Breadcrumbs field if non-nil, zero value otherwise.

### GetBreadcrumbsOk

`func (o *AllegroDetail) GetBreadcrumbsOk() (*[]AllegroBreadcrumb, bool)`

GetBreadcrumbsOk returns a tuple with the Breadcrumbs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumbs

`func (o *AllegroDetail) SetBreadcrumbs(v []AllegroBreadcrumb)`

SetBreadcrumbs sets Breadcrumbs field to given value.


### GetDeliveryCostLabel

`func (o *AllegroDetail) GetDeliveryCostLabel() string`

GetDeliveryCostLabel returns the DeliveryCostLabel field if non-nil, zero value otherwise.

### GetDeliveryCostLabelOk

`func (o *AllegroDetail) GetDeliveryCostLabelOk() (*string, bool)`

GetDeliveryCostLabelOk returns a tuple with the DeliveryCostLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryCostLabel

`func (o *AllegroDetail) SetDeliveryCostLabel(v string)`

SetDeliveryCostLabel sets DeliveryCostLabel field to given value.


### GetSellerUrl

`func (o *AllegroDetail) GetSellerUrl() string`

GetSellerUrl returns the SellerUrl field if non-nil, zero value otherwise.

### GetSellerUrlOk

`func (o *AllegroDetail) GetSellerUrlOk() (*string, bool)`

GetSellerUrlOk returns a tuple with the SellerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerUrl

`func (o *AllegroDetail) SetSellerUrl(v string)`

SetSellerUrl sets SellerUrl field to given value.


### GetPrivateSeller

`func (o *AllegroDetail) GetPrivateSeller() bool`

GetPrivateSeller returns the PrivateSeller field if non-nil, zero value otherwise.

### GetPrivateSellerOk

`func (o *AllegroDetail) GetPrivateSellerOk() (*bool, bool)`

GetPrivateSellerOk returns a tuple with the PrivateSeller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateSeller

`func (o *AllegroDetail) SetPrivateSeller(v bool)`

SetPrivateSeller sets PrivateSeller field to given value.


### SetPrivateSellerNil

`func (o *AllegroDetail) SetPrivateSellerNil(b bool)`

 SetPrivateSellerNil sets the value for PrivateSeller to be an explicit nil

### UnsetPrivateSeller
`func (o *AllegroDetail) UnsetPrivateSeller()`

UnsetPrivateSeller ensures that no value is present for PrivateSeller, not even an explicit nil
### GetMarket

`func (o *AllegroDetail) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *AllegroDetail) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *AllegroDetail) SetMarket(v string)`

SetMarket sets Market field to given value.


### GetGtin

`func (o *AllegroDetail) GetGtin() string`

GetGtin returns the Gtin field if non-nil, zero value otherwise.

### GetGtinOk

`func (o *AllegroDetail) GetGtinOk() (*string, bool)`

GetGtinOk returns a tuple with the Gtin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGtin

`func (o *AllegroDetail) SetGtin(v string)`

SetGtin sets Gtin field to given value.


### GetBrand

`func (o *AllegroDetail) GetBrand() string`

GetBrand returns the Brand field if non-nil, zero value otherwise.

### GetBrandOk

`func (o *AllegroDetail) GetBrandOk() (*string, bool)`

GetBrandOk returns a tuple with the Brand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrand

`func (o *AllegroDetail) SetBrand(v string)`

SetBrand sets Brand field to given value.


### GetDescription

`func (o *AllegroDetail) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AllegroDetail) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AllegroDetail) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetImages

`func (o *AllegroDetail) GetImages() []string`

GetImages returns the Images field if non-nil, zero value otherwise.

### GetImagesOk

`func (o *AllegroDetail) GetImagesOk() (*[]string, bool)`

GetImagesOk returns a tuple with the Images field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImages

`func (o *AllegroDetail) SetImages(v []string)`

SetImages sets Images field to given value.


### GetCondition

`func (o *AllegroDetail) GetCondition() string`

GetCondition returns the Condition field if non-nil, zero value otherwise.

### GetConditionOk

`func (o *AllegroDetail) GetConditionOk() (*string, bool)`

GetConditionOk returns a tuple with the Condition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCondition

`func (o *AllegroDetail) SetCondition(v string)`

SetCondition sets Condition field to given value.


### GetAvailability

`func (o *AllegroDetail) GetAvailability() string`

GetAvailability returns the Availability field if non-nil, zero value otherwise.

### GetAvailabilityOk

`func (o *AllegroDetail) GetAvailabilityOk() (*string, bool)`

GetAvailabilityOk returns a tuple with the Availability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailability

`func (o *AllegroDetail) SetAvailability(v string)`

SetAvailability sets Availability field to given value.


### GetStock

`func (o *AllegroDetail) GetStock() int32`

GetStock returns the Stock field if non-nil, zero value otherwise.

### GetStockOk

`func (o *AllegroDetail) GetStockOk() (*int32, bool)`

GetStockOk returns a tuple with the Stock field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStock

`func (o *AllegroDetail) SetStock(v int32)`

SetStock sets Stock field to given value.


### SetStockNil

`func (o *AllegroDetail) SetStockNil(b bool)`

 SetStockNil sets the value for Stock to be an explicit nil

### UnsetStock
`func (o *AllegroDetail) UnsetStock()`

UnsetStock ensures that no value is present for Stock, not even an explicit nil
### GetReturnDays

`func (o *AllegroDetail) GetReturnDays() int32`

GetReturnDays returns the ReturnDays field if non-nil, zero value otherwise.

### GetReturnDaysOk

`func (o *AllegroDetail) GetReturnDaysOk() (*int32, bool)`

GetReturnDaysOk returns a tuple with the ReturnDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReturnDays

`func (o *AllegroDetail) SetReturnDays(v int32)`

SetReturnDays sets ReturnDays field to given value.


### SetReturnDaysNil

`func (o *AllegroDetail) SetReturnDaysNil(b bool)`

 SetReturnDaysNil sets the value for ReturnDays to be an explicit nil

### UnsetReturnDays
`func (o *AllegroDetail) UnsetReturnDays()`

UnsetReturnDays ensures that no value is present for ReturnDays, not even an explicit nil
### GetSellerRating

`func (o *AllegroDetail) GetSellerRating() string`

GetSellerRating returns the SellerRating field if non-nil, zero value otherwise.

### GetSellerRatingOk

`func (o *AllegroDetail) GetSellerRatingOk() (*string, bool)`

GetSellerRatingOk returns a tuple with the SellerRating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSellerRating

`func (o *AllegroDetail) SetSellerRating(v string)`

SetSellerRating sets SellerRating field to given value.


### GetReviews

`func (o *AllegroDetail) GetReviews() []AllegroReview`

GetReviews returns the Reviews field if non-nil, zero value otherwise.

### GetReviewsOk

`func (o *AllegroDetail) GetReviewsOk() (*[]AllegroReview, bool)`

GetReviewsOk returns a tuple with the Reviews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviews

`func (o *AllegroDetail) SetReviews(v []AllegroReview)`

SetReviews sets Reviews field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


