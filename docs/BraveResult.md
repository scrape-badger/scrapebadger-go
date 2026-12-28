# BraveResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Position** | **int64** |  | 
**Title** | **string** |  | 
**Url** | **string** |  | 
**Snippet** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**DisplayUrl** | Pointer to **NullableString** |  | [optional] 
**SiteName** | Pointer to **NullableString** |  | [optional] 
**Language** | Pointer to **NullableString** |  | [optional] 
**Type** | Pointer to **NullableString** |  | [optional] 
**Subtype** | Pointer to **NullableString** |  | [optional] 
**IsLive** | Pointer to **NullableBool** |  | [optional] 
**Profile** | Pointer to **map[string]interface{}** |  | [optional] 
**MetaUrl** | Pointer to **map[string]interface{}** |  | [optional] 
**Thumbnail** | Pointer to **map[string]interface{}** |  | [optional] 
**Age** | Pointer to **NullableString** |  | [optional] 
**PageAge** | Pointer to **NullableString** |  | [optional] 
**PublishedAt** | Pointer to **NullableString** |  | [optional] 
**PublishedUtc** | Pointer to **NullableFloat64** |  | [optional] 
**PageFetched** | Pointer to **NullableString** |  | [optional] 
**PageFetchedAt** | Pointer to **NullableString** |  | [optional] 
**PageFetchedUtc** | Pointer to **NullableFloat64** |  | [optional] 
**Sitelinks** | Pointer to **[]map[string]interface{}** |  | [optional] 
**Article** | Pointer to **map[string]interface{}** |  | [optional] 
**Book** | Pointer to **map[string]interface{}** |  | [optional] 
**Organization** | Pointer to **map[string]interface{}** |  | [optional] 
**Location** | Pointer to **map[string]interface{}** |  | [optional] 
**Product** | Pointer to **map[string]interface{}** |  | [optional] 
**ProductCluster** | Pointer to **[]map[string]interface{}** |  | [optional] 
**Rating** | Pointer to **map[string]interface{}** |  | [optional] 
**Recipe** | Pointer to **map[string]interface{}** |  | [optional] 
**Review** | Pointer to **map[string]interface{}** |  | [optional] 
**Software** | Pointer to **map[string]interface{}** |  | [optional] 
**Faq** | Pointer to **interface{}** |  | [optional] 
**Qa** | Pointer to **map[string]interface{}** |  | [optional] 
**DeepResults** | Pointer to **map[string]interface{}** |  | [optional] 
**Cluster** | Pointer to **[]map[string]interface{}** |  | [optional] 
**Video** | Pointer to **map[string]interface{}** |  | [optional] 
**Properties** | Pointer to **map[string]interface{}** |  | [optional] 
**Data** | Pointer to **map[string]interface{}** |  | [optional] 
**FamilyFriendly** | Pointer to **NullableBool** |  | [optional] 
**Confidence** | Pointer to **NullableString** |  | [optional] 
**Source** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewBraveResult

`func NewBraveResult(position int64, title string, url string, ) *BraveResult`

NewBraveResult instantiates a new BraveResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBraveResultWithDefaults

`func NewBraveResultWithDefaults() *BraveResult`

NewBraveResultWithDefaults instantiates a new BraveResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPosition

`func (o *BraveResult) GetPosition() int64`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *BraveResult) GetPositionOk() (*int64, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *BraveResult) SetPosition(v int64)`

SetPosition sets Position field to given value.


### GetTitle

`func (o *BraveResult) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *BraveResult) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *BraveResult) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetUrl

`func (o *BraveResult) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BraveResult) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BraveResult) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetSnippet

`func (o *BraveResult) GetSnippet() string`

GetSnippet returns the Snippet field if non-nil, zero value otherwise.

### GetSnippetOk

`func (o *BraveResult) GetSnippetOk() (*string, bool)`

GetSnippetOk returns a tuple with the Snippet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnippet

`func (o *BraveResult) SetSnippet(v string)`

SetSnippet sets Snippet field to given value.

### HasSnippet

`func (o *BraveResult) HasSnippet() bool`

HasSnippet returns a boolean if a field has been set.

### SetSnippetNil

`func (o *BraveResult) SetSnippetNil(b bool)`

 SetSnippetNil sets the value for Snippet to be an explicit nil

### UnsetSnippet
`func (o *BraveResult) UnsetSnippet()`

UnsetSnippet ensures that no value is present for Snippet, not even an explicit nil
### GetDescription

`func (o *BraveResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BraveResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BraveResult) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BraveResult) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *BraveResult) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *BraveResult) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetDisplayUrl

