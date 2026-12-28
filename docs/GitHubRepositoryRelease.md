# GitHubRepositoryRelease

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Link** | **string** |  | 
**Tag** | Pointer to **NullableString** |  | [optional] 
**PublishedAt** | Pointer to **NullableTime** |  | [optional] 
**PublishedUtc** | Pointer to **NullableFloat64** |  | [optional] 

## Methods

### NewGitHubRepositoryRelease

`func NewGitHubRepositoryRelease(name string, link string, ) *GitHubRepositoryRelease`

NewGitHubRepositoryRelease instantiates a new GitHubRepositoryRelease object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitHubRepositoryReleaseWithDefaults

`func NewGitHubRepositoryReleaseWithDefaults() *GitHubRepositoryRelease`

NewGitHubRepositoryReleaseWithDefaults instantiates a new GitHubRepositoryRelease object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *GitHubRepositoryRelease) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GitHubRepositoryRelease) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GitHubRepositoryRelease) SetName(v string)`

SetName sets Name field to given value.


### GetLink

`func (o *GitHubRepositoryRelease) GetLink() string`

GetLink returns the Link field if non-nil, zero value otherwise.

### GetLinkOk

`func (o *GitHubRepositoryRelease) GetLinkOk() (*string, bool)`

GetLinkOk returns a tuple with the Link field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLink

`func (o *GitHubRepositoryRelease) SetLink(v string)`

SetLink sets Link field to given value.


### GetTag

`func (o *GitHubRepositoryRelease) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *GitHubRepositoryRelease) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *GitHubRepositoryRelease) SetTag(v string)`

SetTag sets Tag field to given value.

### HasTag

`func (o *GitHubRepositoryRelease) HasTag() bool`

HasTag returns a boolean if a field has been set.

### SetTagNil

`func (o *GitHubRepositoryRelease) SetTagNil(b bool)`

 SetTagNil sets the value for Tag to be an explicit nil

### UnsetTag
`func (o *GitHubRepositoryRelease) UnsetTag()`

UnsetTag ensures that no value is present for Tag, not even an explicit nil
### GetPublishedAt

`func (o *GitHubRepositoryRelease) GetPublishedAt() time.Time`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *GitHubRepositoryRelease) GetPublishedAtOk() (*time.Time, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *GitHubRepositoryRelease) SetPublishedAt(v time.Time)`

SetPublishedAt sets PublishedAt field to given value.

### HasPublishedAt

`func (o *GitHubRepositoryRelease) HasPublishedAt() bool`

HasPublishedAt returns a boolean if a field has been set.

### SetPublishedAtNil

`func (o *GitHubRepositoryRelease) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *GitHubRepositoryRelease) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetPublishedUtc

`func (o *GitHubRepositoryRelease) GetPublishedUtc() float64`

GetPublishedUtc returns the PublishedUtc field if non-nil, zero value otherwise.

### GetPublishedUtcOk

`func (o *GitHubRepositoryRelease) GetPublishedUtcOk() (*float64, bool)`

GetPublishedUtcOk returns a tuple with the PublishedUtc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedUtc

`func (o *GitHubRepositoryRelease) SetPublishedUtc(v float64)`

SetPublishedUtc sets PublishedUtc field to given value.

### HasPublishedUtc

`func (o *GitHubRepositoryRelease) HasPublishedUtc() bool`

HasPublishedUtc returns a boolean if a field has been set.

### SetPublishedUtcNil

`func (o *GitHubRepositoryRelease) SetPublishedUtcNil(b bool)`

 SetPublishedUtcNil sets the value for PublishedUtc to be an explicit nil

### UnsetPublishedUtc
`func (o *GitHubRepositoryRelease) UnsetPublishedUtc()`

UnsetPublishedUtc ensures that no value is present for PublishedUtc, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


