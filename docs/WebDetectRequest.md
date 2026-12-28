# WebDetectRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | The URL to analyze. | 
**Timeout** | Pointer to **int64** | Request timeout in milliseconds. Default: 15000. | [optional] 
**Country** | Pointer to **string** | ISO 3166-1 alpha-2 country code for the proxy exit; the request goes out from an IP in that country (default US). Any alpha-2 code is accepted, with no allow-list. Targeting is country-level, not city-level. If no exit is available in that country the scrape fails (HTTP 200, success&#x3D;false, error&#x3D;fetch_failed) and is not billed; it never falls back to another country. A per-host override that pins a country takes precedence. Measured coverage per proxy tier: https://docs.scrapebadger.com/web-scraping/proxy-countries | [optional] 

## Methods

### NewWebDetectRequest

`func NewWebDetectRequest(url string, ) *WebDetectRequest`

NewWebDetectRequest instantiates a new WebDetectRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebDetectRequestWithDefaults

`func NewWebDetectRequestWithDefaults() *WebDetectRequest`

NewWebDetectRequestWithDefaults instantiates a new WebDetectRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *WebDetectRequest) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *WebDetectRequest) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *WebDetectRequest) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetTimeout

`func (o *WebDetectRequest) GetTimeout() int64`

GetTimeout returns the Timeout field if non-nil, zero value otherwise.

### GetTimeoutOk

`func (o *WebDetectRequest) GetTimeoutOk() (*int64, bool)`

GetTimeoutOk returns a tuple with the Timeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeout

`func (o *WebDetectRequest) SetTimeout(v int64)`

SetTimeout sets Timeout field to given value.

### HasTimeout

`func (o *WebDetectRequest) HasTimeout() bool`

HasTimeout returns a boolean if a field has been set.

### GetCountry

`func (o *WebDetectRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *WebDetectRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *WebDetectRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *WebDetectRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


