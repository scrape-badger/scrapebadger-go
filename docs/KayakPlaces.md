# KayakPlaces

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | **string** |  | 
**Places** | [**[]KayakPlace**](KayakPlace.md) |  | 

## Methods

### NewKayakPlaces

`func NewKayakPlaces(query string, places []KayakPlace, ) *KayakPlaces`

NewKayakPlaces instantiates a new KayakPlaces object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakPlacesWithDefaults

`func NewKayakPlacesWithDefaults() *KayakPlaces`

NewKayakPlacesWithDefaults instantiates a new KayakPlaces object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQuery

`func (o *KayakPlaces) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *KayakPlaces) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *KayakPlaces) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetPlaces

`func (o *KayakPlaces) GetPlaces() []KayakPlace`

GetPlaces returns the Places field if non-nil, zero value otherwise.

### GetPlacesOk

`func (o *KayakPlaces) GetPlacesOk() (*[]KayakPlace, bool)`

GetPlacesOk returns a tuple with the Places field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaces

`func (o *KayakPlaces) SetPlaces(v []KayakPlace)`

SetPlaces sets Places field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


