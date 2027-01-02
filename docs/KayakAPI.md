# \KayakAPI

All URIs are relative to *https://scrapebadger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**KayakExploreDestinations**](KayakAPI.md#KayakExploreDestinations) | **Get** /v1/kayak/flights/explore | Explore destinations
[**KayakFindPlaces**](KayakAPI.md#KayakFindPlaces) | **Get** /v1/kayak/places | Find places
[**KayakGetCarPriceCalendar**](KayakAPI.md#KayakGetCarPriceCalendar) | **Get** /v1/kayak/cars/calendar | Get car price calendar
[**KayakGetFlightPriceCalendar**](KayakAPI.md#KayakGetFlightPriceCalendar) | **Get** /v1/kayak/flights/calendar | Get flight price calendar
[**KayakGetHotel**](KayakAPI.md#KayakGetHotel) | **Get** /v1/kayak/hotels/{hotel_id} | Get hotel
[**KayakGetHotelCalendar**](KayakAPI.md#KayakGetHotelCalendar) | **Get** /v1/kayak/hotels/calendar | Get hotel calendar
[**KayakGetHotelRates**](KayakAPI.md#KayakGetHotelRates) | **Get** /v1/kayak/hotels/{hotel_id}/rates | Get hotel rates
[**KayakGetHotelReviews**](KayakAPI.md#KayakGetHotelReviews) | **Get** /v1/kayak/hotels/{hotel_id}/reviews | Get hotel reviews
[**KayakKayakScraperHealthCheck**](KayakAPI.md#KayakKayakScraperHealthCheck) | **Get** /v1/kayak/health | Kayak scraper health check
[**KayakKayakScraperHealthCheckHead**](KayakAPI.md#KayakKayakScraperHealthCheckHead) | **Head** /v1/kayak/health | Kayak scraper health check
[**KayakListMarkets**](KayakAPI.md#KayakListMarkets) | **Get** /v1/kayak/markets | List markets
[**KayakSearchFlights**](KayakAPI.md#KayakSearchFlights) | **Get** /v1/kayak/flights/search | Search flights
[**KayakSearchHotels**](KayakAPI.md#KayakSearchHotels) | **Get** /v1/kayak/hotels/search | Search hotels
[**KayakSearchRentalCars**](KayakAPI.md#KayakSearchRentalCars) | **Get** /v1/kayak/cars/search | Search rental cars



## KayakExploreDestinations

> KayakExplore KayakExploreDestinations(ctx).Origin(origin).DepartureDate(departureDate).ReturnDate(returnDate).MinDays(minDays).MaxDays(maxDays).MaxPrice(maxPrice).Nonstop(nonstop).Limit(limit).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Explore destinations



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	origin := "origin_example" // string | Airport or city code to leave from.
	departureDate := time.Now() // string | First day of the period to travel in; with `return_date`. As YYYY-MM-DD, at most a year ahead. (optional)
	returnDate := time.Now() // string | Last day of the period; with `departure_date`. As YYYY-MM-DD, at most a year ahead. (optional)
	minDays := int64(789) // int64 | Shortest trip, in days. (optional)
	maxDays := int64(789) // int64 | Longest trip, in days. (optional)
	maxPrice := int64(789) // int64 | Highest price, in the market's currency. (optional)
	nonstop := true // bool | Only nonstop flights. (optional) (default to false)
	limit := int64(789) // int64 | Destinations in the answer. (optional) (default to 100)
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakExploreDestinations(context.Background()).Origin(origin).DepartureDate(departureDate).ReturnDate(returnDate).MinDays(minDays).MaxDays(maxDays).MaxPrice(maxPrice).Nonstop(nonstop).Limit(limit).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakExploreDestinations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakExploreDestinations`: KayakExplore
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakExploreDestinations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakExploreDestinationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **origin** | **string** | Airport or city code to leave from. | 
 **departureDate** | **string** | First day of the period to travel in; with &#x60;return_date&#x60;. As YYYY-MM-DD, at most a year ahead. | 
 **returnDate** | **string** | Last day of the period; with &#x60;departure_date&#x60;. As YYYY-MM-DD, at most a year ahead. | 
 **minDays** | **int64** | Shortest trip, in days. | 
 **maxDays** | **int64** | Longest trip, in days. | 
 **maxPrice** | **int64** | Highest price, in the market&#39;s currency. | 
 **nonstop** | **bool** | Only nonstop flights. | [default to false]
 **limit** | **int64** | Destinations in the answer. | [default to 100]
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakExplore**](KayakExplore.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakFindPlaces

> KayakPlaces KayakFindPlaces(ctx).Query(query).Type_(type_).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Find places



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	query := "query_example" // string | A place's name or an airport code.
	type_ := "type__example" // string | Only airports, or only cities. (optional) (default to "any")
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakFindPlaces(context.Background()).Query(query).Type_(type_).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakFindPlaces``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakFindPlaces`: KayakPlaces
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakFindPlaces`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakFindPlacesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **string** | A place&#39;s name or an airport code. | 
 **type_** | **string** | Only airports, or only cities. | [default to &quot;any&quot;]
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakPlaces**](KayakPlaces.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakGetCarPriceCalendar

> KayakCalendar KayakGetCarPriceCalendar(ctx).Location(location).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Get car price calendar



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	location := "location_example" // string | An airport code, a `place_id` of `/v1/kayak/places` (airport or city), or a name.
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakGetCarPriceCalendar(context.Background()).Location(location).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakGetCarPriceCalendar``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakGetCarPriceCalendar`: KayakCalendar
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakGetCarPriceCalendar`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakGetCarPriceCalendarRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **location** | **string** | An airport code, a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; (airport or city), or a name. | 
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakCalendar**](KayakCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakGetFlightPriceCalendar

> KayakCalendar KayakGetFlightPriceCalendar(ctx).Origin(origin).Destination(destination).TripType(tripType).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Get flight price calendar



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	origin := "origin_example" // string | Airport or city code to leave from.
	destination := "destination_example" // string | Airport or city code to fly to.
	tripType := "tripType_example" // string | Prices of a round trip or of one way. (optional) (default to "round_trip")
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakGetFlightPriceCalendar(context.Background()).Origin(origin).Destination(destination).TripType(tripType).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakGetFlightPriceCalendar``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakGetFlightPriceCalendar`: KayakCalendar
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakGetFlightPriceCalendar`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakGetFlightPriceCalendarRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **origin** | **string** | Airport or city code to leave from. | 
 **destination** | **string** | Airport or city code to fly to. | 
 **tripType** | **string** | Prices of a round trip or of one way. | [default to &quot;round_trip&quot;]
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakCalendar**](KayakCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakGetHotel

> KayakHotelDetails KayakGetHotel(ctx, hotelId).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Get hotel



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	hotelId := int64(789) // int64 | The hotel's id, `hotel_id` of a hotel search, such as 25341.
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakGetHotel(context.Background(), hotelId).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakGetHotel``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakGetHotel`: KayakHotelDetails
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakGetHotel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hotelId** | **int64** | The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. | 

### Other Parameters

Other parameters are passed through a pointer to a apiKayakGetHotelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakHotelDetails**](KayakHotelDetails.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakGetHotelCalendar

> KayakHotelCalendar KayakGetHotelCalendar(ctx).Destination(destination).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Get hotel calendar



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	destination := "destination_example" // string | A city: a `place_id` of `/v1/kayak/places` such as `city:28501`, or a name such as `London`, for which the first match is taken. Kayak has no such calendar for a region, an airport or a landmark.
	market := "market_example" // string | The country site to ask, as a two-letter code: each has a calendar of its own. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakGetHotelCalendar(context.Background()).Destination(destination).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakGetHotelCalendar``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakGetHotelCalendar`: KayakHotelCalendar
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakGetHotelCalendar`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakGetHotelCalendarRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **destination** | **string** | A city: a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; such as &#x60;city:28501&#x60;, or a name such as &#x60;London&#x60;, for which the first match is taken. Kayak has no such calendar for a region, an airport or a landmark. | 
 **market** | **string** | The country site to ask, as a two-letter code: each has a calendar of its own. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakHotelCalendar**](KayakHotelCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakGetHotelRates

> KayakHotelRates KayakGetHotelRates(ctx, hotelId).CheckIn(checkIn).CheckOut(checkOut).Adults(adults).Rooms(rooms).ChildrenAges(childrenAges).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Get hotel rates



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	hotelId := int64(789) // int64 | The hotel's id, `hotel_id` of a hotel search, such as 25341.
	checkIn := time.Now() // string | First night. As YYYY-MM-DD, at most a year ahead.
	checkOut := time.Now() // string | Day of departure. As YYYY-MM-DD, at most a year ahead.
	adults := int64(789) // int64 | Adults in all rooms. (optional) (default to 2)
	rooms := int64(789) // int64 | Rooms. (optional) (default to 1)
	childrenAges := "childrenAges_example" // string | Ages of the children, separated by commas, such as `4,9`. (optional)
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakGetHotelRates(context.Background(), hotelId).CheckIn(checkIn).CheckOut(checkOut).Adults(adults).Rooms(rooms).ChildrenAges(childrenAges).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakGetHotelRates``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakGetHotelRates`: KayakHotelRates
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakGetHotelRates`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hotelId** | **int64** | The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. | 

### Other Parameters

Other parameters are passed through a pointer to a apiKayakGetHotelRatesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **checkIn** | **string** | First night. As YYYY-MM-DD, at most a year ahead. | 
 **checkOut** | **string** | Day of departure. As YYYY-MM-DD, at most a year ahead. | 
 **adults** | **int64** | Adults in all rooms. | [default to 2]
 **rooms** | **int64** | Rooms. | [default to 1]
 **childrenAges** | **string** | Ages of the children, separated by commas, such as &#x60;4,9&#x60;. | 
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakHotelRates**](KayakHotelRates.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakGetHotelReviews

> KayakHotelReviews KayakGetHotelReviews(ctx, hotelId).TravelerType(travelerType).MinScore(minScore).MaxScore(maxScore).Months(months).Query(query).Page(page).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Get hotel reviews



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	hotelId := int64(789) // int64 | The hotel's id, `hotel_id` of a hotel search, such as 25341.
	travelerType := "travelerType_example" // string | Only reviews by these travelers. (optional)
	minScore := int64(789) // int64 | Lowest score out of 10. (optional) (default to 0)
	maxScore := int64(789) // int64 | Highest score out of 10. (optional) (default to 10)
	months := "months_example" // string | Only stays in these months, as numbers separated by commas: `6,7,8`. (optional)
	query := "query_example" // string | Only reviews with this text. (optional)
	page := int64(789) // int64 | The page, from 1. (optional) (default to 1)
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakGetHotelReviews(context.Background(), hotelId).TravelerType(travelerType).MinScore(minScore).MaxScore(maxScore).Months(months).Query(query).Page(page).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakGetHotelReviews``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakGetHotelReviews`: KayakHotelReviews
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakGetHotelReviews`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hotelId** | **int64** | The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. | 

### Other Parameters

Other parameters are passed through a pointer to a apiKayakGetHotelReviewsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **travelerType** | **string** | Only reviews by these travelers. | 
 **minScore** | **int64** | Lowest score out of 10. | [default to 0]
 **maxScore** | **int64** | Highest score out of 10. | [default to 10]
 **months** | **string** | Only stays in these months, as numbers separated by commas: &#x60;6,7,8&#x60;. | 
 **query** | **string** | Only reviews with this text. | 
 **page** | **int64** | The page, from 1. | [default to 1]
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakHotelReviews**](KayakHotelReviews.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakKayakScraperHealthCheck

> interface{} KayakKayakScraperHealthCheck(ctx).Execute()

Kayak scraper health check



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakKayakScraperHealthCheck(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakKayakScraperHealthCheck``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakKayakScraperHealthCheck`: interface{}
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakKayakScraperHealthCheck`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiKayakKayakScraperHealthCheckRequest struct via the builder pattern


### Return type

**interface{}**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakKayakScraperHealthCheckHead

> interface{} KayakKayakScraperHealthCheckHead(ctx).Execute()

Kayak scraper health check



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakKayakScraperHealthCheckHead(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakKayakScraperHealthCheckHead``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakKayakScraperHealthCheckHead`: interface{}
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakKayakScraperHealthCheckHead`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiKayakKayakScraperHealthCheckHeadRequest struct via the builder pattern


### Return type

**interface{}**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakListMarkets

> KayakMarkets KayakListMarkets(ctx).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

List markets



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakListMarkets(context.Background()).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakListMarkets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakListMarkets`: KayakMarkets
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakListMarkets`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakListMarketsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakMarkets**](KayakMarkets.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakSearchFlights

> KayakFlightSearch KayakSearchFlights(ctx).Origin(origin).Destination(destination).DepartureDate(departureDate).ReturnDate(returnDate).Legs(legs).FlexibleDates(flexibleDates).NearbyOriginAirports(nearbyOriginAirports).NearbyDestinationAirports(nearbyDestinationAirports).CabinClass(cabinClass).Adults(adults).ChildrenAges(childrenAges).InfantsOnLap(infantsOnLap).Sort(sort).Stops(stops).Airlines(airlines).ExcludeAirlines(excludeAirlines).Alliance(alliance).Providers(providers).MinPrice(minPrice).MaxPrice(maxPrice).MaxDurationMinutes(maxDurationMinutes).CarryOnIncluded(carryOnIncluded).CheckedBagIncluded(checkedBagIncluded).Page(page).Limit(limit).MaxOffers(maxOffers).MaxWait(maxWait).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Search flights



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	origin := "origin_example" // string | Airport or city code to leave from, such as JFK or NYC. Required without `legs`. (optional)
	destination := "destination_example" // string | Airport or city code to fly to. Required without `legs`. (optional)
	departureDate := time.Now() // string | Day of the first flight. Required without `legs`. As YYYY-MM-DD, at most a year ahead. (optional)
	returnDate := time.Now() // string | Day of the flight back; leave it out for one way. As YYYY-MM-DD, at most a year ahead. (optional)
	legs := "legs_example" // string | A multi-city trip of 2 to 6 flights instead of the four parameters above: `NYC-LON:2027-03-10,LON-PAR:2027-03-15`. (optional)
	flexibleDates := "flexibleDates_example" // string | Also search the days around. (optional) (default to "exact")
	nearbyOriginAirports := true // bool | Also search airports near the origin. (optional) (default to false)
	nearbyDestinationAirports := true // bool | Also search airports near the destination. (optional) (default to false)
	cabinClass := "cabinClass_example" // string | Cabin. (optional) (default to "economy")
	adults := int64(789) // int64 | Travelers of 18 or older. At most 9 travelers in all. (optional) (default to 1)
	childrenAges := "childrenAges_example" // string | Ages (0 to 17) of the children with a seat of their own, separated by commas, such as `4,9`. (optional)
	infantsOnLap := int64(789) // int64 | Infants under 2 without a seat, at most one for each adult. (optional) (default to 0)
	sort := "sort_example" // string | Order of the results. (optional) (default to "best")
	stops := "stops_example" // string | Most stops in each direction. (optional) (default to "any")
	airlines := "airlines_example" // string | Only these airlines, as IATA codes separated by commas: `BA,AA`. (optional)
	excludeAirlines := "excludeAirlines_example" // string | Not these airlines: `FR,U2`. Not together with `airlines`. (optional)
	alliance := "alliance_example" // string | Only airlines of this alliance. (optional)
	providers := "providers_example" // string | Only offers of these providers: ids from `filters.providers`, separated by commas. (optional)
	minPrice := int64(789) // int64 | Lowest price, in the market's currency. (optional)
	maxPrice := int64(789) // int64 | Highest price, in the market's currency. (optional)
	maxDurationMinutes := int64(789) // int64 | Longest flight time of a direction, in minutes. (optional)
	carryOnIncluded := true // bool | Only fares with a carry-on bag. (optional) (default to false)
	checkedBagIncluded := true // bool | Only fares with a checked bag. (optional) (default to false)
	page := int64(789) // int64 | The page, from 1. (optional) (default to 1)
	limit := int64(789) // int64 | Results on a page. (optional) (default to 20)
	maxOffers := int64(789) // int64 | How many offers to list for each result. (optional) (default to 5)
	maxWait := int64(789) // int64 | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`. (optional) (default to 30)
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakSearchFlights(context.Background()).Origin(origin).Destination(destination).DepartureDate(departureDate).ReturnDate(returnDate).Legs(legs).FlexibleDates(flexibleDates).NearbyOriginAirports(nearbyOriginAirports).NearbyDestinationAirports(nearbyDestinationAirports).CabinClass(cabinClass).Adults(adults).ChildrenAges(childrenAges).InfantsOnLap(infantsOnLap).Sort(sort).Stops(stops).Airlines(airlines).ExcludeAirlines(excludeAirlines).Alliance(alliance).Providers(providers).MinPrice(minPrice).MaxPrice(maxPrice).MaxDurationMinutes(maxDurationMinutes).CarryOnIncluded(carryOnIncluded).CheckedBagIncluded(checkedBagIncluded).Page(page).Limit(limit).MaxOffers(maxOffers).MaxWait(maxWait).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakSearchFlights``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakSearchFlights`: KayakFlightSearch
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakSearchFlights`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakSearchFlightsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **origin** | **string** | Airport or city code to leave from, such as JFK or NYC. Required without &#x60;legs&#x60;. | 
 **destination** | **string** | Airport or city code to fly to. Required without &#x60;legs&#x60;. | 
 **departureDate** | **string** | Day of the first flight. Required without &#x60;legs&#x60;. As YYYY-MM-DD, at most a year ahead. | 
 **returnDate** | **string** | Day of the flight back; leave it out for one way. As YYYY-MM-DD, at most a year ahead. | 
 **legs** | **string** | A multi-city trip of 2 to 6 flights instead of the four parameters above: &#x60;NYC-LON:2027-03-10,LON-PAR:2027-03-15&#x60;. | 
 **flexibleDates** | **string** | Also search the days around. | [default to &quot;exact&quot;]
 **nearbyOriginAirports** | **bool** | Also search airports near the origin. | [default to false]
 **nearbyDestinationAirports** | **bool** | Also search airports near the destination. | [default to false]
 **cabinClass** | **string** | Cabin. | [default to &quot;economy&quot;]
 **adults** | **int64** | Travelers of 18 or older. At most 9 travelers in all. | [default to 1]
 **childrenAges** | **string** | Ages (0 to 17) of the children with a seat of their own, separated by commas, such as &#x60;4,9&#x60;. | 
 **infantsOnLap** | **int64** | Infants under 2 without a seat, at most one for each adult. | [default to 0]
 **sort** | **string** | Order of the results. | [default to &quot;best&quot;]
 **stops** | **string** | Most stops in each direction. | [default to &quot;any&quot;]
 **airlines** | **string** | Only these airlines, as IATA codes separated by commas: &#x60;BA,AA&#x60;. | 
 **excludeAirlines** | **string** | Not these airlines: &#x60;FR,U2&#x60;. Not together with &#x60;airlines&#x60;. | 
 **alliance** | **string** | Only airlines of this alliance. | 
 **providers** | **string** | Only offers of these providers: ids from &#x60;filters.providers&#x60;, separated by commas. | 
 **minPrice** | **int64** | Lowest price, in the market&#39;s currency. | 
 **maxPrice** | **int64** | Highest price, in the market&#39;s currency. | 
 **maxDurationMinutes** | **int64** | Longest flight time of a direction, in minutes. | 
 **carryOnIncluded** | **bool** | Only fares with a carry-on bag. | [default to false]
 **checkedBagIncluded** | **bool** | Only fares with a checked bag. | [default to false]
 **page** | **int64** | The page, from 1. | [default to 1]
 **limit** | **int64** | Results on a page. | [default to 20]
 **maxOffers** | **int64** | How many offers to list for each result. | [default to 5]
 **maxWait** | **int64** | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [default to 30]
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakFlightSearch**](KayakFlightSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakSearchHotels

> KayakHotelSearch KayakSearchHotels(ctx).Destination(destination).CheckIn(checkIn).CheckOut(checkOut).Adults(adults).Rooms(rooms).ChildrenAges(childrenAges).Sort(sort).MinStars(minStars).MinRating(minRating).MinPrice(minPrice).MaxPrice(maxPrice).FreeCancellation(freeCancellation).FreeBreakfast(freeBreakfast).FreeParking(freeParking).PayLater(payLater).Amenities(amenities).PropertyTypes(propertyTypes).Neighborhoods(neighborhoods).Providers(providers).Page(page).MaxOffers(maxOffers).MaxWait(maxWait).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Search hotels



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	destination := "destination_example" // string | Where: a `place_id` of `/v1/kayak/places` such as `city:28501`, an airport code, or a name such as `London`, for which the first match is taken.
	checkIn := time.Now() // string | First night. As YYYY-MM-DD, at most a year ahead.
	checkOut := time.Now() // string | Day of departure. As YYYY-MM-DD, at most a year ahead.
	adults := int64(789) // int64 | Adults in all rooms. (optional) (default to 2)
	rooms := int64(789) // int64 | Rooms. (optional) (default to 1)
	childrenAges := "childrenAges_example" // string | Ages of the children, separated by commas, such as `4,9`. (optional)
	sort := "sort_example" // string | Order of the results. (optional) (default to "recommended")
	minStars := int64(789) // int64 | Fewest stars. (optional)
	minRating := int64(789) // int64 | Lowest guest score out of 10. (optional)
	minPrice := int64(789) // int64 | Lowest price, in the market's currency. (optional)
	maxPrice := int64(789) // int64 | Highest price, in the market's currency. (optional)
	freeCancellation := true // bool | Only offers with free cancellation. (optional) (default to false)
	freeBreakfast := true // bool | Only offers with breakfast. (optional) (default to false)
	freeParking := true // bool | Only hotels with free parking. (optional) (default to false)
	payLater := true // bool | Only offers paid at the hotel. (optional) (default to false)
	amenities := "amenities_example" // string | Only hotels with these amenities: ids from `filters.amenities`, separated by commas, such as `wifi,pool`. (optional)
	propertyTypes := "propertyTypes_example" // string | Only these types: ids from `filters.property_types`, such as `hotel,hostel`. (optional)
	neighborhoods := "neighborhoods_example" // string | Only these neighborhoods: ids from `filters.neighborhoods`. (optional)
	providers := "providers_example" // string | Only offers of these providers: ids from `filters.providers`. (optional)
	page := int64(789) // int64 | The page, from 1. (optional) (default to 1)
	maxOffers := int64(789) // int64 | How many offers to list for each result. (optional) (default to 5)
	maxWait := int64(789) // int64 | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`. (optional) (default to 30)
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakSearchHotels(context.Background()).Destination(destination).CheckIn(checkIn).CheckOut(checkOut).Adults(adults).Rooms(rooms).ChildrenAges(childrenAges).Sort(sort).MinStars(minStars).MinRating(minRating).MinPrice(minPrice).MaxPrice(maxPrice).FreeCancellation(freeCancellation).FreeBreakfast(freeBreakfast).FreeParking(freeParking).PayLater(payLater).Amenities(amenities).PropertyTypes(propertyTypes).Neighborhoods(neighborhoods).Providers(providers).Page(page).MaxOffers(maxOffers).MaxWait(maxWait).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakSearchHotels``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakSearchHotels`: KayakHotelSearch
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakSearchHotels`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakSearchHotelsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **destination** | **string** | Where: a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; such as &#x60;city:28501&#x60;, an airport code, or a name such as &#x60;London&#x60;, for which the first match is taken. | 
 **checkIn** | **string** | First night. As YYYY-MM-DD, at most a year ahead. | 
 **checkOut** | **string** | Day of departure. As YYYY-MM-DD, at most a year ahead. | 
 **adults** | **int64** | Adults in all rooms. | [default to 2]
 **rooms** | **int64** | Rooms. | [default to 1]
 **childrenAges** | **string** | Ages of the children, separated by commas, such as &#x60;4,9&#x60;. | 
 **sort** | **string** | Order of the results. | [default to &quot;recommended&quot;]
 **minStars** | **int64** | Fewest stars. | 
 **minRating** | **int64** | Lowest guest score out of 10. | 
 **minPrice** | **int64** | Lowest price, in the market&#39;s currency. | 
 **maxPrice** | **int64** | Highest price, in the market&#39;s currency. | 
 **freeCancellation** | **bool** | Only offers with free cancellation. | [default to false]
 **freeBreakfast** | **bool** | Only offers with breakfast. | [default to false]
 **freeParking** | **bool** | Only hotels with free parking. | [default to false]
 **payLater** | **bool** | Only offers paid at the hotel. | [default to false]
 **amenities** | **string** | Only hotels with these amenities: ids from &#x60;filters.amenities&#x60;, separated by commas, such as &#x60;wifi,pool&#x60;. | 
 **propertyTypes** | **string** | Only these types: ids from &#x60;filters.property_types&#x60;, such as &#x60;hotel,hostel&#x60;. | 
 **neighborhoods** | **string** | Only these neighborhoods: ids from &#x60;filters.neighborhoods&#x60;. | 
 **providers** | **string** | Only offers of these providers: ids from &#x60;filters.providers&#x60;. | 
 **page** | **int64** | The page, from 1. | [default to 1]
 **maxOffers** | **int64** | How many offers to list for each result. | [default to 5]
 **maxWait** | **int64** | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [default to 30]
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakHotelSearch**](KayakHotelSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## KayakSearchRentalCars

> KayakCarSearch KayakSearchRentalCars(ctx).PickUpLocation(pickUpLocation).PickUpDate(pickUpDate).DropOffDate(dropOffDate).DropOffLocation(dropOffLocation).PickUpTime(pickUpTime).DropOffTime(dropOffTime).DriverAge(driverAge).Sort(sort).CarClasses(carClasses).Agencies(agencies).Transmission(transmission).FuelTypes(fuelTypes).PaymentTypes(paymentTypes).Providers(providers).FreeCancellation(freeCancellation).MinPrice(minPrice).MaxPrice(maxPrice).Page(page).Limit(limit).MaxOffers(maxOffers).MaxWait(maxWait).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()

Search rental cars



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/scrape-badger/scrapebadger-go"
)

func main() {
	pickUpLocation := "pickUpLocation_example" // string | Where to pick the car up: an airport code such as LAX, a `place_id` of `/v1/kayak/places` (airport or city), or a name.
	pickUpDate := time.Now() // string | Day of the pick-up. As YYYY-MM-DD, at most a year ahead.
	dropOffDate := time.Now() // string | Day of the return. As YYYY-MM-DD, at most a year ahead.
	dropOffLocation := "dropOffLocation_example" // string | Where to return it, when elsewhere. (optional)
	pickUpTime := "pickUpTime_example" // string | Local time, on the hour or half hour. (optional) (default to "12:00")
	dropOffTime := "dropOffTime_example" // string | Local time, on the hour or half hour. (optional) (default to "12:00")
	driverAge := int64(789) // int64 | The driver's age: young and old drivers pay more. (optional)
	sort := "sort_example" // string | Order of the results. (optional) (default to "recommended")
	carClasses := "carClasses_example" // string | Only these classes: ids from `filters.classes`, separated by commas, such as `small,suv`. (optional)
	agencies := "agencies_example" // string | Only these rental companies: ids from `filters.agencies`, such as `avis,hertz`. (optional)
	transmission := "transmission_example" // string | Only this transmission. (optional)
	fuelTypes := "fuelTypes_example" // string | Only these: ids from `filters.fuel_types`, such as `Hybrid,Electric`. (optional)
	paymentTypes := "paymentTypes_example" // string | Only these: ids from `filters.payment_types`, such as `POSTPAY`. (optional)
	providers := "providers_example" // string | Only offers of these providers: ids from `filters.providers`. (optional)
	freeCancellation := true // bool | Only offers with free cancellation. (optional) (default to false)
	minPrice := int64(789) // int64 | Lowest price, in the market's currency. (optional)
	maxPrice := int64(789) // int64 | Highest price, in the market's currency. (optional)
	page := int64(789) // int64 | The page, from 1. (optional) (default to 1)
	limit := int64(789) // int64 | Results on a page. (optional) (default to 15)
	maxOffers := int64(789) // int64 | How many offers to list for each result. (optional) (default to 5)
	maxWait := int64(789) // int64 | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`. (optional) (default to 30)
	market := "market_example" // string | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`. (optional) (default to "us")
	prefer := "respond-async, wait=25" // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait. (optional)
	xCallbackURL := "xCallbackURL_example" // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`. (optional)
	idempotencyKey := "idempotencyKey_example" // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`. (optional)
	async := true // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper. (optional)
	asyncWait := int64(789) // int64 | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper. (optional)
	callbackUrl := "callbackUrl_example" // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper. (optional)
	idempotencyKey2 := "idempotencyKey_example" // string | Query form of `Idempotency-Key`. Not sent to the scraper. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KayakAPI.KayakSearchRentalCars(context.Background()).PickUpLocation(pickUpLocation).PickUpDate(pickUpDate).DropOffDate(dropOffDate).DropOffLocation(dropOffLocation).PickUpTime(pickUpTime).DropOffTime(dropOffTime).DriverAge(driverAge).Sort(sort).CarClasses(carClasses).Agencies(agencies).Transmission(transmission).FuelTypes(fuelTypes).PaymentTypes(paymentTypes).Providers(providers).FreeCancellation(freeCancellation).MinPrice(minPrice).MaxPrice(maxPrice).Page(page).Limit(limit).MaxOffers(maxOffers).MaxWait(maxWait).Market(market).Prefer(prefer).XCallbackURL(xCallbackURL).IdempotencyKey(idempotencyKey).Async(async).AsyncWait(asyncWait).CallbackUrl(callbackUrl).IdempotencyKey2(idempotencyKey2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KayakAPI.KayakSearchRentalCars``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `KayakSearchRentalCars`: KayakCarSearch
	fmt.Fprintf(os.Stdout, "Response from `KayakAPI.KayakSearchRentalCars`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiKayakSearchRentalCarsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pickUpLocation** | **string** | Where to pick the car up: an airport code such as LAX, a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; (airport or city), or a name. | 
 **pickUpDate** | **string** | Day of the pick-up. As YYYY-MM-DD, at most a year ahead. | 
 **dropOffDate** | **string** | Day of the return. As YYYY-MM-DD, at most a year ahead. | 
 **dropOffLocation** | **string** | Where to return it, when elsewhere. | 
 **pickUpTime** | **string** | Local time, on the hour or half hour. | [default to &quot;12:00&quot;]
 **dropOffTime** | **string** | Local time, on the hour or half hour. | [default to &quot;12:00&quot;]
 **driverAge** | **int64** | The driver&#39;s age: young and old drivers pay more. | 
 **sort** | **string** | Order of the results. | [default to &quot;recommended&quot;]
 **carClasses** | **string** | Only these classes: ids from &#x60;filters.classes&#x60;, separated by commas, such as &#x60;small,suv&#x60;. | 
 **agencies** | **string** | Only these rental companies: ids from &#x60;filters.agencies&#x60;, such as &#x60;avis,hertz&#x60;. | 
 **transmission** | **string** | Only this transmission. | 
 **fuelTypes** | **string** | Only these: ids from &#x60;filters.fuel_types&#x60;, such as &#x60;Hybrid,Electric&#x60;. | 
 **paymentTypes** | **string** | Only these: ids from &#x60;filters.payment_types&#x60;, such as &#x60;POSTPAY&#x60;. | 
 **providers** | **string** | Only offers of these providers: ids from &#x60;filters.providers&#x60;. | 
 **freeCancellation** | **bool** | Only offers with free cancellation. | [default to false]
 **minPrice** | **int64** | Lowest price, in the market&#39;s currency. | 
 **maxPrice** | **int64** | Highest price, in the market&#39;s currency. | 
 **page** | **int64** | The page, from 1. | [default to 1]
 **limit** | **int64** | Results on a page. | [default to 15]
 **maxOffers** | **int64** | How many offers to list for each result. | [default to 5]
 **maxWait** | **int64** | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [default to 30]
 **market** | **string** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [default to &quot;us&quot;]
 **prefer** | **string** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | 
 **xCallbackURL** | **string** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | 
 **idempotencyKey** | **string** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | 
 **async** | **bool** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | 
 **asyncWait** | **int64** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | 
 **callbackUrl** | **string** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | 
 **idempotencyKey2** | **string** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | 

### Return type

[**KayakCarSearch**](KayakCarSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

