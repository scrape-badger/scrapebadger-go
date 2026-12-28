# FilterRuleListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rules** | [**[]FilterRuleResponse**](FilterRuleResponse.md) |  | 
**Total** | **int64** |  | 
**Page** | **int64** |  | 
**PageSize** | **int64** |  | 

## Methods

### NewFilterRuleListResponse

`func NewFilterRuleListResponse(rules []FilterRuleResponse, total int64, page int64, pageSize int64, ) *FilterRuleListResponse`

NewFilterRuleListResponse instantiates a new FilterRuleListResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFilterRuleListResponseWithDefaults

`func NewFilterRuleListResponseWithDefaults() *FilterRuleListResponse`

NewFilterRuleListResponseWithDefaults instantiates a new FilterRuleListResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRules

`func (o *FilterRuleListResponse) GetRules() []FilterRuleResponse`

GetRules returns the Rules field if non-nil, zero value otherwise.

### GetRulesOk

`func (o *FilterRuleListResponse) GetRulesOk() (*[]FilterRuleResponse, bool)`

GetRulesOk returns a tuple with the Rules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRules

`func (o *FilterRuleListResponse) SetRules(v []FilterRuleResponse)`

SetRules sets Rules field to given value.


### GetTotal

`func (o *FilterRuleListResponse) GetTotal() int64`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *FilterRuleListResponse) GetTotalOk() (*int64, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *FilterRuleListResponse) SetTotal(v int64)`

SetTotal sets Total field to given value.


### GetPage

`func (o *FilterRuleListResponse) GetPage() int64`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *FilterRuleListResponse) GetPageOk() (*int64, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *FilterRuleListResponse) SetPage(v int64)`

SetPage sets Page field to given value.


### GetPageSize

`func (o *FilterRuleListResponse) GetPageSize() int64`

GetPageSize returns the PageSize field if non-nil, zero value otherwise.

### GetPageSizeOk

`func (o *FilterRuleListResponse) GetPageSizeOk() (*int64, bool)`

GetPageSizeOk returns a tuple with the PageSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageSize

`func (o *FilterRuleListResponse) SetPageSize(v int64)`

SetPageSize sets PageSize field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