`func (o *BraveResult) GetDisplayUrl() string`

GetDisplayUrl returns the DisplayUrl field if non-nil, zero value otherwise.

### GetDisplayUrlOk

`func (o *BraveResult) GetDisplayUrlOk() (*string, bool)`

GetDisplayUrlOk returns a tuple with the DisplayUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayUrl

`func (o *BraveResult) SetDisplayUrl(v string)`

SetDisplayUrl sets DisplayUrl field to given value.

### HasDisplayUrl

`func (o *BraveResult) HasDisplayUrl() bool`

HasDisplayUrl returns a boolean if a field has been set.

### SetDisplayUrlNil

`func (o *BraveResult) SetDisplayUrlNil(b bool)`

 SetDisplayUrlNil sets the value for DisplayUrl to be an explicit nil

### UnsetDisplayUrl
`func (o *BraveResult) UnsetDisplayUrl()`

UnsetDisplayUrl ensures that no value is present for DisplayUrl, not even an explicit nil
### GetSiteName

`func (o *BraveResult) GetSiteName() string`

GetSiteName returns the SiteName field if non-nil, zero value otherwise.

### GetSiteNameOk

`func (o *BraveResult) GetSiteNameOk() (*string, bool)`

GetSiteNameOk returns a tuple with the SiteName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiteName

`func (o *BraveResult) SetSiteName(v string)`

SetSiteName sets SiteName field to given value.

### HasSiteName

`func (o *BraveResult) HasSiteName() bool`

HasSiteName returns a boolean if a field has been set.

### SetSiteNameNil

`func (o *BraveResult) SetSiteNameNil(b bool)`

 SetSiteNameNil sets the value for SiteName to be an explicit nil

### UnsetSiteName
`func (o *BraveResult) UnsetSiteName()`

UnsetSiteName ensures that no value is present for SiteName, not even an explicit nil
### GetLanguage

`func (o *BraveResult) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *BraveResult) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *BraveResult) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *BraveResult) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### SetLanguageNil

`func (o *BraveResult) SetLanguageNil(b bool)`

 SetLanguageNil sets the value for Language to be an explicit nil

### UnsetLanguage
`func (o *BraveResult) UnsetLanguage()`

UnsetLanguage ensures that no value is present for Language, not even an explicit nil
### GetType

`func (o *BraveResult) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *BraveResult) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *BraveResult) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *BraveResult) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *BraveResult) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *BraveResult) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetSubtype

`func (o *BraveResult) GetSubtype() string`

GetSubtype returns the Subtype field if non-nil, zero value otherwise.

### GetSubtypeOk

`func (o *BraveResult) GetSubtypeOk() (*string, bool)`

GetSubtypeOk returns a tuple with the Subtype field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubtype

`func (o *BraveResult) SetSubtype(v string)`

SetSubtype sets Subtype field to given value.

### HasSubtype

`func (o *BraveResult) HasSubtype() bool`

HasSubtype returns a boolean if a field has been set.

### SetSubtypeNil

`func (o *BraveResult) SetSubtypeNil(b bool)`

 SetSubtypeNil sets the value for Subtype to be an explicit nil

### UnsetSubtype
`func (o *BraveResult) UnsetSubtype()`

UnsetSubtype ensures that no value is present for Subtype, not even an explicit nil
### GetIsLive

`func (o *BraveResult) GetIsLive() bool`

GetIsLive returns the IsLive field if non-nil, zero value otherwise.

### GetIsLiveOk

`func (o *BraveResult) GetIsLiveOk() (*bool, bool)`

GetIsLiveOk returns a tuple with the IsLive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsLive

`func (o *BraveResult) SetIsLive(v bool)`

SetIsLive sets IsLive field to given value.

### HasIsLive

`func (o *BraveResult) HasIsLive() bool`

HasIsLive returns a boolean if a field has been set.

### SetIsLiveNil

`func (o *BraveResult) SetIsLiveNil(b bool)`

 SetIsLiveNil sets the value for IsLive to be an explicit nil

### UnsetIsLive
`func (o *BraveResult) UnsetIsLive()`

