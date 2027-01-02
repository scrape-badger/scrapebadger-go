# KayakFlightLeg

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DepartureAirport** | [**KayakAirport**](KayakAirport.md) |  | 
**ArrivalAirport** | [**KayakAirport**](KayakAirport.md) |  | 
**DepartureTime** | **string** | Local time of the airport, without an offset. | 
**ArrivalTime** | **string** | Local time of the airport, without an offset. | 
**DurationMinutes** | **int64** |  | 
**Stops** | **int64** |  | 
**Segments** | [**[]KayakFlightSegment**](KayakFlightSegment.md) |  | 

## Methods

### NewKayakFlightLeg

`func NewKayakFlightLeg(departureAirport KayakAirport, arrivalAirport KayakAirport, departureTime string, arrivalTime string, durationMinutes int64, stops int64, segments []KayakFlightSegment, ) *KayakFlightLeg`

NewKayakFlightLeg instantiates a new KayakFlightLeg object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakFlightLegWithDefaults

`func NewKayakFlightLegWithDefaults() *KayakFlightLeg`

NewKayakFlightLegWithDefaults instantiates a new KayakFlightLeg object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDepartureAirport

`func (o *KayakFlightLeg) GetDepartureAirport() KayakAirport`

GetDepartureAirport returns the DepartureAirport field if non-nil, zero value otherwise.

### GetDepartureAirportOk

`func (o *KayakFlightLeg) GetDepartureAirportOk() (*KayakAirport, bool)`

GetDepartureAirportOk returns a tuple with the DepartureAirport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDepartureAirport

`func (o *KayakFlightLeg) SetDepartureAirport(v KayakAirport)`

SetDepartureAirport sets DepartureAirport field to given value.


### GetArrivalAirport

`func (o *KayakFlightLeg) GetArrivalAirport() KayakAirport`

GetArrivalAirport returns the ArrivalAirport field if non-nil, zero value otherwise.

### GetArrivalAirportOk

`func (o *KayakFlightLeg) GetArrivalAirportOk() (*KayakAirport, bool)`

GetArrivalAirportOk returns a tuple with the ArrivalAirport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArrivalAirport

`func (o *KayakFlightLeg) SetArrivalAirport(v KayakAirport)`

SetArrivalAirport sets ArrivalAirport field to given value.


### GetDepartureTime

`func (o *KayakFlightLeg) GetDepartureTime() string`

GetDepartureTime returns the DepartureTime field if non-nil, zero value otherwise.

### GetDepartureTimeOk

`func (o *KayakFlightLeg) GetDepartureTimeOk() (*string, bool)`

GetDepartureTimeOk returns a tuple with the DepartureTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDepartureTime

`func (o *KayakFlightLeg) SetDepartureTime(v string)`

SetDepartureTime sets DepartureTime field to given value.


### GetArrivalTime

`func (o *KayakFlightLeg) GetArrivalTime() string`

GetArrivalTime returns the ArrivalTime field if non-nil, zero value otherwise.

### GetArrivalTimeOk

`func (o *KayakFlightLeg) GetArrivalTimeOk() (*string, bool)`

GetArrivalTimeOk returns a tuple with the ArrivalTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArrivalTime

`func (o *KayakFlightLeg) SetArrivalTime(v string)`

SetArrivalTime sets ArrivalTime field to given value.


### GetDurationMinutes

`func (o *KayakFlightLeg) GetDurationMinutes() int64`

GetDurationMinutes returns the DurationMinutes field if non-nil, zero value otherwise.

### GetDurationMinutesOk

`func (o *KayakFlightLeg) GetDurationMinutesOk() (*int64, bool)`

GetDurationMinutesOk returns a tuple with the DurationMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMinutes

`func (o *KayakFlightLeg) SetDurationMinutes(v int64)`

SetDurationMinutes sets DurationMinutes field to given value.


### GetStops

`func (o *KayakFlightLeg) GetStops() int64`

GetStops returns the Stops field if non-nil, zero value otherwise.

### GetStopsOk

`func (o *KayakFlightLeg) GetStopsOk() (*int64, bool)`

GetStopsOk returns a tuple with the Stops field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStops

`func (o *KayakFlightLeg) SetStops(v int64)`

SetStops sets Stops field to given value.


### GetSegments

`func (o *KayakFlightLeg) GetSegments() []KayakFlightSegment`

GetSegments returns the Segments field if non-nil, zero value otherwise.

### GetSegmentsOk

`func (o *KayakFlightLeg) GetSegmentsOk() (*[]KayakFlightSegment, bool)`

GetSegmentsOk returns a tuple with the Segments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSegments

`func (o *KayakFlightLeg) SetSegments(v []KayakFlightSegment)`

SetSegments sets Segments field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


