# BusinessResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Business** | [**Business**](Business.md) |  | 
**AiSummary** | Pointer to [**NullableAISummary**](AISummary.md) |  | [optional] 
**Topics** | [**[]Topic**](Topic.md) |  | 
**ReviewLanguages** | [**[]Language**](Language.md) |  | 
**SimilarBusinesses** | [**[]SimilarBusiness**](SimilarBusiness.md) |  | 

## Methods

### NewBusinessResponse

`func NewBusinessResponse(business Business, topics []Topic, reviewLanguages []Language, similarBusinesses []SimilarBusiness, ) *BusinessResponse`

NewBusinessResponse instantiates a new BusinessResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBusinessResponseWithDefaults

`func NewBusinessResponseWithDefaults() *BusinessResponse`

NewBusinessResponseWithDefaults instantiates a new BusinessResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBusiness

`func (o *BusinessResponse) GetBusiness() Business`

GetBusiness returns the Business field if non-nil, zero value otherwise.

### GetBusinessOk

`func (o *BusinessResponse) GetBusinessOk() (*Business, bool)`

GetBusinessOk returns a tuple with the Business field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusiness

`func (o *BusinessResponse) SetBusiness(v Business)`

SetBusiness sets Business field to given value.


### GetAiSummary

`func (o *BusinessResponse) GetAiSummary() AISummary`

GetAiSummary returns the AiSummary field if non-nil, zero value otherwise.

### GetAiSummaryOk

`func (o *BusinessResponse) GetAiSummaryOk() (*AISummary, bool)`

GetAiSummaryOk returns a tuple with the AiSummary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiSummary

`func (o *BusinessResponse) SetAiSummary(v AISummary)`

SetAiSummary sets AiSummary field to given value.

### HasAiSummary

`func (o *BusinessResponse) HasAiSummary() bool`

HasAiSummary returns a boolean if a field has been set.

### SetAiSummaryNil

`func (o *BusinessResponse) SetAiSummaryNil(b bool)`

 SetAiSummaryNil sets the value for AiSummary to be an explicit nil

### UnsetAiSummary
`func (o *BusinessResponse) UnsetAiSummary()`

UnsetAiSummary ensures that no value is present for AiSummary, not even an explicit nil
### GetTopics

`func (o *BusinessResponse) GetTopics() []Topic`

GetTopics returns the Topics field if non-nil, zero value otherwise.

### GetTopicsOk

`func (o *BusinessResponse) GetTopicsOk() (*[]Topic, bool)`

GetTopicsOk returns a tuple with the Topics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopics

`func (o *BusinessResponse) SetTopics(v []Topic)`

SetTopics sets Topics field to given value.


### GetReviewLanguages

`func (o *BusinessResponse) GetReviewLanguages() []Language`

GetReviewLanguages returns the ReviewLanguages field if non-nil, zero value otherwise.

### GetReviewLanguagesOk

`func (o *BusinessResponse) GetReviewLanguagesOk() (*[]Language, bool)`

GetReviewLanguagesOk returns a tuple with the ReviewLanguages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewLanguages

`func (o *BusinessResponse) SetReviewLanguages(v []Language)`

SetReviewLanguages sets ReviewLanguages field to given value.


### GetSimilarBusinesses

`func (o *BusinessResponse) GetSimilarBusinesses() []SimilarBusiness`

GetSimilarBusinesses returns the SimilarBusinesses field if non-nil, zero value otherwise.

### GetSimilarBusinessesOk

`func (o *BusinessResponse) GetSimilarBusinessesOk() (*[]SimilarBusiness, bool)`

GetSimilarBusinessesOk returns a tuple with the SimilarBusinesses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSimilarBusinesses

`func (o *BusinessResponse) SetSimilarBusinesses(v []SimilarBusiness)`

SetSimilarBusinesses sets SimilarBusinesses field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


