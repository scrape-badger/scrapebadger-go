# CopilotAskRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | The prompt to send to Copilot (max 2000 characters). | 
**Country** | Pointer to **NullableString** | ISO-3166 alpha-2 country to ask from, e.g. &#39;JP&#39;, &#39;US&#39;, &#39;KR&#39;. Also selects the initial Bing market unless you specify one. | [optional] 
**Market** | Pointer to **NullableString** | Initial Bing market, e.g. &#39;ja-JP&#39;. If Bing&#39;s regional page is missing, Copilot may retry in the same language on the US market. Check the returned &#x60;market&#x60;. Set &#x60;country&#x60;, &#x60;market&#x60; and &#x60;strict_country&#x3D;true&#x60; to require an exact market. | [optional] 
**StrictCountry** | Pointer to **bool** | Keep the request in the specified &#x60;country&#x60; (required). Set &#x60;market&#x60; too to require both. An unavailable country returns an unbilled 503 &#x60;country_unavailable&#x60;. | [optional] [default to false]

## Methods

### NewCopilotAskRequest

`func NewCopilotAskRequest(prompt string, ) *CopilotAskRequest`

NewCopilotAskRequest instantiates a new CopilotAskRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCopilotAskRequestWithDefaults

`func NewCopilotAskRequestWithDefaults() *CopilotAskRequest`

NewCopilotAskRequestWithDefaults instantiates a new CopilotAskRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPrompt

`func (o *CopilotAskRequest) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *CopilotAskRequest) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *CopilotAskRequest) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetCountry

`func (o *CopilotAskRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *CopilotAskRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *CopilotAskRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *CopilotAskRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### SetCountryNil

`func (o *CopilotAskRequest) SetCountryNil(b bool)`

 SetCountryNil sets the value for Country to be an explicit nil

### UnsetCountry
`func (o *CopilotAskRequest) UnsetCountry()`

UnsetCountry ensures that no value is present for Country, not even an explicit nil
### GetMarket

`func (o *CopilotAskRequest) GetMarket() string`

GetMarket returns the Market field if non-nil, zero value otherwise.

### GetMarketOk

`func (o *CopilotAskRequest) GetMarketOk() (*string, bool)`

GetMarketOk returns a tuple with the Market field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarket

`func (o *CopilotAskRequest) SetMarket(v string)`

SetMarket sets Market field to given value.

### HasMarket

`func (o *CopilotAskRequest) HasMarket() bool`

HasMarket returns a boolean if a field has been set.

### SetMarketNil

`func (o *CopilotAskRequest) SetMarketNil(b bool)`

 SetMarketNil sets the value for Market to be an explicit nil

### UnsetMarket
`func (o *CopilotAskRequest) UnsetMarket()`

UnsetMarket ensures that no value is present for Market, not even an explicit nil
### GetStrictCountry

`func (o *CopilotAskRequest) GetStrictCountry() bool`

GetStrictCountry returns the StrictCountry field if non-nil, zero value otherwise.

### GetStrictCountryOk

`func (o *CopilotAskRequest) GetStrictCountryOk() (*bool, bool)`

GetStrictCountryOk returns a tuple with the StrictCountry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStrictCountry

`func (o *CopilotAskRequest) SetStrictCountry(v bool)`

SetStrictCountry sets StrictCountry field to given value.

### HasStrictCountry

`func (o *CopilotAskRequest) HasStrictCountry() bool`

HasStrictCountry returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