UnsetIsLive ensures that no value is present for IsLive, not even an explicit nil
### GetProfile

`func (o *BraveResult) GetProfile() map[string]interface{}`

GetProfile returns the Profile field if non-nil, zero value otherwise.

### GetProfileOk

`func (o *BraveResult) GetProfileOk() (*map[string]interface{}, bool)`

GetProfileOk returns a tuple with the Profile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfile

`func (o *BraveResult) SetProfile(v map[string]interface{})`

SetProfile sets Profile field to given value.

### HasProfile

`func (o *BraveResult) HasProfile() bool`

HasProfile returns a boolean if a field has been set.

### SetProfileNil

`func (o *BraveResult) SetProfileNil(b bool)`

 SetProfileNil sets the value for Profile to be an explicit nil

### UnsetProfile
`func (o *BraveResult) UnsetProfile()`

UnsetProfile ensures that no value is present for Profile, not even an explicit nil
### GetMetaUrl

`func (o *BraveResult) GetMetaUrl() map[string]interface{}`

GetMetaUrl returns the MetaUrl field if non-nil, zero value otherwise.

### GetMetaUrlOk

`func (o *BraveResult) GetMetaUrlOk() (*map[string]interface{}, bool)`

GetMetaUrlOk returns a tuple with the MetaUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetaUrl

`func (o *BraveResult) SetMetaUrl(v map[string]interface{})`

SetMetaUrl sets MetaUrl field to given value.

### HasMetaUrl

`func (o *BraveResult) HasMetaUrl() bool`

HasMetaUrl returns a boolean if a field has been set.

### SetMetaUrlNil

`func (o *BraveResult) SetMetaUrlNil(b bool)`

 SetMetaUrlNil sets the value for MetaUrl to be an explicit nil

### UnsetMetaUrl
`func (o *BraveResult) UnsetMetaUrl()`

UnsetMetaUrl ensures that no value is present for MetaUrl, not even an explicit nil
### GetThumbnail

`func (o *BraveResult) GetThumbnail() map[string]interface{}`

GetThumbnail returns the Thumbnail field if non-nil, zero value otherwise.

### GetThumbnailOk

`func (o *BraveResult) GetThumbnailOk() (*map[string]interface{}, bool)`

GetThumbnailOk returns a tuple with the Thumbnail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnail

`func (o *BraveResult) SetThumbnail(v map[string]interface{})`

SetThumbnail sets Thumbnail field to given value.

### HasThumbnail

`func (o *BraveResult) HasThumbnail() bool`

HasThumbnail returns a boolean if a field has been set.

### SetThumbnailNil

`func (o *BraveResult) SetThumbnailNil(b bool)`

 SetThumbnailNil sets the value for Thumbnail to be an explicit nil

### UnsetThumbnail
`func (o *BraveResult) UnsetThumbnail()`

UnsetThumbnail ensures that no value is present for Thumbnail, not even an explicit nil
### GetAge

`func (o *BraveResult) GetAge() string`

GetAge returns the Age field if non-nil, zero value otherwise.

### GetAgeOk

`func (o *BraveResult) GetAgeOk() (*string, bool)`

GetAgeOk returns a tuple with the Age field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAge

`func (o *BraveResult) SetAge(v string)`

SetAge sets Age field to given value.

### HasAge

`func (o *BraveResult) HasAge() bool`

HasAge returns a boolean if a field has been set.

### SetAgeNil

`func (o *BraveResult) SetAgeNil(b bool)`

 SetAgeNil sets the value for Age to be an explicit nil

### UnsetAge
`func (o *BraveResult) UnsetAge()`

UnsetAge ensures that no value is present for Age, not even an explicit nil
### GetPageAge

`func (o *BraveResult) GetPageAge() string`

GetPageAge returns the PageAge field if non-nil, zero value otherwise.

### GetPageAgeOk

`func (o *BraveResult) GetPageAgeOk() (*string, bool)`

GetPageAgeOk returns a tuple with the PageAge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageAge

`func (o *BraveResult) SetPageAge(v string)`

SetPageAge sets PageAge field to given value.

### HasPageAge

`func (o *BraveResult) HasPageAge() bool`

HasPageAge returns a boolean if a field has been set.

### SetPageAgeNil

`func (o *BraveResult) SetPageAgeNil(b bool)`

 SetPageAgeNil sets the value for PageAge to be an explicit nil

