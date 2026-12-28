# MetaAIAskRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | The prompt to send to Meta AI (max 4000 characters). | 
**Country** | Pointer to **NullableString** | ISO-3166 alpha-2 country to ask from, e.g. &#39;US&#39;, &#39;GB&#39;, &#39;DE&#39;. | [optional] 

## Methods

### NewMetaAIAskRequest

`func NewMetaAIAskRequest(prompt string, ) *MetaAIAskRequest`

NewMetaAIAskRequest instantiates a new MetaAIAskRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMetaAIAskRequestWithDefaults

`func NewMetaAIAskRequestWithDefaults() *MetaAIAskRequest`

NewMetaAIAskRequestWithDefaults instantiates a new MetaAIAskRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPrompt

`func (o *MetaAIAskRequest) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *MetaAIAskRequest) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *MetaAIAskRequest) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetCountry

`func (o *MetaAIAskRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *MetaAIAskRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *MetaAIAskRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *MetaAIAskRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### SetCountryNil

`func (o *MetaAIAskRequest) SetCountryNil(b bool)`

 SetCountryNil sets the value for Country to be an explicit nil

### UnsetCountry
`func (o *MetaAIAskRequest) UnsetCountry()`

UnsetCountry ensures that no value is present for Country, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


