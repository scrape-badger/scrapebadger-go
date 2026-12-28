# GitHubNamedLink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Link** | **string** |  | 
**RepositoryCount** | Pointer to **NullableInt64** | Star lists only: how many repositories the list holds. | [optional] 

## Methods

### NewGitHubNamedLink

`func NewGitHubNamedLink(name string, link string, ) *GitHubNamedLink`

NewGitHubNamedLink instantiates a new GitHubNamedLink object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitHubNamedLinkWithDefaults

`func NewGitHubNamedLinkWithDefaults() *GitHubNamedLink`

NewGitHubNamedLinkWithDefaults instantiates a new GitHubNamedLink object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *GitHubNamedLink) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GitHubNamedLink) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GitHubNamedLink) SetName(v string)`

SetName sets Name field to given value.


### GetLink

`func (o *GitHubNamedLink) GetLink() string`

GetLink returns the Link field if non-nil, zero value otherwise.

### GetLinkOk

`func (o *GitHubNamedLink) GetLinkOk() (*string, bool)`

GetLinkOk returns a tuple with the Link field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLink

`func (o *GitHubNamedLink) SetLink(v string)`

SetLink sets Link field to given value.


### GetRepositoryCount

`func (o *GitHubNamedLink) GetRepositoryCount() int64`

GetRepositoryCount returns the RepositoryCount field if non-nil, zero value otherwise.

### GetRepositoryCountOk

`func (o *GitHubNamedLink) GetRepositoryCountOk() (*int64, bool)`

GetRepositoryCountOk returns a tuple with the RepositoryCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositoryCount

`func (o *GitHubNamedLink) SetRepositoryCount(v int64)`

SetRepositoryCount sets RepositoryCount field to given value.

### HasRepositoryCount

`func (o *GitHubNamedLink) HasRepositoryCount() bool`

HasRepositoryCount returns a boolean if a field has been set.

### SetRepositoryCountNil

`func (o *GitHubNamedLink) SetRepositoryCountNil(b bool)`

 SetRepositoryCountNil sets the value for RepositoryCount to be an explicit nil

### UnsetRepositoryCount
`func (o *GitHubNamedLink) UnsetRepositoryCount()`

UnsetRepositoryCount ensures that no value is present for RepositoryCount, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