### UnsetPageAge
`func (o *BraveResult) UnsetPageAge()`

UnsetPageAge ensures that no value is present for PageAge, not even an explicit nil
### GetPublishedAt

`func (o *BraveResult) GetPublishedAt() string`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *BraveResult) GetPublishedAtOk() (*string, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *BraveResult) SetPublishedAt(v string)`

SetPublishedAt sets PublishedAt field to given value.

### HasPublishedAt

`func (o *BraveResult) HasPublishedAt() bool`

HasPublishedAt returns a boolean if a field has been set.

### SetPublishedAtNil

`func (o *BraveResult) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *BraveResult) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetPublishedUtc

`func (o *BraveResult) GetPublishedUtc() float64`

GetPublishedUtc returns the PublishedUtc field if non-nil, zero value otherwise.

### GetPublishedUtcOk

`func (o *BraveResult) GetPublishedUtcOk() (*float64, bool)`

GetPublishedUtcOk returns a tuple with the PublishedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedUtc

`func (o *BraveResult) SetPublishedUtc(v float64)`

SetPublishedUtc sets PublishedUtc field to given value.

### HasPublishedUtc

`func (o *BraveResult) HasPublishedUtc() bool`

HasPublishedUtc returns a boolean if a field has been set.

### SetPublishedUtcNil

`func (o *BraveResult) SetPublishedUtcNil(b bool)`

 SetPublishedUtcNil sets the value for PublishedUtc to be an explicit nil

### UnsetPublishedUtc
`func (o *BraveResult) UnsetPublishedUtc()`

UnsetPublishedUtc ensures that no value is present for PublishedUtc, not even an explicit nil
### GetPageFetched

`func (o *BraveResult) GetPageFetched() string`

GetPageFetched returns the PageFetched field if non-nil, zero value otherwise.

### GetPageFetchedOk

`func (o *BraveResult) GetPageFetchedOk() (*string, bool)`

GetPageFetchedOk returns a tuple with the PageFetched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageFetched

`func (o *BraveResult) SetPageFetched(v string)`

SetPageFetched sets PageFetched field to given value.

### HasPageFetched

`func (o *BraveResult) HasPageFetched() bool`

HasPageFetched returns a boolean if a field has been set.

### SetPageFetchedNil

`func (o *BraveResult) SetPageFetchedNil(b bool)`

 SetPageFetchedNil sets the value for PageFetched to be an explicit nil

### UnsetPageFetched
`func (o *BraveResult) UnsetPageFetched()`

UnsetPageFetched ensures that no value is present for PageFetched, not even an explicit nil
### GetPageFetchedAt

`func (o *BraveResult) GetPageFetchedAt() string`

GetPageFetchedAt returns the PageFetchedAt field if non-nil, zero value otherwise.

### GetPageFetchedAtOk

`func (o *BraveResult) GetPageFetchedAtOk() (*string, bool)`

GetPageFetchedAtOk returns a tuple with the PageFetchedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageFetchedAt

`func (o *BraveResult) SetPageFetchedAt(v string)`

SetPageFetchedAt sets PageFetchedAt field to given value.

### HasPageFetchedAt

`func (o *BraveResult) HasPageFetchedAt() bool`

HasPageFetchedAt returns a boolean if a field has been set.

### SetPageFetchedAtNil

`func (o *BraveResult) SetPageFetchedAtNil(b bool)`

 SetPageFetchedAtNil sets the value for PageFetchedAt to be an explicit nil

### UnsetPageFetchedAt
`func (o *BraveResult) UnsetPageFetchedAt()`

UnsetPageFetchedAt ensures that no value is present for PageFetchedAt, not even an explicit nil
### GetPageFetchedUtc

`func (o *BraveResult) GetPageFetchedUtc() float64`

GetPageFetchedUtc returns the PageFetchedUtc field if non-nil, zero value otherwise.

### GetPageFetchedUtcOk

`func (o *BraveResult) GetPageFetchedUtcOk() (*float64, bool)`

GetPageFetchedUtcOk returns a tuple with the PageFetchedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageFetchedUtc

`func (o *BraveResult) SetPageFetchedUtc(v float64)`

SetPageFetchedUtc sets PageFetchedUtc field to given value.

### HasPageFetchedUtc

