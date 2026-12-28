# GeminiBrandVisibilityRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | The prompt to ask Gemini. | 
**Brand** | **string** | Brand name to look for in the answer. | 
**Domain** | Pointer to **NullableString** | Brand domain, for citation matching. | [optional] 
**Aliases** | Pointer to **[]string** | Other names of the brand to count as mentions. | [optional] 
**Competitors** | Pointer to **[]string** | Competitor brand names to compare with. | [optional] 
**Country** | Pointer to **NullableString** | ISO-3166 alpha-2 country to ask from. | [optional] 
**WebSearch** | Pointer to **string** | auto | force | off | [optional] [default to "force"]

## Methods

### NewGeminiBrandVisibilityRequest

`func NewGeminiBrandVisibilityRequest(prompt string, brand string, ) *GeminiBrandVisibilityRequest`

NewGeminiBrandVisibilityRequest instantiates a new GeminiBrandVisibilityRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGeminiBrandVisibilityRequestWithDefaults

`func NewGeminiBrandVisibilityRequestWithDefaults() *GeminiBrandVisibilityRequest`

NewGeminiBrandVisibilityRequestWithDefaults instantiates a new GeminiBrandVisibilityRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPrompt

`func (o *GeminiBrandVisibilityRequest) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *GeminiBrandVisibilityRequest) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *GeminiBrandVisibilityRequest) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetBrand

`func (o *GeminiBrandVisibilityRequest) GetBrand() string`

GetBrand returns the Brand field if non-nil, zero value otherwise.

### GetBrandOk

`func (o *GeminiBrandVisibilityRequest) GetBrandOk() (*string, bool)`

GetBrandOk returns a tuple with the Brand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrand

`func (o *GeminiBrandVisibilityRequest) SetBrand(v string)`

SetBrand sets Brand field to given value.


### GetDomain

`func (o *GeminiBrandVisibilityRequest) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *GeminiBrandVisibilityRequest) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *GeminiBrandVisibilityRequest) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *GeminiBrandVisibilityRequest) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### SetDomainNil

`func (o *GeminiBrandVisibilityRequest) SetDomainNil(b bool)`

 SetDomainNil sets the value for Domain to be an explicit nil

### UnsetDomain
`func (o *GeminiBrandVisibilityRequest) UnsetDomain()`

UnsetDomain ensures that no value is present for Domain, not even an explicit nil
### GetAliases

`func (o *GeminiBrandVisibilityRequest) GetAliases() []string`

GetAliases returns the Aliases field if non-nil, zero value otherwise.

### GetAliasesOk

`func (o *GeminiBrandVisibilityRequest) GetAliasesOk() (*[]string, bool)`

GetAliasesOk returns a tuple with the Aliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAliases

`func (o *GeminiBrandVisibilityRequest) SetAliases(v []string)`

SetAliases sets Aliases field to given value.

### HasAliases

`func (o *GeminiBrandVisibilityRequest) HasAliases() bool`

HasAliases returns a boolean if a field has been set.

### SetAliasesNil

`func (o *GeminiBrandVisibilityRequest) SetAliasesNil(b bool)`

 SetAliasesNil sets the value for Aliases to be an explicit nil

### UnsetAliases
`func (o *GeminiBrandVisibilityRequest) UnsetAliases()`

UnsetAliases ensures that no value is present for Aliases, not even an explicit nil
### GetCompetitors

`func (o *GeminiBrandVisibilityRequest) GetCompetitors() []string`

GetCompetitors returns the Competitors field if non-nil, zero value otherwise.

### GetCompetitorsOk

`func (o *GeminiBrandVisibilityRequest) GetCompetitorsOk() (*[]string, bool)`

GetCompetitorsOk returns a tuple with the Competitors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitors

`func (o *GeminiBrandVisibilityRequest) SetCompetitors(v []string)`

SetCompetitors sets Competitors field to given value.

### HasCompetitors

`func (o *GeminiBrandVisibilityRequest) HasCompetitors() bool`

HasCompetitors returns a boolean if a field has been set.

### SetCompetitorsNil

`func (o *GeminiBrandVisibilityRequest) SetCompetitorsNil(b bool)`

 SetCompetitorsNil sets the value for Competitors to be an explicit nil

### UnsetCompetitors
`func (o *GeminiBrandVisibilityRequest) UnsetCompetitors()`

UnsetCompetitors ensures that no value is present for Competitors, not even an explicit nil
### GetCountry

`func (o *GeminiBrandVisibilityRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *GeminiBrandVisibilityRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *GeminiBrandVisibilityRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *GeminiBrandVisibilityRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### SetCountryNil

`func (o *GeminiBrandVisibilityRequest) SetCountryNil(b bool)`

 SetCountryNil sets the value for Country to be an explicit nil

### UnsetCountry
`func (o *GeminiBrandVisibilityRequest) UnsetCountry()`

UnsetCountry ensures that no value is present for Country, not even an explicit nil
### GetWebSearch

`func (o *GeminiBrandVisibilityRequest) GetWebSearch() string`

GetWebSearch returns the WebSearch field if non-nil, zero value otherwise.

### GetWebSearchOk

`func (o *GeminiBrandVisibilityRequest) GetWebSearchOk() (*string, bool)`

GetWebSearchOk returns a tuple with the WebSearch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebSearch

`func (o *GeminiBrandVisibilityRequest) SetWebSearch(v string)`

SetWebSearch sets WebSearch field to given value.

### HasWebSearch

`func (o *GeminiBrandVisibilityRequest) HasWebSearch() bool`

HasWebSearch returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


