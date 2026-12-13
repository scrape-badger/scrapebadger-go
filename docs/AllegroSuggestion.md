# AllegroSuggestion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CompletionText** | Pointer to **string** |  | [optional] [default to ""]
**ImageSize** | Pointer to **string** |  | [optional] [default to ""]
**ImageAspect** | Pointer to **NullableFloat32** |  | [optional] 
**GroupType** | **string** |  | 
**DisplayType** | **string** |  | 
**Query** | **string** |  | 
**Label** | **string** |  | 
**Image** | **string** |  | 
**Type** | **string** |  | 
**Url** | **string** |  | 

## Methods

### NewAllegroSuggestion

`func NewAllegroSuggestion(groupType string, displayType string, query string, label string, image string, type_ string, url string, ) *AllegroSuggestion`

NewAllegroSuggestion instantiates a new AllegroSuggestion object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllegroSuggestionWithDefaults

`func NewAllegroSuggestionWithDefaults() *AllegroSuggestion`

NewAllegroSuggestionWithDefaults instantiates a new AllegroSuggestion object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCompletionText

`func (o *AllegroSuggestion) GetCompletionText() string`

GetCompletionText returns the CompletionText field if non-nil, zero value otherwise.

### GetCompletionTextOk

`func (o *AllegroSuggestion) GetCompletionTextOk() (*string, bool)`

GetCompletionTextOk returns a tuple with the CompletionText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletionText

`func (o *AllegroSuggestion) SetCompletionText(v string)`

SetCompletionText sets CompletionText field to given value.

### HasCompletionText

`func (o *AllegroSuggestion) HasCompletionText() bool`

HasCompletionText returns a boolean if a field has been set.

### GetImageSize

`func (o *AllegroSuggestion) GetImageSize() string`

GetImageSize returns the ImageSize field if non-nil, zero value otherwise.

### GetImageSizeOk

`func (o *AllegroSuggestion) GetImageSizeOk() (*string, bool)`

GetImageSizeOk returns a tuple with the ImageSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageSize

`func (o *AllegroSuggestion) SetImageSize(v string)`

SetImageSize sets ImageSize field to given value.

### HasImageSize

`func (o *AllegroSuggestion) HasImageSize() bool`

HasImageSize returns a boolean if a field has been set.

### GetImageAspect

`func (o *AllegroSuggestion) GetImageAspect() float32`

GetImageAspect returns the ImageAspect field if non-nil, zero value otherwise.

### GetImageAspectOk

`func (o *AllegroSuggestion) GetImageAspectOk() (*float32, bool)`

GetImageAspectOk returns a tuple with the ImageAspect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageAspect

`func (o *AllegroSuggestion) SetImageAspect(v float32)`

SetImageAspect sets ImageAspect field to given value.

### HasImageAspect

`func (o *AllegroSuggestion) HasImageAspect() bool`

HasImageAspect returns a boolean if a field has been set.

### SetImageAspectNil

`func (o *AllegroSuggestion) SetImageAspectNil(b bool)`

 SetImageAspectNil sets the value for ImageAspect to be an explicit nil

### UnsetImageAspect
`func (o *AllegroSuggestion) UnsetImageAspect()`

UnsetImageAspect ensures that no value is present for ImageAspect, not even an explicit nil
### GetGroupType

`func (o *AllegroSuggestion) GetGroupType() string`

GetGroupType returns the GroupType field if non-nil, zero value otherwise.

### GetGroupTypeOk

`func (o *AllegroSuggestion) GetGroupTypeOk() (*string, bool)`

GetGroupTypeOk returns a tuple with the GroupType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupType

`func (o *AllegroSuggestion) SetGroupType(v string)`

SetGroupType sets GroupType field to given value.


### GetDisplayType

`func (o *AllegroSuggestion) GetDisplayType() string`

GetDisplayType returns the DisplayType field if non-nil, zero value otherwise.

### GetDisplayTypeOk

`func (o *AllegroSuggestion) GetDisplayTypeOk() (*string, bool)`

GetDisplayTypeOk returns a tuple with the DisplayType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayType

`func (o *AllegroSuggestion) SetDisplayType(v string)`

SetDisplayType sets DisplayType field to given value.


### GetQuery

`func (o *AllegroSuggestion) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *AllegroSuggestion) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *AllegroSuggestion) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetLabel

`func (o *AllegroSuggestion) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *AllegroSuggestion) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *AllegroSuggestion) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetImage

`func (o *AllegroSuggestion) GetImage() string`

GetImage returns the Image field if non-nil, zero value otherwise.

### GetImageOk

`func (o *AllegroSuggestion) GetImageOk() (*string, bool)`

GetImageOk returns a tuple with the Image field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImage

`func (o *AllegroSuggestion) SetImage(v string)`

SetImage sets Image field to given value.


### GetType

`func (o *AllegroSuggestion) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AllegroSuggestion) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AllegroSuggestion) SetType(v string)`

SetType sets Type field to given value.


### GetUrl

`func (o *AllegroSuggestion) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *AllegroSuggestion) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *AllegroSuggestion) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


