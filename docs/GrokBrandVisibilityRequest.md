# GrokBrandVisibilityRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | Buyer or category prompt to send to Grok. | 
**Brand** | **string** | Brand name to measure. | 
**Competitors** | Pointer to **[]string** | Competitor brand names. | [optional] 
**BrandDomain** | Pointer to **NullableString** | Brand domain for citation rank. | [optional] 
**Mode** | Pointer to **string** | Assistant mode: auto (answers in fast mode), fast, or expert. expert can answer 503 (not billed) asking you to retry with mode&#x3D;fast. | [optional] [default to "auto"]
**WebSearch** | Pointer to **string** | Web and X search mode. | [optional] [default to "force"]

## Methods

### NewGrokBrandVisibilityRequest

`func NewGrokBrandVisibilityRequest(prompt string, brand string, ) *GrokBrandVisibilityRequest`

NewGrokBrandVisibilityRequest instantiates a new GrokBrandVisibilityRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGrokBrandVisibilityRequestWithDefaults

`func NewGrokBrandVisibilityRequestWithDefaults() *GrokBrandVisibilityRequest`

NewGrokBrandVisibilityRequestWithDefaults instantiates a new GrokBrandVisibilityRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPrompt

`func (o *GrokBrandVisibilityRequest) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *GrokBrandVisibilityRequest) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *GrokBrandVisibilityRequest) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetBrand

`func (o *GrokBrandVisibilityRequest) GetBrand() string`

GetBrand returns the Brand field if non-nil, zero value otherwise.

### GetBrandOk

`func (o *GrokBrandVisibilityRequest) GetBrandOk() (*string, bool)`

GetBrandOk returns a tuple with the Brand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrand

`func (o *GrokBrandVisibilityRequest) SetBrand(v string)`

SetBrand sets Brand field to given value.


### GetCompetitors

`func (o *GrokBrandVisibilityRequest) GetCompetitors() []string`

GetCompetitors returns the Competitors field if non-nil, zero value otherwise.

### GetCompetitorsOk

`func (o *GrokBrandVisibilityRequest) GetCompetitorsOk() (*[]string, bool)`

GetCompetitorsOk returns a tuple with the Competitors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitors

`func (o *GrokBrandVisibilityRequest) SetCompetitors(v []string)`

SetCompetitors sets Competitors field to given value.

### HasCompetitors

`func (o *GrokBrandVisibilityRequest) HasCompetitors() bool`

HasCompetitors returns a boolean if a field has been set.

### GetBrandDomain

`func (o *GrokBrandVisibilityRequest) GetBrandDomain() string`

GetBrandDomain returns the BrandDomain field if non-nil, zero value otherwise.

### GetBrandDomainOk

`func (o *GrokBrandVisibilityRequest) GetBrandDomainOk() (*string, bool)`

GetBrandDomainOk returns a tuple with the BrandDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandDomain

`func (o *GrokBrandVisibilityRequest) SetBrandDomain(v string)`

SetBrandDomain sets BrandDomain field to given value.

### HasBrandDomain

`func (o *GrokBrandVisibilityRequest) HasBrandDomain() bool`

HasBrandDomain returns a boolean if a field has been set.

### SetBrandDomainNil

`func (o *GrokBrandVisibilityRequest) SetBrandDomainNil(b bool)`

 SetBrandDomainNil sets the value for BrandDomain to be an explicit nil

### UnsetBrandDomain
`func (o *GrokBrandVisibilityRequest) UnsetBrandDomain()`

UnsetBrandDomain ensures that no value is present for BrandDomain, not even an explicit nil
### GetMode

`func (o *GrokBrandVisibilityRequest) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *GrokBrandVisibilityRequest) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *GrokBrandVisibilityRequest) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *GrokBrandVisibilityRequest) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetWebSearch

`func (o *GrokBrandVisibilityRequest) GetWebSearch() string`

GetWebSearch returns the WebSearch field if non-nil, zero value otherwise.

### GetWebSearchOk

`func (o *GrokBrandVisibilityRequest) GetWebSearchOk() (*string, bool)`

GetWebSearchOk returns a tuple with the WebSearch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebSearch

`func (o *GrokBrandVisibilityRequest) SetWebSearch(v string)`

SetWebSearch sets WebSearch field to given value.

### HasWebSearch

`func (o *GrokBrandVisibilityRequest) HasWebSearch() bool`

HasWebSearch returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


