# ChatGPTAskRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | The prompt to send to ChatGPT (max 4096 characters). | 
**Country** | Pointer to **NullableString** | ISO-3166 alpha-2 country to ask from, e.g. &#39;US&#39;, &#39;GB&#39;, &#39;DE&#39;. | [optional] 
**WebSearch** | Pointer to **string** | auto (let ChatGPT decide) | force (ask it to browse) | off (answer from memory). &#x60;web_search_triggered&#x60; in the response always reports what actually happened. | [optional] [default to "auto"]
**ImageUrl** | Pointer to **NullableString** | Public http(s) URL of an image to attach to the prompt. ChatGPT reads it and answers about it. POST also accepts &#x60;image_base64&#x60;. Exactly one of the two. | [optional] 
**ImageBase64** | Pointer to **NullableString** | The picture to attach, base64-encoded, instead of image_url. | [optional] 

## Methods

### NewChatGPTAskRequest

`func NewChatGPTAskRequest(prompt string, ) *ChatGPTAskRequest`

NewChatGPTAskRequest instantiates a new ChatGPTAskRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChatGPTAskRequestWithDefaults

`func NewChatGPTAskRequestWithDefaults() *ChatGPTAskRequest`

NewChatGPTAskRequestWithDefaults instantiates a new ChatGPTAskRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPrompt

`func (o *ChatGPTAskRequest) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *ChatGPTAskRequest) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *ChatGPTAskRequest) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetCountry

`func (o *ChatGPTAskRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *ChatGPTAskRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *ChatGPTAskRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *ChatGPTAskRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### SetCountryNil

`func (o *ChatGPTAskRequest) SetCountryNil(b bool)`

 SetCountryNil sets the value for Country to be an explicit nil

### UnsetCountry
`func (o *ChatGPTAskRequest) UnsetCountry()`

UnsetCountry ensures that no value is present for Country, not even an explicit nil
### GetWebSearch

`func (o *ChatGPTAskRequest) GetWebSearch() string`

GetWebSearch returns the WebSearch field if non-nil, zero value otherwise.

### GetWebSearchOk

`func (o *ChatGPTAskRequest) GetWebSearchOk() (*string, bool)`

GetWebSearchOk returns a tuple with the WebSearch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebSearch

`func (o *ChatGPTAskRequest) SetWebSearch(v string)`

SetWebSearch sets WebSearch field to given value.

### HasWebSearch

`func (o *ChatGPTAskRequest) HasWebSearch() bool`

HasWebSearch returns a boolean if a field has been set.

### GetImageUrl

`func (o *ChatGPTAskRequest) GetImageUrl() string`

GetImageUrl returns the ImageUrl field if non-nil, zero value otherwise.

### GetImageUrlOk

`func (o *ChatGPTAskRequest) GetImageUrlOk() (*string, bool)`

GetImageUrlOk returns a tuple with the ImageUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageUrl

`func (o *ChatGPTAskRequest) SetImageUrl(v string)`

SetImageUrl sets ImageUrl field to given value.

### HasImageUrl

`func (o *ChatGPTAskRequest) HasImageUrl() bool`

HasImageUrl returns a boolean if a field has been set.

### SetImageUrlNil

`func (o *ChatGPTAskRequest) SetImageUrlNil(b bool)`

 SetImageUrlNil sets the value for ImageUrl to be an explicit nil

### UnsetImageUrl
`func (o *ChatGPTAskRequest) UnsetImageUrl()`

UnsetImageUrl ensures that no value is present for ImageUrl, not even an explicit nil
### GetImageBase64

`func (o *ChatGPTAskRequest) GetImageBase64() string`

GetImageBase64 returns the ImageBase64 field if non-nil, zero value otherwise.

### GetImageBase64Ok

`func (o *ChatGPTAskRequest) GetImageBase64Ok() (*string, bool)`

GetImageBase64Ok returns a tuple with the ImageBase64 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageBase64

`func (o *ChatGPTAskRequest) SetImageBase64(v string)`

SetImageBase64 sets ImageBase64 field to given value.

### HasImageBase64

`func (o *ChatGPTAskRequest) HasImageBase64() bool`

HasImageBase64 returns a boolean if a field has been set.

### SetImageBase64Nil

`func (o *ChatGPTAskRequest) SetImageBase64Nil(b bool)`

 SetImageBase64Nil sets the value for ImageBase64 to be an explicit nil

### UnsetImageBase64
`func (o *ChatGPTAskRequest) UnsetImageBase64()`

UnsetImageBase64 ensures that no value is present for ImageBase64, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


