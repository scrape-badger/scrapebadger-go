# WebPreset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Host** | **string** | The host the preset is for. | 
**Mode** | **string** | none: no preset. recommended: your own parameters win over it. enforced: the settings in locked always apply. | 
**Locked** | **[]string** | The groups of settings a request cannot change on this host. | 
**Preset** | [**NullableWebPresetSettings**](WebPresetSettings.md) | The recommended settings, or null when there is no preset. | 
**Rendering** | Pointer to [**NullableWebPresetSettings**](WebPresetSettings.md) | What a request that renders runs on instead, on a host whose preset is a plain request; null when nothing special is known. | [optional] 
**SuccessRate** | **NullableFloat64** | Share of recent requests with this preset that returned the page (0 to 1), or null when there were too few. | 
**Requests** | **int64** | How many recent requests success_rate is over; 0 when it is null. | 

## Methods

### NewWebPreset

`func NewWebPreset(host string, mode string, locked []string, preset NullableWebPresetSettings, successRate NullableFloat64, requests int64, ) *WebPreset`

NewWebPreset instantiates a new WebPreset object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebPresetWithDefaults

`func NewWebPresetWithDefaults() *WebPreset`

NewWebPresetWithDefaults instantiates a new WebPreset object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHost

`func (o *WebPreset) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *WebPreset) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *WebPreset) SetHost(v string)`

SetHost sets Host field to given value.


### GetMode

`func (o *WebPreset) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *WebPreset) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *WebPreset) SetMode(v string)`

SetMode sets Mode field to given value.


### GetLocked

`func (o *WebPreset) GetLocked() []string`

GetLocked returns the Locked field if non-nil, zero value otherwise.

### GetLockedOk

`func (o *WebPreset) GetLockedOk() (*[]string, bool)`

GetLockedOk returns a tuple with the Locked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocked

`func (o *WebPreset) SetLocked(v []string)`

SetLocked sets Locked field to given value.


### GetPreset

`func (o *WebPreset) GetPreset() WebPresetSettings`

GetPreset returns the Preset field if non-nil, zero value otherwise.

### GetPresetOk

`func (o *WebPreset) GetPresetOk() (*WebPresetSettings, bool)`

GetPresetOk returns a tuple with the Preset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreset

`func (o *WebPreset) SetPreset(v WebPresetSettings)`

SetPreset sets Preset field to given value.


### SetPresetNil

`func (o *WebPreset) SetPresetNil(b bool)`

 SetPresetNil sets the value for Preset to be an explicit nil

### UnsetPreset
`func (o *WebPreset) UnsetPreset()`

UnsetPreset ensures that no value is present for Preset, not even an explicit nil
### GetRendering

`func (o *WebPreset) GetRendering() WebPresetSettings`

GetRendering returns the Rendering field if non-nil, zero value otherwise.

### GetRenderingOk

`func (o *WebPreset) GetRenderingOk() (*WebPresetSettings, bool)`

GetRenderingOk returns a tuple with the Rendering field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRendering

`func (o *WebPreset) SetRendering(v WebPresetSettings)`

SetRendering sets Rendering field to given value.

### HasRendering

`func (o *WebPreset) HasRendering() bool`

HasRendering returns a boolean if a field has been set.

### SetRenderingNil

`func (o *WebPreset) SetRenderingNil(b bool)`

 SetRenderingNil sets the value for Rendering to be an explicit nil

### UnsetRendering
`func (o *WebPreset) UnsetRendering()`

UnsetRendering ensures that no value is present for Rendering, not even an explicit nil
### GetSuccessRate

`func (o *WebPreset) GetSuccessRate() float64`

GetSuccessRate returns the SuccessRate field if non-nil, zero value otherwise.

### GetSuccessRateOk

`func (o *WebPreset) GetSuccessRateOk() (*float64, bool)`

GetSuccessRateOk returns a tuple with the SuccessRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessRate

`func (o *WebPreset) SetSuccessRate(v float64)`

SetSuccessRate sets SuccessRate field to given value.


### SetSuccessRateNil

`func (o *WebPreset) SetSuccessRateNil(b bool)`

 SetSuccessRateNil sets the value for SuccessRate to be an explicit nil

### UnsetSuccessRate
`func (o *WebPreset) UnsetSuccessRate()`

UnsetSuccessRate ensures that no value is present for SuccessRate, not even an explicit nil
### GetRequests

`func (o *WebPreset) GetRequests() int64`

GetRequests returns the Requests field if non-nil, zero value otherwise.

### GetRequestsOk

`func (o *WebPreset) GetRequestsOk() (*int64, bool)`

GetRequestsOk returns a tuple with the Requests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequests

`func (o *WebPreset) SetRequests(v int64)`

SetRequests sets Requests field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


