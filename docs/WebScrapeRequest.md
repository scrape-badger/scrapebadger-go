# WebScrapeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | The URL to scrape. Must be a valid HTTP or HTTPS URL. | 
**Method** | Pointer to **string** | HTTP method. POST/PUT/PATCH require request_body. Default: GET. | [optional] 
**RequestBody** | Pointer to **string** | Raw body for POST/PUT/PATCH, as a string. There is no form_data parameter — set content_type to match. | [optional] 
**ContentType** | Pointer to **string** | Content-Type for request_body. Defaults to application/json when a body is present. | [optional] 
**ProxyTier** | Pointer to **string** | Proxy pool to route through: simple &#x3D; standard shared pool (cheapest, fewest guarantees about IP type), premium &#x3D; residential IPs, ultra &#x3D; residential IPs from our highest-trust providers. Its surcharge is added to EVERY request: simple +1, premium +3, ultra +8 credits. Default: simple. | [optional] 
**EvalJs** | Pointer to **string** | JavaScript evaluated in the loaded page after navigation and waits; its return value replaces the page HTML in content. Browser engines only. Blocking is judged on the page as the script left it (a challenge page is a 422 blocking_page_detected); with wait_for set it runs only once the selector appeared; one that does not finish in the time the render has left fails with 422 eval_js_timeout. Nothing is charged for any of these. Use it to read what the HTML does not carry, e.g. document.cookie (non-HttpOnly cookies only, and anti-bot cookies are bound to the IP and TLS fingerprint that minted them). | [optional] 
**Engine** | Pointer to **string** | Scraping engine tier to use. Default: auto. | [optional] 
**Format** | Pointer to **string** | Output format for the scraped content. Default: html. | [optional] 
**RenderJs** | Pointer to **bool** | Render the page in a browser. Default: false. | [optional] [default to false]
**WaitFor** | Pointer to **string** | CSS selector or XPath to wait for before extracting. | [optional] 
**WaitTimeout** | Pointer to **int64** | Max wait time in ms for wait_for selector. Default: 30000. | [optional] 
**WaitAfterLoad** | Pointer to **int64** | Additional ms to wait after page load. | [optional] 
**JsScenario** | Pointer to **[]map[string]interface{}** | Browser actions to perform before extracting. | [optional] 
**SessionId** | Pointer to **string** | Your name for a browsing session: requests with the same session_id share one exit IP, fingerprint, cookies and browser storage. Scoped to your API key; lasts 30 minutes after its last successful request; a blocked IP moves the session to a new one. | [optional] 
**RetryCount** | Pointer to **int64** | Max retry attempts on blocking detection. Default: 3. | [optional] 
**RetryOnBlock** | Pointer to **bool** | Auto-retry on blocking page detection. Default: true. | [optional] [default to true]
**Country** | Pointer to **string** | ISO 3166-1 alpha-2 country code for the proxy exit; the request goes out from an IP in that country (default US). Any alpha-2 code is accepted, with no allow-list. Targeting is country-level, not city-level. If no exit is available in that country the scrape fails (HTTP 200, success&#x3D;false, error&#x3D;fetch_failed) and is not billed; it never falls back to another country. A host whose preset enforces a country keeps it; the response&#39;s preset.used.country is the country used. Measured coverage per proxy tier: https://docs.scrapebadger.com/web-scraping/proxy-countries | [optional] 
**CustomHeaders** | Pointer to **map[string]string** | Additional HTTP headers for the target request. | [optional] 
**Screenshot** | Pointer to **bool** | Capture a full-page PNG screenshot. Default: false. | [optional] [default to false]
**Video** | Pointer to **bool** | Record browser session as animated GIF. No extra charge. Default: false. | [optional] [default to false]
**AntiBot** | Pointer to **bool** | Attempt anti-bot bypass when blocking detected. Default: false. | [optional] [default to false]
**Escalate** | Pointer to **bool** | Allow auto-escalation to stronger engines. Default: false. | [optional] [default to false]
**MaxCost** | Pointer to **int64** | Maximum credits budget for this request. | [optional] 
**AiExtract** | Pointer to **bool** | Run AI extraction on scraped content. Default: false. | [optional] [default to false]
**AiPrompt** | Pointer to **string** | Natural language instruction for AI extraction. | [optional] 
**WaitUntil** | Pointer to **string** | Browser rendering only (set render_js: true): the page event to wait for before reading the page. networkidle waits until the page has made no network request for 500 ms, for pages that load their content late; it is the slowest. Default: domcontentloaded. | [optional] 
**FollowRedirects** | Pointer to **bool** | false returns the target&#39;s first answer (a 301 or 302 with its Location header) instead of following it. It is always an HTTP fetch, so it cannot be combined with render_js or other browser options. Default: true. | [optional] [default to true]
**BlockDetection** | Pointer to **bool** | false returns whatever the target answered, including a page that looks blocked or empty, as a normal billed result. Use it for a site whose real pages are mistaken for a block. Default: true. | [optional] [default to true]
**Preset** | Pointer to **string** | How to use the host&#39;s preset, the settings we found to work best there (GET /v1/web/presets/{host} shows them). auto: parameters you set to something other than their default win, the preset fills in the rest. prefer: the preset wins over your engine, render_js, proxy_tier, country and headers. off: only your own parameters. On a host whose preset is enforced the enforced settings always apply; the response&#39;s preset.ignored lists the parameters that were not used. Default: auto. | [optional] [default to "auto"]

## Methods

### NewWebScrapeRequest

`func NewWebScrapeRequest(url string, ) *WebScrapeRequest`

NewWebScrapeRequest instantiates a new WebScrapeRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebScrapeRequestWithDefaults

`func NewWebScrapeRequestWithDefaults() *WebScrapeRequest`

NewWebScrapeRequestWithDefaults instantiates a new WebScrapeRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *WebScrapeRequest) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *WebScrapeRequest) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *WebScrapeRequest) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetMethod

