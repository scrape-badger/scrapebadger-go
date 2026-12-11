# PortalApiRoutersV1TrustpilotSearchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | **string** |  | 
**Country** | **string** |  | 
**Page** | **int32** |  | 
**TotalPages** | **int32** |  | 
**TotalResults** | **int32** |  | 
**HasMore** | **bool** |  | 
**Businesses** | [**[]SearchBusiness**](SearchBusiness.md) |  | 

## Methods

### NewPortalApiRoutersV1TrustpilotSearchResponse

`func NewPortalApiRoutersV1TrustpilotSearchResponse(query string, country string, page int32, totalPages int32, totalResults int32, hasMore bool, businesses []SearchBusiness, ) *PortalApiRoutersV1TrustpilotSearchResponse`

NewPortalApiRoutersV1TrustpilotSearchResponse instantiates a new PortalApiRoutersV1TrustpilotSearchResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPortalApiRoutersV1TrustpilotSearchResponseWithDefaults

`func NewPortalApiRoutersV1TrustpilotSearchResponseWithDefaults() *PortalApiRoutersV1TrustpilotSearchResponse`

NewPortalApiRoutersV1TrustpilotSearchResponseWithDefaults instantiates a new PortalApiRoutersV1TrustpilotSearchResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQuery

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetCountry

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) SetCountry(v string)`

SetCountry sets Country field to given value.


### GetPage

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) SetPage(v int32)`

SetPage sets Page field to given value.


### GetTotalPages

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.


### GetTotalResults

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetTotalResults() int32`

GetTotalResults returns the TotalResults field if non-nil, zero value otherwise.

### GetTotalResultsOk

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetTotalResultsOk() (*int32, bool)`

GetTotalResultsOk returns a tuple with the TotalResults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResults

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) SetTotalResults(v int32)`

SetTotalResults sets TotalResults field to given value.


### GetHasMore

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.


### GetBusinesses

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetBusinesses() []SearchBusiness`

GetBusinesses returns the Businesses field if non-nil, zero value otherwise.

### GetBusinessesOk

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) GetBusinessesOk() (*[]SearchBusiness, bool)`

GetBusinessesOk returns a tuple with the Businesses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinesses

`func (o *PortalApiRoutersV1TrustpilotSearchResponse) SetBusinesses(v []SearchBusiness)`

SetBusinesses sets Businesses field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