`func (o *BraveResult) HasPageFetchedUtc() bool`

HasPageFetchedUtc returns a boolean if a field has been set.

### SetPageFetchedUtcNil

`func (o *BraveResult) SetPageFetchedUtcNil(b bool)`

 SetPageFetchedUtcNil sets the value for PageFetchedUtc to be an explicit nil

### UnsetPageFetchedUtc
`func (o *BraveResult) UnsetPageFetchedUtc()`

UnsetPageFetchedUtc ensures that no value is present for PageFetchedUtc, not even an explicit nil
### GetSitelinks

`func (o *BraveResult) GetSitelinks() []map[string]interface{}`

GetSitelinks returns the Sitelinks field if non-nil, zero value otherwise.

### GetSitelinksOk

`func (o *BraveResult) GetSitelinksOk() (*[]map[string]interface{}, bool)`

GetSitelinksOk returns a tuple with the Sitelinks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSitelinks

`func (o *BraveResult) SetSitelinks(v []map[string]interface{})`

SetSitelinks sets Sitelinks field to given value.

### HasSitelinks

`func (o *BraveResult) HasSitelinks() bool`

HasSitelinks returns a boolean if a field has been set.

### GetArticle

`func (o *BraveResult) GetArticle() map[string]interface{}`

GetArticle returns the Article field if non-nil, zero value otherwise.

### GetArticleOk

`func (o *BraveResult) GetArticleOk() (*map[string]interface{}, bool)`

GetArticleOk returns a tuple with the Article field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArticle

`func (o *BraveResult) SetArticle(v map[string]interface{})`

SetArticle sets Article field to given value.

### HasArticle

`func (o *BraveResult) HasArticle() bool`

HasArticle returns a boolean if a field has been set.

### SetArticleNil

`func (o *BraveResult) SetArticleNil(b bool)`

 SetArticleNil sets the value for Article to be an explicit nil

### UnsetArticle
`func (o *BraveResult) UnsetArticle()`

UnsetArticle ensures that no value is present for Article, not even an explicit nil
### GetBook

`func (o *BraveResult) GetBook() map[string]interface{}`

GetBook returns the Book field if non-nil, zero value otherwise.

### GetBookOk

`func (o *BraveResult) GetBookOk() (*map[string]interface{}, bool)`

GetBookOk returns a tuple with the Book field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBook

`func (o *BraveResult) SetBook(v map[string]interface{})`

SetBook sets Book field to given value.

### HasBook

`func (o *BraveResult) HasBook() bool`

HasBook returns a boolean if a field has been set.

### SetBookNil

`func (o *BraveResult) SetBookNil(b bool)`

 SetBookNil sets the value for Book to be an explicit nil

### UnsetBook
`func (o *BraveResult) UnsetBook()`

UnsetBook ensures that no value is present for Book, not even an explicit nil
### GetOrganization

`func (o *BraveResult) GetOrganization() map[string]interface{}`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *BraveResult) GetOrganizationOk() (*map[string]interface{}, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *BraveResult) SetOrganization(v map[string]interface{})`

SetOrganization sets Organization field to given value.

### HasOrganization

`func (o *BraveResult) HasOrganization() bool`

HasOrganization returns a boolean if a field has been set.

### SetOrganizationNil

`func (o *BraveResult) SetOrganizationNil(b bool)`

 SetOrganizationNil sets the value for Organization to be an explicit nil

### UnsetOrganization
`func (o *BraveResult) UnsetOrganization()`

UnsetOrganization ensures that no value is present for Organization, not even an explicit nil
### GetLocation

`func (o *BraveResult) GetLocation() map[string]interface{}`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *BraveResult) GetLocationOk() (*map[string]interface{}, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *BraveResult) SetLocation(v map[string]interface{})`

SetLocation sets Location field to given value.

### HasLocation