`func (o *WebScrapeRequest) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *WebScrapeRequest) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *WebScrapeRequest) SetMethod(v string)`

SetMethod sets Method field to given value.

### HasMethod

`func (o *WebScrapeRequest) HasMethod() bool`

HasMethod returns a boolean if a field has been set.

### GetRequestBody

`func (o *WebScrapeRequest) GetRequestBody() string`

GetRequestBody returns the RequestBody field if non-nil, zero value otherwise.

### GetRequestBodyOk

`func (o *WebScrapeRequest) GetRequestBodyOk() (*string, bool)`

GetRequestBodyOk returns a tuple with the RequestBody field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestBody

`func (o *WebScrapeRequest) SetRequestBody(v string)`

SetRequestBody sets RequestBody field to given value.

### HasRequestBody

`func (o *WebScrapeRequest) HasRequestBody() bool`

HasRequestBody returns a boolean if a field has been set.

### GetContentType

`func (o *WebScrapeRequest) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *WebScrapeRequest) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *WebScrapeRequest) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *WebScrapeRequest) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### GetProxyTier

`func (o *WebScrapeRequest) GetProxyTier() string`

GetProxyTier returns the ProxyTier field if non-nil, zero value otherwise.

### GetProxyTierOk

`func (o *WebScrapeRequest) GetProxyTierOk() (*string, bool)`

GetProxyTierOk returns a tuple with the ProxyTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProxyTier

`func (o *WebScrapeRequest) SetProxyTier(v string)`

SetProxyTier sets ProxyTier field to given value.

### HasProxyTier

`func (o *WebScrapeRequest) HasProxyTier() bool`

HasProxyTier returns a boolean if a field has been set.

### GetEvalJs

`func (o *WebScrapeRequest) GetEvalJs() string`

GetEvalJs returns the EvalJs field if non-nil, zero value otherwise.

### GetEvalJsOk

`func (o *WebScrapeRequest) GetEvalJsOk() (*string, bool)`

GetEvalJsOk returns a tuple with the EvalJs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvalJs

`func (o *WebScrapeRequest) SetEvalJs(v string)`

SetEvalJs sets EvalJs field to given value.

### HasEvalJs

`func (o *WebScrapeRequest) HasEvalJs() bool`

HasEvalJs returns a boolean if a field has been set.

### GetEngine

`func (o *WebScrapeRequest) GetEngine() string`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *WebScrapeRequest) GetEngineOk() (*string, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *WebScrapeRequest) SetEngine(v string)`

SetEngine sets Engine field to given value.

### HasEngine

`func (o *WebScrapeRequest) HasEngine() bool`

HasEngine returns a boolean if a field has been set.

### GetFormat

