# GoogleResolveRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Link** | Pointer to **NullableString** | On a resolved row: the result&#39;s own URL. On any other row: the &#x60;link&#x60; that was sent, if any. | [optional] 
**LinkToken** | Pointer to **NullableString** | Absent on a resolved row. On a row that is not ready: the token to send next time. It can differ from the one sent, so keep the latest. On a failed row: the token that was sent. | [optional] 
**RetryAfterSeconds** | Pointer to **NullableInt64** | Set on a row that is not ready: how many seconds to wait before sending its &#x60;link_token&#x60; again. At least 1. | [optional] 
**Error** | Pointer to **NullableString** | Set on a failed row: why the link will not resolve. Do not send this &#x60;link_token&#x60; again. | [optional] 

## Methods

### NewGoogleResolveRow

`func NewGoogleResolveRow() *GoogleResolveRow`

NewGoogleResolveRow instantiates a new GoogleResolveRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGoogleResolveRowWithDefaults

`func NewGoogleResolveRowWithDefaults() *GoogleResolveRow`

NewGoogleResolveRowWithDefaults instantiates a new GoogleResolveRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLink

`func (o *GoogleResolveRow) GetLink() string`

GetLink returns the Link field if non-nil, zero value otherwise.

### GetLinkOk

`func (o *GoogleResolveRow) GetLinkOk() (*string, bool)`

GetLinkOk returns a tuple with the Link field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLink

`func (o *GoogleResolveRow) SetLink(v string)`

SetLink sets Link field to given value.

### HasLink

`func (o *GoogleResolveRow) HasLink() bool`

HasLink returns a boolean if a field has been set.

### SetLinkNil

`func (o *GoogleResolveRow) SetLinkNil(b bool)`

 SetLinkNil sets the value for Link to be an explicit nil

### UnsetLink
`func (o *GoogleResolveRow) UnsetLink()`

UnsetLink ensures that no value is present for Link, not even an explicit nil
### GetLinkToken

`func (o *GoogleResolveRow) GetLinkToken() string`

GetLinkToken returns the LinkToken field if non-nil, zero value otherwise.

### GetLinkTokenOk

`func (o *GoogleResolveRow) GetLinkTokenOk() (*string, bool)`

GetLinkTokenOk returns a tuple with the LinkToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinkToken

`func (o *GoogleResolveRow) SetLinkToken(v string)`

SetLinkToken sets LinkToken field to given value.

### HasLinkToken

`func (o *GoogleResolveRow) HasLinkToken() bool`

HasLinkToken returns a boolean if a field has been set.

### SetLinkTokenNil

`func (o *GoogleResolveRow) SetLinkTokenNil(b bool)`

 SetLinkTokenNil sets the value for LinkToken to be an explicit nil

### UnsetLinkToken
`func (o *GoogleResolveRow) UnsetLinkToken()`

UnsetLinkToken ensures that no value is present for LinkToken, not even an explicit nil
### GetRetryAfterSeconds

`func (o *GoogleResolveRow) GetRetryAfterSeconds() int64`

GetRetryAfterSeconds returns the RetryAfterSeconds field if non-nil, zero value otherwise.

### GetRetryAfterSecondsOk

`func (o *GoogleResolveRow) GetRetryAfterSecondsOk() (*int64, bool)`

GetRetryAfterSecondsOk returns a tuple with the RetryAfterSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryAfterSeconds

`func (o *GoogleResolveRow) SetRetryAfterSeconds(v int64)`

SetRetryAfterSeconds sets RetryAfterSeconds field to given value.

### HasRetryAfterSeconds

`func (o *GoogleResolveRow) HasRetryAfterSeconds() bool`

HasRetryAfterSeconds returns a boolean if a field has been set.

### SetRetryAfterSecondsNil

`func (o *GoogleResolveRow) SetRetryAfterSecondsNil(b bool)`

 SetRetryAfterSecondsNil sets the value for RetryAfterSeconds to be an explicit nil

### UnsetRetryAfterSeconds
`func (o *GoogleResolveRow) UnsetRetryAfterSeconds()`

UnsetRetryAfterSeconds ensures that no value is present for RetryAfterSeconds, not even an explicit nil
### GetError

`func (o *GoogleResolveRow) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GoogleResolveRow) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GoogleResolveRow) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *GoogleResolveRow) HasError() bool`

HasError returns a boolean if a field has been set.

### SetErrorNil

`func (o *GoogleResolveRow) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *GoogleResolveRow) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


