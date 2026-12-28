# CopilotBrandVisibilityRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | The prompt to ask Copilot. | 
**Brand** | **string** | Brand name to look for in the answer. | 
**Domain** | Pointer to **NullableString** | Brand domain, for citation matching. | [optional] 
**Aliases** | Pointer to **[]string** | Other names of the brand to count as mentions. | [optional] 
**Competitors** | Pointer to **[]string** | Competitor brand names to compare with. | [optional] 
**Country** | Pointer to **NullableString** | ISO-3166 alpha-2 country to ask from, e.g. &#39;JP&#39;, &#39;US&#39;, &#39;KR&#39;. Also selects the initial Bing market unless you specify one. | [optional] 
**Market** | Pointer to **NullableString** | Initial Bing market, e.g. &#39;ja-JP&#39;. If Bing&#39;s regional page is missing, Copilot may retry in the same language on the US market. Check the returned &#x60;market&#x60;. Set &#x60;country&#x60;, &#x60;market&#x60; and &#x60;strict_country&#x3D;true&#x60; to require an exact market. | [optional] 
**StrictCountry** | Pointer to **bool** | Keep the request in the specified &#x60;country&#x60; (required). Set &#x60;market&#x60; too to require both. An unavailable country returns an unbilled 503 &#x60;country_unavailable&#x60;. | [optional] [default to false]

## Methods

### NewCopilotBrandVisibilityRequest

`func NewCopilotBrandVisibilityRequest(prompt string, brand string, ) *CopilotBrandVisibilityRequest`

NewCopilotBrandVisibilityRequest instantiates a new CopilotBrandVisibilityRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCopilotBrandVisibilityRequestWithDefaults

`func NewCopilotBrandVisibilityRequestWithDefaults() *CopilotBrandVisibilityRequest`

NewCopilotBrandVisibilityRequestWithDefaults instantiates a new CopilotBrandVisibilityRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPrompt

`func (o *CopilotBrandVisibilityRequest) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *CopilotBrandVisibilityRequest) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *CopilotBrandVisibilityRequest) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetBrand

`func (o *CopilotBrandVisibilityRequest) GetBrand() string`

GetBrand returns the Brand field if non-nil, zero value otherwise.

### GetBrandOk

`func (o *CopilotBrandVisibilityRequest) GetBrandOk() (*string, bool)`

GetBrandOk returns a tuple with the Brand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrand

`func (o *CopilotBrandVisibilityRequest) SetBrand(v string)`

SetBrand sets Brand field to given value.


### GetDomain

`func (o *CopilotBrandVisibilityRequest) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *CopilotBrandVisibilityRequest) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *CopilotBrandVisibilityRequest) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *CopilotBrandVisibilityRequest) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### SetDomainNil

`func (o *CopilotBrandVisibilityRequest) SetDomainNil(b bool)`

 SetDomainNil sets the value for Domain to be an explicit nil

### UnsetDomain
`func (o *CopilotBrandVisibilityRequest) UnsetDomain()`

UnsetDomain ensures that no value is present for Domain, not even an explicit nil
### GetAliases

`func (o *CopilotBrandVisibilityRequest) GetAliases() []string`

GetAliases returns the Aliases field if non-nil, zero value otherwise.

### GetAliasesOk

`func (o *CopilotBrandVisibilityRequest) GetAliasesOk() (*[]string, bool)`

GetAliasesOk returns a tuple with the Aliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAliases

`func (o *CopilotBrandVisibilityRequest) SetAliases(v []string)`

SetAliases sets Aliases field to given value.

### HasAliases

`func (o *CopilotBrandVisibilityRequest) HasAliases() bool`

HasAliases returns a boolean if a field has been set.

### SetAliasesNil

`func (o *CopilotBrandVisibilityRequest) SetAliasesNil(b bool)`

 SetAliasesNil sets the value for Aliases to be an explicit nil

### UnsetAliases
`func (o *CopilotBrandVisibilityRequest) UnsetAliases()`

UnsetAliases ensures that no value is present for Aliases, not even an explicit nil
### GetCompetitors

`func (o *CopilotBrandVisibilityRequest) GetCompetitors() []string`

GetCompetitors returns the Competitors field if non-nil, zero value otherwise.

### GetCompetitorsOk

`func (o *CopilotBrandVisibilityRequest) GetCompetitorsOk() (*[]string, bool)`

GetCompetitorsOk returns a tuple with the Competitors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitors

`func (o *CopilotBrandVisibilityRequest) SetCompetitors(v []string)`

SetCompetitors sets Competitors field to given value.

### HasCompetitors

`func (o *CopilotBrandVisibilityRequest) HasCompetitors() bool`

HasCompetitors returns a boolean if a field has been set.

### SetCompetitorsNil

`func (o *CopilotBrandVisibilityRequest) SetCompetitorsNil(b bool)`

 SetCompetitorsNil sets the value for Competitors to be an explicit nil

### UnsetCompetitors
`func (o *CopilotBrandVisibilityRequest) UnsetCompetitors()`

UnsetCompetitors ensures that no value is present for Competitors, not even an explicit nil
### GetCountry

`func (o *CopilotBrandVisibilityRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *CopilotBrandVisibilityRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *CopilotBrandVisibilityRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *CopilotBrandVisibilityRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### SetCountryNil

`func (o *CopilotBrandVisibilityRequest) SetCountryNil(b bool)`

 SetCountryNil sets the value for Country to be an explicit nil

### UnsetCountry
`func (o *CopilotBrandVisibilityRequest) UnsetCountry()`

UnsetCountry ensures that no value is present for Country, not even an explicit nil
### GetMarket

`func (o *CopilotBrandVisibilityRequest) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *CopilotBrandVisibilityRequest) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *CopilotBrandVisibilityRequest) SetMarket(v string)`

SetMarket sets Market field to given value.

### HasMarket

`func (o *CopilotBrandVisibilityRequest) HasMarket() bool`

HasMarket returns a boolean if a field has been set.

### SetMarketNil

`func (o *CopilotBrandVisibilityRequest) SetMarketNil(b bool)`

 SetMarketNil sets the value for Market to be an explicit nil

### UnsetMarket
`func (o *CopilotBrandVisibilityRequest) UnsetMarket()`

UnsetMarket ensures that no value is present for Market, not even an explicit nil
### GetStrictCountry

`func (o *CopilotBrandVisibilityRequest) GetStrictCountry() bool`

GetStrictCountry returns the StrictCountry field if non-nil, zero value otherwise.

### GetStrictCountryOk

`func (o *CopilotBrandVisibilityRequest) GetStrictCountryOk() (*bool, bool)`

GetStrictCountryOk returns a tuple with the StrictCountry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStrictCountry

`func (o *CopilotBrandVisibilityRequest) SetStrictCountry(v bool)`

SetStrictCountry sets StrictCountry field to given value.

### HasStrictCountry

`func (o *CopilotBrandVisibilityRequest) HasStrictCountry() bool`

HasStrictCountry returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


