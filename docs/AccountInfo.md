# AccountInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreditsBalance** | **int32** |  | 
**SubscriptionCreditsBalance** | **int32** |  | 
**TotalCreditsBalance** | **int32** |  | 
**MaxConcurrency** | **int32** |  | 
**ConcurrentRequests** | **int32** |  | 
**Subscription** | Pointer to [**NullableSubscriptionInfo**](SubscriptionInfo.md) |  | [optional] 
**AgentTrial** | Pointer to [**NullableAgentTrialInfo**](AgentTrialInfo.md) |  | [optional] 

## Methods

### NewAccountInfo

`func NewAccountInfo(creditsBalance int32, subscriptionCreditsBalance int32, totalCreditsBalance int32, maxConcurrency int32, concurrentRequests int32, ) *AccountInfo`

NewAccountInfo instantiates a new AccountInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAccountInfoWithDefaults

`func NewAccountInfoWithDefaults() *AccountInfo`

NewAccountInfoWithDefaults instantiates a new AccountInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreditsBalance

`func (o *AccountInfo) GetCreditsBalance() int32`

GetCreditsBalance returns the CreditsBalance field if non-nil, zero value otherwise.

### GetCreditsBalanceOk

`func (o *AccountInfo) GetCreditsBalanceOk() (*int32, bool)`

GetCreditsBalanceOk returns a tuple with the CreditsBalance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreditsBalance

`func (o *AccountInfo) SetCreditsBalance(v int32)`

SetCreditsBalance sets CreditsBalance field to given value.


### GetSubscriptionCreditsBalance

`func (o *AccountInfo) GetSubscriptionCreditsBalance() int32`

GetSubscriptionCreditsBalance returns the SubscriptionCreditsBalance field if non-nil, zero value otherwise.

### GetSubscriptionCreditsBalanceOk

`func (o *AccountInfo) GetSubscriptionCreditsBalanceOk() (*int32, bool)`

GetSubscriptionCreditsBalanceOk returns a tuple with the SubscriptionCreditsBalance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscriptionCreditsBalance

`func (o *AccountInfo) SetSubscriptionCreditsBalance(v int32)`

SetSubscriptionCreditsBalance sets SubscriptionCreditsBalance field to given value.


### GetTotalCreditsBalance

`func (o *AccountInfo) GetTotalCreditsBalance() int32`

GetTotalCreditsBalance returns the TotalCreditsBalance field if non-nil, zero value otherwise.

### GetTotalCreditsBalanceOk

`func (o *AccountInfo) GetTotalCreditsBalanceOk() (*int32, bool)`

GetTotalCreditsBalanceOk returns a tuple with the TotalCreditsBalance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCreditsBalance

`func (o *AccountInfo) SetTotalCreditsBalance(v int32)`

SetTotalCreditsBalance sets TotalCreditsBalance field to given value.


### GetMaxConcurrency

`func (o *AccountInfo) GetMaxConcurrency() int32`

GetMaxConcurrency returns the MaxConcurrency field if non-nil, zero value otherwise.

### GetMaxConcurrencyOk

`func (o *AccountInfo) GetMaxConcurrencyOk() (*int32, bool)`

GetMaxConcurrencyOk returns a tuple with the MaxConcurrency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxConcurrency

`func (o *AccountInfo) SetMaxConcurrency(v int32)`

SetMaxConcurrency sets MaxConcurrency field to given value.


### GetConcurrentRequests

`func (o *AccountInfo) GetConcurrentRequests() int32`

GetConcurrentRequests returns the ConcurrentRequests field if non-nil, zero value otherwise.

### GetConcurrentRequestsOk

`func (o *AccountInfo) GetConcurrentRequestsOk() (*int32, bool)`

GetConcurrentRequestsOk returns a tuple with the ConcurrentRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConcurrentRequests

`func (o *AccountInfo) SetConcurrentRequests(v int32)`

SetConcurrentRequests sets ConcurrentRequests field to given value.


### GetSubscription

`func (o *AccountInfo) GetSubscription() SubscriptionInfo`

GetSubscription returns the Subscription field if non-nil, zero value otherwise.

### GetSubscriptionOk

`func (o *AccountInfo) GetSubscriptionOk() (*SubscriptionInfo, bool)`

GetSubscriptionOk returns a tuple with the Subscription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscription

`func (o *AccountInfo) SetSubscription(v SubscriptionInfo)`

SetSubscription sets Subscription field to given value.

### HasSubscription

`func (o *AccountInfo) HasSubscription() bool`

HasSubscription returns a boolean if a field has been set.

### SetSubscriptionNil

`func (o *AccountInfo) SetSubscriptionNil(b bool)`

 SetSubscriptionNil sets the value for Subscription to be an explicit nil

### UnsetSubscription
`func (o *AccountInfo) UnsetSubscription()`

UnsetSubscription ensures that no value is present for Subscription, not even an explicit nil
### GetAgentTrial

`func (o *AccountInfo) GetAgentTrial() AgentTrialInfo`

GetAgentTrial returns the AgentTrial field if non-nil, zero value otherwise.

### GetAgentTrialOk

`func (o *AccountInfo) GetAgentTrialOk() (*AgentTrialInfo, bool)`

GetAgentTrialOk returns a tuple with the AgentTrial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentTrial

`func (o *AccountInfo) SetAgentTrial(v AgentTrialInfo)`

SetAgentTrial sets AgentTrial field to given value.

### HasAgentTrial

`func (o *AccountInfo) HasAgentTrial() bool`

HasAgentTrial returns a boolean if a field has been set.

### SetAgentTrialNil

`func (o *AccountInfo) SetAgentTrialNil(b bool)`

 SetAgentTrialNil sets the value for AgentTrial to be an explicit nil

### UnsetAgentTrial
`func (o *AccountInfo) UnsetAgentTrial()`

UnsetAgentTrial ensures that no value is present for AgentTrial, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


