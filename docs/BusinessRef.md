# BusinessRef

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Domain** | **string** |  | 
**TrustpilotUrl** | **string** |  | 
**TrustScore** | Pointer to **NullableFloat32** |  | [optional] 
**Stars** | Pointer to **NullableFloat32** |  | [optional] 
**ReviewCount** | Pointer to **NullableInt32** |  | [optional] 

## Methods

### NewBusinessRef

`func NewBusinessRef(id string, name string, domain string, trustpilotUrl string, ) *BusinessRef`

NewBusinessRef instantiates a new BusinessRef object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBusinessRefWithDefaults

`func NewBusinessRefWithDefaults() *BusinessRef`

NewBusinessRefWithDefaults instantiates a new BusinessRef object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BusinessRef) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BusinessRef) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BusinessRef) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *BusinessRef) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BusinessRef) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BusinessRef) SetName(v string)`

SetName sets Name field to given value.


### GetDomain

`func (o *BusinessRef) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *BusinessRef) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *BusinessRef) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetTrustpilotUrl

`func (o *BusinessRef) GetTrustpilotUrl() string`

GetTrustpilotUrl returns the TrustpilotUrl field if non-nil, zero value otherwise.

### GetTrustpilotUrlOk

`func (o *BusinessRef) GetTrustpilotUrlOk() (*string, bool)`

GetTrustpilotUrlOk returns a tuple with the TrustpilotUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustpilotUrl

`func (o *BusinessRef) SetTrustpilotUrl(v string)`

SetTrustpilotUrl sets TrustpilotUrl field to given value.


### GetTrustScore

`func (o *BusinessRef) GetTrustScore() float32`

GetTrustScore returns the TrustScore field if non-nil, zero value otherwise.

### GetTrustScoreOk

`func (o *BusinessRef) GetTrustScoreOk() (*float32, bool)`

GetTrustScoreOk returns a tuple with the TrustScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustScore

`func (o *BusinessRef) SetTrustScore(v float32)`

SetTrustScore sets TrustScore field to given value.

### HasTrustScore

`func (o *BusinessRef) HasTrustScore() bool`

HasTrustScore returns a boolean if a field has been set.

### SetTrustScoreNil

`func (o *BusinessRef) SetTrustScoreNil(b bool)`

 SetTrustScoreNil sets the value for TrustScore to be an explicit nil

### UnsetTrustScore
`func (o *BusinessRef) UnsetTrustScore()`

UnsetTrustScore ensures that no value is present for TrustScore, not even an explicit nil
### GetStars

`func (o *BusinessRef) GetStars() float32`

GetStars returns the Stars field if non-nil, zero value otherwise.

### GetStarsOk

`func (o *BusinessRef) GetStarsOk() (*float32, bool)`

GetStarsOk returns a tuple with the Stars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStars

`func (o *BusinessRef) SetStars(v float32)`

SetStars sets Stars field to given value.

### HasStars

`func (o *BusinessRef) HasStars() bool`

HasStars returns a boolean if a field has been set.

### SetStarsNil

`func (o *BusinessRef) SetStarsNil(b bool)`

 SetStarsNil sets the value for Stars to be an explicit nil

### UnsetStars
`func (o *BusinessRef) UnsetStars()`

UnsetStars ensures that no value is present for Stars, not even an explicit nil
### GetReviewCount

`func (o *BusinessRef) GetReviewCount() int32`

GetReviewCount returns the ReviewCount field if non-nil, zero value otherwise.

### GetReviewCountOk

`func (o *BusinessRef) GetReviewCountOk() (*int32, bool)`

GetReviewCountOk returns a tuple with the ReviewCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewCount

`func (o *BusinessRef) SetReviewCount(v int32)`

SetReviewCount sets ReviewCount field to given value.

### HasReviewCount

`func (o *BusinessRef) HasReviewCount() bool`

HasReviewCount returns a boolean if a field has been set.

### SetReviewCountNil

`func (o *BusinessRef) SetReviewCountNil(b bool)`

 SetReviewCountNil sets the value for ReviewCount to be an explicit nil

### UnsetReviewCount
`func (o *BusinessRef) UnsetReviewCount()`

UnsetReviewCount ensures that no value is present for ReviewCount, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


