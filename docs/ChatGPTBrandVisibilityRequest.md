# ChatGPTBrandVisibilityRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | The prompt to ask ChatGPT. | 
**Brand** | **string** | Brand name to look for in the answer. | 
**Domain** | Pointer to **NullableString** | Brand domain, for citation matching. | [optional] 
**Aliases** | Pointer to **[]string** | Other names of the brand to count as mentions. | [optional] 
**Competitors** | Pointer to **[]string** | Competitor brand names to compare with. | [optional] 
**Country** | Pointer to **NullableString** | ISO-3166 alpha-2 country to ask from. | [optional] 
**WebSearch** | Pointer to **string** | auto | force | off | [optional] [default to "force"]

## Methods

### NewChatGPTBrandVisibilityRequest

`func NewChatGPTBrandVisibilityRequest(prompt string, brand string, ) *ChatGPTBrandVisibilityRequest`

NewChatGPTBrandVisibilityRequest instantiates a new ChatGPTBrandVisibilityRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChatGPTBrandVisibilityRequestWithDefaults

`func NewChatGPTBrandVisibilityRequestWithDefaults() *ChatGPTBrandVisibilityRequest`

NewChatGPTBrandVisibilityRequestWithDefaults instantiates a new ChatGPTBrandVisibilityRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPrompt

`func (o *ChatGPTBrandVisibilityRequest) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *ChatGPTBrandVisibilityRequest) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *ChatGPTBrandVisibilityRequest) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetBrand

`func (o *ChatGPTBrandVisibilityRequest) GetBrand() string`

GetBrand returns the Brand field if non-nil, zero value otherwise.

### GetBrandOk

`func (o *ChatGPTBrandVisibilityRequest) GetBrandOk() (*string, bool)`

GetBrandOk returns a tuple with the Brand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrand

`func (o *ChatGPTBrandVisibilityRequest) SetBrand(v string)`

SetBrand sets Brand field to given value.


### GetDomain

`func (o *ChatGPTBrandVisibilityRequest) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *ChatGPTBrandVisibilityRequest) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *ChatGPTBrandVisibilityRequest) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *ChatGPTBrandVisibilityRequest) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### SetDomainNil

`func (o *ChatGPTBrandVisibilityRequest) SetDomainNil(b bool)`

 SetDomainNil sets the value for Domain to be an explicit nil

### UnsetDomain
`func (o *ChatGPTBrandVisibilityRequest) UnsetDomain()`

UnsetDomain ensures that no value is present for Domain, not even an explicit nil
### GetAliases

`func (o *ChatGPTBrandVisibilityRequest) GetAliases() []string`

GetAliases returns the Aliases field if non-nil, zero value otherwise.

### GetAliasesOk

`func (o *ChatGPTBrandVisibilityRequest) GetAliasesOk() (*[]string, bool)`

GetAliasesOk returns a tuple with the Aliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAliases

`func (o *ChatGPTBrandVisibilityRequest) SetAliases(v []string)`

SetAliases sets Aliases field to given value.

### HasAliases

`func (o *ChatGPTBrandVisibilityRequest) HasAliases() bool`

HasAliases returns a boolean if a field has been set.

### SetAliasesNil

`func (o *ChatGPTBrandVisibilityRequest) SetAliasesNil(b bool)`

 SetAliasesNil sets the value for Aliases to be an explicit nil

### UnsetAliases
`func (o *ChatGPTBrandVisibilityRequest) UnsetAliases()`

UnsetAliases ensures that no value is present for Aliases, not even an explicit nil
### GetCompetitors

`func (o *ChatGPTBrandVisibilityRequest) GetCompetitors() []string`

GetCompetitors returns the Competitors field if non-nil, zero value otherwise.

### GetCompetitorsOk

`func (o *ChatGPTBrandVisibilityRequest) GetCompetitorsOk() (*[]string, bool)`

GetCompetitorsOk returns a tuple with the Competitors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitors

`func (o *ChatGPTBrandVisibilityRequest) SetCompetitors(v []string)`

SetCompetitors sets Competitors field to given value.

### HasCompetitors

`func (o *ChatGPTBrandVisibilityRequest) HasCompetitors() bool`

HasCompetitors returns a boolean if a field has been set.

### SetCompetitorsNil

`func (o *ChatGPTBrandVisibilityRequest) SetCompetitorsNil(b bool)`

 SetCompetitorsNil sets the value for Competitors to be an explicit nil

### UnsetCompetitors
`func (o *ChatGPTBrandVisibilityRequest) UnsetCompetitors()`

UnsetCompetitors ensures that no value is present for Competitors, not even an explicit nil
### GetCountry

`func (o *ChatGPTBrandVisibilityRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *ChatGPTBrandVisibilityRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *ChatGPTBrandVisibilityRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *ChatGPTBrandVisibilityRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### SetCountryNil

`func (o *ChatGPTBrandVisibilityRequest) SetCountryNil(b bool)`

 SetCountryNil sets the value for Country to be an explicit nil

### UnsetCountry
`func (o *ChatGPTBrandVisibilityRequest) UnsetCountry()`

UnsetCountry ensures that no value is present for Country, not even an explicit nil
### GetWebSearch

`func (o *ChatGPTBrandVisibilityRequest) GetWebSearch() string`

GetWebSearch returns the WebSearch field if non-nil, zero value otherwise.

### GetWebSearchOk

`func (o *ChatGPTBrandVisibilityRequest) GetWebSearchOk() (*string, bool)`

GetWebSearchOk returns a tuple with the WebSearch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebSearch

`func (o *ChatGPTBrandVisibilityRequest) SetWebSearch(v string)`

SetWebSearch sets WebSearch field to given value.

### HasWebSearch

`func (o *ChatGPTBrandVisibilityRequest) HasWebSearch() bool`

HasWebSearch returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