`func (o *WebScrapeRequest) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *WebScrapeRequest) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *WebScrapeRequest) SetFormat(v string)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *WebScrapeRequest) HasFormat() bool`

HasFormat returns a boolean if a field has been set.

### GetRenderJs

`func (o *WebScrapeRequest) GetRenderJs() bool`

GetRenderJs returns the RenderJs field if non-nil, zero value otherwise.

### GetRenderJsOk

`func (o *WebScrapeRequest) GetRenderJsOk() (*bool, bool)`

GetRenderJsOk returns a tuple with the RenderJs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenderJs

`func (o *WebScrapeRequest) SetRenderJs(v bool)`

SetRenderJs sets RenderJs field to given value.

### HasRenderJs

`func (o *WebScrapeRequest) HasRenderJs() bool`

HasRenderJs returns a boolean if a field has been set.

### GetWaitFor

`func (o *WebScrapeRequest) GetWaitFor() string`

GetWaitFor returns the WaitFor field if non-nil, zero value otherwise.

### GetWaitForOk

`func (o *WebScrapeRequest) GetWaitForOk() (*string, bool)`

GetWaitForOk returns a tuple with the WaitFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaitFor

`func (o *WebScrapeRequest) SetWaitFor(v string)`

SetWaitFor sets WaitFor field to given value.

### HasWaitFor

`func (o *WebScrapeRequest) HasWaitFor() bool`

HasWaitFor returns a boolean if a field has been set.

### GetWaitTimeout

`func (o *WebScrapeRequest) GetWaitTimeout() int64`

GetWaitTimeout returns the WaitTimeout field if non-nil, zero value otherwise.

### GetWaitTimeoutOk

`func (o *WebScrapeRequest) GetWaitTimeoutOk() (*int64, bool)`

GetWaitTimeoutOk returns a tuple with the WaitTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaitTimeout

`func (o *WebScrapeRequest) SetWaitTimeout(v int64)`

SetWaitTimeout sets WaitTimeout field to given value.

### HasWaitTimeout

`func (o *WebScrapeRequest) HasWaitTimeout() bool`

HasWaitTimeout returns a boolean if a field has been set.

### GetWaitAfterLoad

`func (o *WebScrapeRequest) GetWaitAfterLoad() int64`

GetWaitAfterLoad returns the WaitAfterLoad field if non-nil, zero value otherwise.

### GetWaitAfterLoadOk

`func (o *WebScrapeRequest) GetWaitAfterLoadOk() (*int64, bool)`

GetWaitAfterLoadOk returns a tuple with the WaitAfterLoad field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaitAfterLoad

`func (o *WebScrapeRequest) SetWaitAfterLoad(v int64)`

SetWaitAfterLoad sets WaitAfterLoad field to given value.

### HasWaitAfterLoad

`func (o *WebScrapeRequest) HasWaitAfterLoad() bool`

HasWaitAfterLoad returns a boolean if a field has been set.

### GetJsScenario

`func (o *WebScrapeRequest) GetJsScenario() []map[string]interface{}`

GetJsScenario returns the JsScenario field if non-nil, zero value otherwise.

### GetJsScenarioOk

`func (o *WebScrapeRequest) GetJsScenarioOk() (*[]map[string]interface{}, bool)`

GetJsScenarioOk returns a tuple with the JsScenario field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJsScenario

`func (o *WebScrapeRequest) SetJsScenario(v []map[string]interface{})`

SetJsScenario sets JsScenario field to given value.

### HasJsScenario

`func (o *WebScrapeRequest) HasJsScenario() bool`

HasJsScenario returns a boolean if a field has been set.

### GetSessionId

`func (o *WebScrapeRequest) GetSessionId() string`

GetSessionId returns the SessionId field if non-nil, zero value otherwise.

### GetSessionIdOk

`func (o *WebScrapeRequest) GetSessionIdOk() (*string, bool)`

GetSessionIdOk returns a tuple with the SessionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionId

`func (o *WebScrapeRequest) SetSessionId(v string)`

SetSessionId sets SessionId field to given value.

### HasSessionId

`func (o *WebScrapeRequest) HasSessionId() bool`

HasSessionId returns a boolean if a field has been set.

### GetRetryCount

`func (o *WebScrapeRequest) GetRetryCount() int64`

GetRetryCount returns the RetryCount field if non-nil, zero value otherwise.

### GetRetryCountOk

`func (o *WebScrapeRequest) GetRetryCountOk() (*int64, bool)`