`func (o *BraveResult) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### SetLocationNil

`func (o *BraveResult) SetLocationNil(b bool)`

 SetLocationNil sets the value for Location to be an explicit nil

### UnsetLocation
`func (o *BraveResult) UnsetLocation()`

UnsetLocation ensures that no value is present for Location, not even an explicit nil
### GetProduct

`func (o *BraveResult) GetProduct() map[string]interface{}`

GetProduct returns the Product field if non-nil, zero value otherwise.

### GetProductOk

`func (o *BraveResult) GetProductOk() (*map[string]interface{}, bool)`

GetProductOk returns a tuple with the Product field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProduct

`func (o *BraveResult) SetProduct(v map[string]interface{})`

SetProduct sets Product field to given value.

### HasProduct

`func (o *BraveResult) HasProduct() bool`

HasProduct returns a boolean if a field has been set.

### SetProductNil

`func (o *BraveResult) SetProductNil(b bool)`

 SetProductNil sets the value for Product to be an explicit nil

### UnsetProduct
`func (o *BraveResult) UnsetProduct()`

UnsetProduct ensures that no value is present for Product, not even an explicit nil
### GetProductCluster

`func (o *BraveResult) GetProductCluster() []map[string]interface{}`

GetProductCluster returns the ProductCluster field if non-nil, zero value otherwise.

### GetProductClusterOk

`func (o *BraveResult) GetProductClusterOk() (*[]map[string]interface{}, bool)`

GetProductClusterOk returns a tuple with the ProductCluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductCluster

`func (o *BraveResult) SetProductCluster(v []map[string]interface{})`

SetProductCluster sets ProductCluster field to given value.

### HasProductCluster

`func (o *BraveResult) HasProductCluster() bool`

HasProductCluster returns a boolean if a field has been set.

### SetProductClusterNil

`func (o *BraveResult) SetProductClusterNil(b bool)`

 SetProductClusterNil sets the value for ProductCluster to be an explicit nil

### UnsetProductCluster
`func (o *BraveResult) UnsetProductCluster()`

UnsetProductCluster ensures that no value is present for ProductCluster, not even an explicit nil
### GetRating

`func (o *BraveResult) GetRating() map[string]interface{}`

GetRating returns the Rating field if non-nil, zero value otherwise.

### GetRatingOk

`func (o *BraveResult) GetRatingOk() (*map[string]interface{}, bool)`

GetRatingOk returns a tuple with the Rating field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRating

`func (o *BraveResult) SetRating(v map[string]interface{})`

SetRating sets Rating field to given value.

### HasRating

`func (o *BraveResult) HasRating() bool`

HasRating returns a boolean if a field has been set.

### SetRatingNil

`func (o *BraveResult) SetRatingNil(b bool)`

 SetRatingNil sets the value for Rating to be an explicit nil

### UnsetRating
`func (o *BraveResult) UnsetRating()`

UnsetRating ensures that no value is present for Rating, not even an explicit nil
### GetRecipe

`func (o *BraveResult) GetRecipe() map[string]interface{}`

GetRecipe returns the Recipe field if non-nil, zero value otherwise.

### GetRecipeOk

`func (o *BraveResult) GetRecipeOk() (*map[string]interface{}, bool)`

GetRecipeOk returns a tuple with the Recipe field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecipe

`func (o *BraveResult) SetRecipe(v map[string]interface{})`

SetRecipe sets Recipe field to given value.

### HasRecipe

`func (o *BraveResult) HasRecipe() bool`

HasRecipe returns a boolean if a field has been set.

### SetRecipeNil

`func (o *BraveResult) SetRecipeNil(b bool)`

 SetRecipeNil sets the value for Recipe to be an explicit nil

### UnsetRecipe
`func (o *BraveResult) UnsetRecipe()`

UnsetRecipe ensures that no value is present for Recipe, not even an explicit nil
### GetReview

`func (o *BraveResult) GetReview() map[string]interface{}`

GetReview returns the Review field if non-nil, zero value otherwise.

### GetReviewOk

`func (o *BraveResult) GetReviewOk() (*map[string]interface{}, bool)`

GetReviewOk returns a tuple with the Review field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReview

`func (o *BraveResult) SetReview(v map[string]interface{})`

SetReview sets Review field to given value.

### HasReview

`func (o *BraveResult) HasReview() bool`

HasReview returns a boolean if a field has been set.

### SetReviewNil

`func (o *BraveResult) SetReviewNil(b bool)`

 SetReviewNil sets the value for Review to be an explicit nil

### UnsetReview
`func (o *BraveResult) UnsetReview()`

UnsetReview ensures that no value is present for Review, not even an explicit nil
### GetSoftware

`func (o *BraveResult) GetSoftware() map[string]interface{}`

GetSoftware returns the Software field if non-nil, zero value otherwise.

### GetSoftwareOk

`func (o *BraveResult) GetSoftwareOk() (*map[string]interface{}, bool)`

GetSoftwareOk returns a tuple with the Software field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSoftware

`func (o *BraveResult) SetSoftware(v map[string]interface{})`

SetSoftware sets Software field to given value.

### HasSoftware

`func (o *BraveResult) HasSoftware() bool`

HasSoftware returns a boolean if a field has been set.

### SetSoftwareNil

`func (o *BraveResult) SetSoftwareNil(b bool)`

 SetSoftwareNil sets the value for Software to be an explicit nil

### UnsetSoftware
`func (o *BraveResult) UnsetSoftware()`

UnsetSoftware ensures that no value is present for Software, not even an explicit nil
### GetFaq

`func (o *BraveResult) GetFaq() interface{}`

GetFaq returns the Faq field if non-nil, zero value otherwise.

### GetFaqOk

`func (o *BraveResult) GetFaqOk() (*interface{}, bool)`

GetFaqOk returns a tuple with the Faq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFaq

`func (o *BraveResult) SetFaq(v interface{})`

SetFaq sets Faq field to given value.

### HasFaq

`func (o *BraveResult) HasFaq() bool`

HasFaq returns a boolean if a field has been set.

### SetFaqNil

`func (o *BraveResult) SetFaqNil(b bool)`

 SetFaqNil sets the value for Faq to be an explicit nil

### UnsetFaq
`func (o *BraveResult) UnsetFaq()`

UnsetFaq ensures that no value is present for Faq, not even an explicit nil
### GetQa

`func (o *BraveResult) GetQa() map[string]interface{}`

GetQa returns the Qa field if non-nil, zero value otherwise.

### GetQaOk

`func (o *BraveResult) GetQaOk() (*map[string]interface{}, bool)`

GetQaOk returns a tuple with the Qa field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQa

`func (o *BraveResult) SetQa(v map[string]interface{})`

SetQa sets Qa field to given value.

### HasQa

`func (o *BraveResult) HasQa() bool`

HasQa returns a boolean if a field has been set.

### SetQaNil

`func (o *BraveResult) SetQaNil(b bool)`

 SetQaNil sets the value for Qa to be an explicit nil

### UnsetQa
`func (o *BraveResult) UnsetQa()`

UnsetQa ensures that no value is present for Qa, not even an explicit nil
### GetDeepResults

`func (o *BraveResult) GetDeepResults() map[string]interface{}`

GetDeepResults returns the DeepResults field if non-nil, zero value otherwise.

### GetDeepResultsOk

`func (o *BraveResult) GetDeepResultsOk() (*map[string]interface{}, bool)`

GetDeepResultsOk returns a tuple with the DeepResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeepResults

`func (o *BraveResult) SetDeepResults(v map[string]interface{})`

SetDeepResults sets DeepResults field to given value.

### HasDeepResults

`func (o *BraveResult) HasDeepResults() bool`

HasDeepResults returns a boolean if a field has been set.

### SetDeepResultsNil

`func (o *BraveResult) SetDeepResultsNil(b bool)`

 SetDeepResultsNil sets the value for DeepResults to be an explicit nil

### UnsetDeepResults
`func (o *BraveResult) UnsetDeepResults()`

UnsetDeepResults ensures that no value is present for DeepResults, not even an explicit nil
### GetCluster

`func (o *BraveResult) GetCluster() []map[string]interface{}`

GetCluster returns the Cluster field if non-nil, zero value otherwise.

### GetClusterOk

`func (o *BraveResult) GetClusterOk() (*[]map[string]interface{}, bool)`

GetClusterOk returns a tuple with the Cluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCluster

`func (o *BraveResult) SetCluster(v []map[string]interface{})`

SetCluster sets Cluster field to given value.

### HasCluster

`func (o *BraveResult) HasCluster() bool`

HasCluster returns a boolean if a field has been set.

### SetClusterNil

`func (o *BraveResult) SetClusterNil(b bool)`

 SetClusterNil sets the value for Cluster to be an explicit nil

### UnsetCluster
`func (o *BraveResult) UnsetCluster()`

UnsetCluster ensures that no value is present for Cluster, not even an explicit nil
### GetVideo

`func (o *BraveResult) GetVideo() map[string]interface{}`

GetVideo returns the Video field if non-nil, zero value otherwise.

### GetVideoOk

`func (o *BraveResult) GetVideoOk() (*map[string]interface{}, bool)`

GetVideoOk returns a tuple with the Video field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVideo

`func (o *BraveResult) SetVideo(v map[string]interface{})`

SetVideo sets Video field to given value.

### HasVideo

`func (o *BraveResult) HasVideo() bool`

HasVideo returns a boolean if a field has been set.

### SetVideoNil

`func (o *BraveResult) SetVideoNil(b bool)`

 SetVideoNil sets the value for Video to be an explicit nil

### UnsetVideo
`func (o *BraveResult) UnsetVideo()`

UnsetVideo ensures that no value is present for Video, not even an explicit nil
### GetProperties

`func (o *BraveResult) GetProperties() map[string]interface{}`

GetProperties returns the Properties field if non-nil, zero value otherwise.

### GetPropertiesOk

`func (o *BraveResult) GetPropertiesOk() (*map[string]interface{}, bool)`

GetPropertiesOk returns a tuple with the Properties field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperties

`func (o *BraveResult) SetProperties(v map[string]interface{})`

SetProperties sets Properties field to given value.

### HasProperties

`func (o *BraveResult) HasProperties() bool`

HasProperties returns a boolean if a field has been set.

### SetPropertiesNil

`func (o *BraveResult) SetPropertiesNil(b bool)`

 SetPropertiesNil sets the value for Properties to be an explicit nil

### UnsetProperties
`func (o *BraveResult) UnsetProperties()`

UnsetProperties ensures that no value is present for Properties, not even an explicit nil
### GetData

`func (o *BraveResult) GetData() map[string]interface{}`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *BraveResult) GetDataOk() (*map[string]interface{}, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *BraveResult) SetData(v map[string]interface{})`

