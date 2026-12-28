# ReplyBehavior

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReplyPercentage** | **float64** | Share of negative reviews replied to, 0-100. | 
**AverageDaysToReply** | **float64** |  | 
**NegativeReviewsCount** | **int64** |  | 
**NegativeReviewsWithRepliesCount** | **int64** |  | 
**LastReplyToNegativeReviewAt** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewReplyBehavior

`func NewReplyBehavior(replyPercentage float64, averageDaysToReply float64, negativeReviewsCount int64, negativeReviewsWithRepliesCount int64, ) *ReplyBehavior`

NewReplyBehavior instantiates a new ReplyBehavior object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReplyBehaviorWithDefaults

`func NewReplyBehaviorWithDefaults() *ReplyBehavior`

NewReplyBehaviorWithDefaults instantiates a new ReplyBehavior object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReplyPercentage

`func (o *ReplyBehavior) GetReplyPercentage() float64`

GetReplyPercentage returns the ReplyPercentage field if non-nil, zero value otherwise.

### GetReplyPercentageOk

`func (o *ReplyBehavior) GetReplyPercentageOk() (*float64, bool)`

GetReplyPercentageOk returns a tuple with the ReplyPercentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyPercentage

`func (o *ReplyBehavior) SetReplyPercentage(v float64)`

SetReplyPercentage sets ReplyPercentage field to given value.


### GetAverageDaysToReply

`func (o *ReplyBehavior) GetAverageDaysToReply() float64`

GetAverageDaysToReply returns the AverageDaysToReply field if non-nil, zero value otherwise.

### GetAverageDaysToReplyOk

`func (o *ReplyBehavior) GetAverageDaysToReplyOk() (*float64, bool)`

GetAverageDaysToReplyOk returns a tuple with the AverageDaysToReply field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAverageDaysToReply

`func (o *ReplyBehavior) SetAverageDaysToReply(v float64)`

SetAverageDaysToReply sets AverageDaysToReply field to given value.


### GetNegativeReviewsCount

`func (o *ReplyBehavior) GetNegativeReviewsCount() int64`

GetNegativeReviewsCount returns the NegativeReviewsCount field if non-nil, zero value otherwise.

### GetNegativeReviewsCountOk

`func (o *ReplyBehavior) GetNegativeReviewsCountOk() (*int64, bool)`

GetNegativeReviewsCountOk returns a tuple with the NegativeReviewsCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNegativeReviewsCount

`func (o *ReplyBehavior) SetNegativeReviewsCount(v int64)`

SetNegativeReviewsCount sets NegativeReviewsCount field to given value.


### GetNegativeReviewsWithRepliesCount

`func (o *ReplyBehavior) GetNegativeReviewsWithRepliesCount() int64`

GetNegativeReviewsWithRepliesCount returns the NegativeReviewsWithRepliesCount field if non-nil, zero value otherwise.

### GetNegativeReviewsWithRepliesCountOk

`func (o *ReplyBehavior) GetNegativeReviewsWithRepliesCountOk() (*int64, bool)`

GetNegativeReviewsWithRepliesCountOk returns a tuple with the NegativeReviewsWithRepliesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNegativeReviewsWithRepliesCount

`func (o *ReplyBehavior) SetNegativeReviewsWithRepliesCount(v int64)`

SetNegativeReviewsWithRepliesCount sets NegativeReviewsWithRepliesCount field to given value.


### GetLastReplyToNegativeReviewAt

`func (o *ReplyBehavior) GetLastReplyToNegativeReviewAt() string`

GetLastReplyToNegativeReviewAt returns the LastReplyToNegativeReviewAt field if non-nil, zero value otherwise.

### GetLastReplyToNegativeReviewAtOk

`func (o *ReplyBehavior) GetLastReplyToNegativeReviewAtOk() (*string, bool)`

GetLastReplyToNegativeReviewAtOk returns a tuple with the LastReplyToNegativeReviewAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReplyToNegativeReviewAt

`func (o *ReplyBehavior) SetLastReplyToNegativeReviewAt(v string)`

SetLastReplyToNegativeReviewAt sets LastReplyToNegativeReviewAt field to given value.

### HasLastReplyToNegativeReviewAt

`func (o *ReplyBehavior) HasLastReplyToNegativeReviewAt() bool`

HasLastReplyToNegativeReviewAt returns a boolean if a field has been set.

### SetLastReplyToNegativeReviewAtNil

`func (o *ReplyBehavior) SetLastReplyToNegativeReviewAtNil(b bool)`

 SetLastReplyToNegativeReviewAtNil sets the value for LastReplyToNegativeReviewAt to be an explicit nil

### UnsetLastReplyToNegativeReviewAt
`func (o *ReplyBehavior) UnsetLastReplyToNegativeReviewAt()`

UnsetLastReplyToNegativeReviewAt ensures that no value is present for LastReplyToNegativeReviewAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


