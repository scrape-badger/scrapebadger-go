# WebPresetSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Engine** | **string** | http is a plain request; browser renders the page. | 
**ProxyTier** | **string** | Proxy tier. | 
**Country** | **NullableString** | ISO 3166-1 alpha-2 proxy country, or null when any works. | 
**AntiBot** | **bool** | Whether anti-bot bypass is on. | 
**Credits** | **int64** | What a plain request with these settings usually costs. | 

## Methods

### NewWebPresetSettings

`func NewWebPresetSettings(engine string, proxyTier string, country NullableString, antiBot bool, credits int64, ) *WebPresetSettings`

NewWebPresetSettings instantiates a new WebPresetSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebPresetSettingsWithDefaults

`func NewWebPresetSettingsWithDefaults() *WebPresetSettings`

NewWebPresetSettingsWithDefaults instantiates a new WebPresetSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEngine

`func (o *WebPresetSettings) GetEngine() string`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *WebPresetSettings) GetEngineOk() (*string, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *WebPresetSettings) SetEngine(v string)`

SetEngine sets Engine field to given value.


### GetProxyTier

`func (o *WebPresetSettings) GetProxyTier() string`

GetProxyTier returns the ProxyTier field if non-nil, zero value otherwise.

### GetProxyTierOk

`func (o *WebPresetSettings) GetProxyTierOk() (*string, bool)`

GetProxyTierOk returns a tuple with the ProxyTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProxyTier

`func (o *WebPresetSettings) SetProxyTier(v string)`

SetProxyTier sets ProxyTier field to given value.


### GetCountry

`func (o *WebPresetSettings) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *WebPresetSettings) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *WebPresetSettings) SetCountry(v string)`

SetCountry sets Country field to given value.


### SetCountryNil

`func (o *WebPresetSettings) SetCountryNil(b bool)`

 SetCountryNil sets the value for Country to be an explicit nil

### UnsetCountry
`func (o *WebPresetSettings) UnsetCountry()`

UnsetCountry ensures that no value is present for Country, not even an explicit nil
### GetAntiBot

`func (o *WebPresetSettings) GetAntiBot() bool`

GetAntiBot returns the AntiBot field if non-nil, zero value otherwise.

### GetAntiBotOk

`func (o *WebPresetSettings) GetAntiBotOk() (*bool, bool)`

GetAntiBotOk returns a tuple with the AntiBot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntiBot

`func (o *WebPresetSettings) SetAntiBot(v bool)`

SetAntiBot sets AntiBot field to given value.


### GetCredits

`func (o *WebPresetSettings) GetCredits() int64`

GetCredits returns the Credits field if non-nil, zero value otherwise.

### GetCreditsOk

`func (o *WebPresetSettings) GetCreditsOk() (*int64, bool)`

GetCreditsOk returns a tuple with the Credits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredits

`func (o *WebPresetSettings) SetCredits(v int64)`

SetCredits sets Credits field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