SetData sets Data field to given value.

### HasData

`func (o *BraveResult) HasData() bool`

HasData returns a boolean if a field has been set.

### SetDataNil

`func (o *BraveResult) SetDataNil(b bool)`

 SetDataNil sets the value for Data to be an explicit nil

### UnsetData
`func (o *BraveResult) UnsetData()`

UnsetData ensures that no value is present for Data, not even an explicit nil
### GetFamilyFriendly

`func (o *BraveResult) GetFamilyFriendly() bool`

GetFamilyFriendly returns the FamilyFriendly field if non-nil, zero value otherwise.

### GetFamilyFriendlyOk

`func (o *BraveResult) GetFamilyFriendlyOk() (*bool, bool)`

GetFamilyFriendlyOk returns a tuple with the FamilyFriendly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyFriendly

`func (o *BraveResult) SetFamilyFriendly(v bool)`

SetFamilyFriendly sets FamilyFriendly field to given value.

### HasFamilyFriendly

`func (o *BraveResult) HasFamilyFriendly() bool`

HasFamilyFriendly returns a boolean if a field has been set.

### SetFamilyFriendlyNil

`func (o *BraveResult) SetFamilyFriendlyNil(b bool)`

 SetFamilyFriendlyNil sets the value for FamilyFriendly to be an explicit nil

