# ReplyBehavior

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReplyPercentage** | **float32** | Share of negative reviews replied to, 0-100. | 
**AverageDaysToReply** | **float32** |  | 
**NegativeReviewsCount** | **int32** |  | 
**NegativeReviewsWithRepliesCount** | **int32** |  | 
**LastReplyToNegativeReviewAt** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewReplyBehavior

`func NewReplyBehavior(replyPercentage float32, averageDaysToReply float32, negativeReviewsCount int32, negativeReviewsWithRepliesCount int32, ) *ReplyBehavior`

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

`func (o *ReplyBehavior) GetReplyPercentage() float32`

GetReplyPercentage returns the ReplyPercentage field if non-nil, zero value otherwise.

### GetReplyPercentageOk

`func (o *ReplyBehavior) GetReplyPercentageOk() (*float32, bool)`

GetReplyPercentageOk returns a tuple with the ReplyPercentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyPercentage

`func (o *ReplyBehavior) SetReplyPercentage(v float32)`

SetReplyPercentage sets ReplyPercentage field to given value.


### GetAverageDaysToReply

`func (o *ReplyBehavior) GetAverageDaysToReply() float32`

GetAverageDaysToReply returns the AverageDaysToReply field if non-nil, zero value otherwise.

### GetAverageDaysToReplyOk

`func (o *ReplyBehavior) GetAverageDaysToReplyOk() (*float32, bool)`

GetAverageDaysToReplyOk returns a tuple with the AverageDaysToReply field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAverageDaysToReply

`func (o *ReplyBehavior) SetAverageDaysToReply(v float32)`

SetAverageDaysToReply sets AverageDaysToReply field to given value.


### GetNegativeReviewsCount

`func (o *ReplyBehavior) GetNegativeReviewsCount() int32`

GetNegativeReviewsCount returns the NegativeReviewsCount field if non-nil, zero value otherwise.

### GetNegativeReviewsCountOk

`func (o *ReplyBehavior) GetNegativeReviewsCountOk() (*int32, bool)`

GetNegativeReviewsCountOk returns a tuple with the NegativeReviewsCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNegativeReviewsCount

`func (o *ReplyBehavior) SetNegativeReviewsCount(v int32)`

SetNegativeReviewsCount sets NegativeReviewsCount field to given value.


### GetNegativeReviewsWithRepliesCount

`func (o *ReplyBehavior) GetNegativeReviewsWithRepliesCount() int32`

GetNegativeReviewsWithRepliesCount returns the NegativeReviewsWithRepliesCount field if non-nil, zero value otherwise.

### GetNegativeReviewsWithRepliesCountOk

`func (o *ReplyBehavior) GetNegativeReviewsWithRepliesCountOk() (*int32, bool)`

GetNegativeReviewsWithRepliesCountOk returns a tuple with the NegativeReviewsWithRepliesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNegativeReviewsWithRepliesCount

`func (o *ReplyBehavior) SetNegativeReviewsWithRepliesCount(v int32)`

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