GetRetryCountOk returns a tuple with the RetryCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryCount

`func (o *WebScrapeRequest) SetRetryCount(v int64)`

SetRetryCount sets RetryCount field to given value.

### HasRetryCount

`func (o *WebScrapeRequest) HasRetryCount() bool`

HasRetryCount returns a boolean if a field has been set.

### GetRetryOnBlock

`func (o *WebScrapeRequest) GetRetryOnBlock() bool`

GetRetryOnBlock returns the RetryOnBlock field if non-nil, zero value otherwise.

### GetRetryOnBlockOk

`func (o *WebScrapeRequest) GetRetryOnBlockOk() (*bool, bool)`

GetRetryOnBlockOk returns a tuple with the RetryOnBlock field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryOnBlock

`func (o *WebScrapeRequest) SetRetryOnBlock(v bool)`

SetRetryOnBlock sets RetryOnBlock field to given value.

### HasRetryOnBlock

`func (o *WebScrapeRequest) HasRetryOnBlock() bool`

HasRetryOnBlock returns a boolean if a field has been set.

### GetCountry

`func (o *WebScrapeRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *WebScrapeRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *WebScrapeRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *WebScrapeRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### GetCustomHeaders

`func (o *WebScrapeRequest) GetCustomHeaders() map[string]string`

GetCustomHeaders returns the CustomHeaders field if non-nil, zero value otherwise.

### GetCustomHeadersOk

`func (o *WebScrapeRequest) GetCustomHeadersOk() (*map[string]string, bool)`

GetCustomHeadersOk returns a tuple with the CustomHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomHeaders

`func (o *WebScrapeRequest) SetCustomHeaders(v map[string]string)`

SetCustomHeaders sets CustomHeaders field to given value.

### HasCustomHeaders

`func (o *WebScrapeRequest) HasCustomHeaders() bool`

HasCustomHeaders returns a boolean if a field has been set.

### GetScreenshot

`func (o *WebScrapeRequest) GetScreenshot() bool`

GetScreenshot returns the Screenshot field if non-nil, zero value otherwise.

### GetScreenshotOk

`func (o *WebScrapeRequest) GetScreenshotOk() (*bool, bool)`

GetScreenshotOk returns a tuple with the Screenshot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScreenshot

`func (o *WebScrapeRequest) SetScreenshot(v bool)`

SetScreenshot sets Screenshot field to given value.

### HasScreenshot

`func (o *WebScrapeRequest) HasScreenshot() bool`

HasScreenshot returns a boolean if a field has been set.

### GetVideo

`func (o *WebScrapeRequest) GetVideo() bool`

GetVideo returns the Video field if non-nil, zero value otherwise.

### GetVideoOk

`func (o *WebScrapeRequest) GetVideoOk() (*bool, bool)`

GetVideoOk returns a tuple with the Video field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVideo

`func (o *WebScrapeRequest) SetVideo(v bool)`

SetVideo sets Video field to given value.

### HasVideo

`func (o *WebScrapeRequest) HasVideo() bool`

HasVideo returns a boolean if a field has been set.

### GetAntiBot

`func (o *WebScrapeRequest) GetAntiBot() bool`

GetAntiBot returns the AntiBot field if non-nil, zero value otherwise.

### GetAntiBotOk

`func (o *WebScrapeRequest) GetAntiBotOk() (*bool, bool)`

GetAntiBotOk returns a tuple with the AntiBot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntiBot

`func (o *WebScrapeRequest) SetAntiBot(v bool)`

SetAntiBot sets AntiBot field to given value.

### HasAntiBot

`func (o *WebScrapeRequest) HasAntiBot() bool`

HasAntiBot returns a boolean if a field has been set.

### GetEscalate

`func (o *WebScrapeRequest) GetEscalate() bool`

GetEscalate returns the Escalate field if non-nil, zero value otherwise.

### GetEscalateOk

`func (o *WebScrapeRequest) GetEscalateOk() (*bool, bool)`

GetEscalateOk returns a tuple with the Escalate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEscalate

`func (o *WebScrapeRequest) SetEscalate(v bool)`

SetEscalate sets Escalate field to given value.

### HasEscalate

`func (o *WebScrapeRequest) HasEscalate() bool`

HasEscalate returns a boolean if a field has been set.

### GetMaxCost

`func (o *WebScrapeRequest) GetMaxCost() int64`

GetMaxCost returns the MaxCost field if non-nil, zero value otherwise.

### GetMaxCostOk

`func (o *WebScrapeRequest) GetMaxCostOk() (*int64, bool)`

GetMaxCostOk returns a tuple with the MaxCost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxCost

`func (o *WebScrapeRequest) SetMaxCost(v int64)`

SetMaxCost sets MaxCost field to given value.

### HasMaxCost

`func (o *WebScrapeRequest) HasMaxCost() bool`

HasMaxCost returns a boolean if a field has been set.

### GetAiExtract

`func (o *WebScrapeRequest) GetAiExtract() bool`

GetAiExtract returns the AiExtract field if non-nil, zero value otherwise.

### GetAiExtractOk

`func (o *WebScrapeRequest) GetAiExtractOk() (*bool, bool)`

GetAiExtractOk returns a tuple with the AiExtract field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiExtract

`func (o *WebScrapeRequest) SetAiExtract(v bool)`

SetAiExtract sets AiExtract field to given value.

### HasAiExtract

`func (o *WebScrapeRequest) HasAiExtract() bool`

HasAiExtract returns a boolean if a field has been set.

### GetAiPrompt

`func (o *WebScrapeRequest) GetAiPrompt() string`

GetAiPrompt returns the AiPrompt field if non-nil, zero value otherwise.

### GetAiPromptOk

`func (o *WebScrapeRequest) GetAiPromptOk() (*string, bool)`

GetAiPromptOk returns a tuple with the AiPrompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiPrompt

`func (o *WebScrapeRequest) SetAiPrompt(v string)`

SetAiPrompt sets AiPrompt field to given value.

### HasAiPrompt

`func (o *WebScrapeRequest) HasAiPrompt() bool`

HasAiPrompt returns a boolean if a field has been set.

### GetWaitUntil

`func (o *WebScrapeRequest) GetWaitUntil() string`

GetWaitUntil returns the WaitUntil field if non-nil, zero value otherwise.

### GetWaitUntilOk

`func (o *WebScrapeRequest) GetWaitUntilOk() (*string, bool)`

GetWaitUntilOk returns a tuple with the WaitUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaitUntil

`func (o *WebScrapeRequest) SetWaitUntil(v string)`

SetWaitUntil sets WaitUntil field to given value.

### HasWaitUntil

`func (o *WebScrapeRequest) HasWaitUntil() bool`

HasWaitUntil returns a boolean if a field has been set.

### GetFollowRedirects

`func (o *WebScrapeRequest) GetFollowRedirects() bool`

GetFollowRedirects returns the FollowRedirects field if non-nil, zero value otherwise.

### GetFollowRedirectsOk

`func (o *WebScrapeRequest) GetFollowRedirectsOk() (*bool, bool)`

GetFollowRedirectsOk returns a tuple with the FollowRedirects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFollowRedirects

`func (o *WebScrapeRequest) SetFollowRedirects(v bool)`

SetFollowRedirects sets FollowRedirects field to given value.

### HasFollowRedirects

`func (o *WebScrapeRequest) HasFollowRedirects() bool`

HasFollowRedirects returns a boolean if a field has been set.

### GetBlockDetection

`func (o *WebScrapeRequest) GetBlockDetection() bool`

GetBlockDetection returns the BlockDetection field if non-nil, zero value otherwise.

### GetBlockDetectionOk

`func (o *WebScrapeRequest) GetBlockDetectionOk() (*bool, bool)`

GetBlockDetectionOk returns a tuple with the BlockDetection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockDetection

`func (o *WebScrapeRequest) SetBlockDetection(v bool)`

SetBlockDetection sets BlockDetection field to given value.

### HasBlockDetection

`func (o *WebScrapeRequest) HasBlockDetection() bool`

HasBlockDetection returns a boolean if a field has been set.

### GetPreset

`func (o *WebScrapeRequest) GetPreset() string`

GetPreset returns the Preset field if non-nil, zero value otherwise.

### GetPresetOk

`func (o *WebScrapeRequest) GetPresetOk() (*string, bool)`

GetPresetOk returns a tuple with the Preset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreset

`func (o *WebScrapeRequest) SetPreset(v string)`

SetPreset sets Preset field to given value.

### HasPreset

`func (o *WebScrapeRequest) HasPreset() bool`

HasPreset returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