### UnsetFamilyFriendly
`func (o *BraveResult) UnsetFamilyFriendly()`

UnsetFamilyFriendly ensures that no value is present for FamilyFriendly, not even an explicit nil
### GetConfidence

`func (o *BraveResult) GetConfidence() string`

GetConfidence returns the Confidence field if non-nil, zero value otherwise.

### GetConfidenceOk

`func (o *BraveResult) GetConfidenceOk() (*string, bool)`

GetConfidenceOk returns a tuple with the Confidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidence

`func (o *BraveResult) SetConfidence(v string)`

SetConfidence sets Confidence field to given value.

### HasConfidence

`func (o *BraveResult) HasConfidence() bool`

HasConfidence returns a boolean if a field has been set.

### SetConfidenceNil

`func (o *BraveResult) SetConfidenceNil(b bool)`

 SetConfidenceNil sets the value for Confidence to be an explicit nil

### UnsetConfidence
`func (o *BraveResult) UnsetConfidence()`

UnsetConfidence ensures that no value is present for Confidence, not even an explicit nil
### GetSource

`func (o *BraveResult) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *BraveResult) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *BraveResult) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *BraveResult) HasSource() bool`

HasSource returns a boolean if a field has been set.

### SetSourceNil

`func (o *BraveResult) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *BraveResult) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


