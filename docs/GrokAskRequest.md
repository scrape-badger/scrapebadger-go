# GrokAskRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | Prompt to send to Grok (max 4000 characters). | 
**ConversationId** | Pointer to **NullableString** | The &#x60;conversation_id&#x60; of an earlier answer, to continue that conversation. | [optional] 
**Mode** | Pointer to **string** | Assistant mode: auto (answers in fast mode), fast, or expert. expert can answer 503 (not billed) asking you to retry with mode&#x3D;fast. | [optional] [default to "auto"]
**WebSearch** | Pointer to **string** | Web and X search: auto, force, or off. | [optional] [default to "auto"]

## Methods

### NewGrokAskRequest

`func NewGrokAskRequest(prompt string, ) *GrokAskRequest`

NewGrokAskRequest instantiates a new GrokAskRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGrokAskRequestWithDefaults

`func NewGrokAskRequestWithDefaults() *GrokAskRequest`

NewGrokAskRequestWithDefaults instantiates a new GrokAskRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPrompt

`func (o *GrokAskRequest) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *GrokAskRequest) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *GrokAskRequest) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.


### GetConversationId

`func (o *GrokAskRequest) GetConversationId() string`

GetConversationId returns the ConversationId field if non-nil, zero value otherwise.

### GetConversationIdOk

`func (o *GrokAskRequest) GetConversationIdOk() (*string, bool)`

GetConversationIdOk returns a tuple with the ConversationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversationId

`func (o *GrokAskRequest) SetConversationId(v string)`

SetConversationId sets ConversationId field to given value.

### HasConversationId

`func (o *GrokAskRequest) HasConversationId() bool`

HasConversationId returns a boolean if a field has been set.

### SetConversationIdNil

`func (o *GrokAskRequest) SetConversationIdNil(b bool)`

 SetConversationIdNil sets the value for ConversationId to be an explicit nil

### UnsetConversationId
`func (o *GrokAskRequest) UnsetConversationId()`

UnsetConversationId ensures that no value is present for ConversationId, not even an explicit nil
### GetMode

`func (o *GrokAskRequest) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *GrokAskRequest) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *GrokAskRequest) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *GrokAskRequest) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetWebSearch

`func (o *GrokAskRequest) GetWebSearch() string`

GetWebSearch returns the WebSearch field if non-nil, zero value otherwise.

### GetWebSearchOk

`func (o *GrokAskRequest) GetWebSearchOk() (*string, bool)`

GetWebSearchOk returns a tuple with the WebSearch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebSearch

`func (o *GrokAskRequest) SetWebSearch(v string)`

SetWebSearch sets WebSearch field to given value.

### HasWebSearch

`func (o *GrokAskRequest) HasWebSearch() bool`

HasWebSearch returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


