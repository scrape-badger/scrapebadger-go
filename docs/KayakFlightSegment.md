# KayakFlightSegment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Airline** | [**KayakAirline**](KayakAirline.md) |  | 
**FlightNumber** | **string** |  | 
**OperatedBy** | **NullableString** |  | 
**DepartureAirport** | [**KayakAirport**](KayakAirport.md) |  | 
**ArrivalAirport** | [**KayakAirport**](KayakAirport.md) |  | 
**DepartureTime** | **string** | Local time of the airport, without an offset. | 
**ArrivalTime** | **string** | Local time of the airport, without an offset. | 
**DurationMinutes** | **int64** |  | 
**Aircraft** | **NullableString** |  | 
**Overnight** | **bool** |  | 
**LayoverMinutes** | **NullableInt64** | The wait before the next segment, null on the last one. | 

## Methods

### NewKayakFlightSegment

`func NewKayakFlightSegment(airline KayakAirline, flightNumber string, operatedBy NullableString, departureAirport KayakAirport, arrivalAirport KayakAirport, departureTime string, arrivalTime string, durationMinutes int64, aircraft NullableString, overnight bool, layoverMinutes NullableInt64, ) *KayakFlightSegment`

NewKayakFlightSegment instantiates a new KayakFlightSegment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKayakFlightSegmentWithDefaults

`func NewKayakFlightSegmentWithDefaults() *KayakFlightSegment`

NewKayakFlightSegmentWithDefaults instantiates a new KayakFlightSegment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAirline

`func (o *KayakFlightSegment) GetAirline() KayakAirline`

GetAirline returns the Airline field if non-nil, zero value otherwise.

### GetAirlineOk

`func (o *KayakFlightSegment) GetAirlineOk() (*KayakAirline, bool)`

GetAirlineOk returns a tuple with the Airline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirline

`func (o *KayakFlightSegment) SetAirline(v KayakAirline)`

SetAirline sets Airline field to given value.


### GetFlightNumber

`func (o *KayakFlightSegment) GetFlightNumber() string`

GetFlightNumber returns the FlightNumber field if non-nil, zero value otherwise.

### GetFlightNumberOk

`func (o *KayakFlightSegment) GetFlightNumberOk() (*string, bool)`

GetFlightNumberOk returns a tuple with the FlightNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlightNumber

`func (o *KayakFlightSegment) SetFlightNumber(v string)`

SetFlightNumber sets FlightNumber field to given value.


### GetOperatedBy

`func (o *KayakFlightSegment) GetOperatedBy() string`

GetOperatedBy returns the OperatedBy field if non-nil, zero value otherwise.

### GetOperatedByOk

`func (o *KayakFlightSegment) GetOperatedByOk() (*string, bool)`

GetOperatedByOk returns a tuple with the OperatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperatedBy

`func (o *KayakFlightSegment) SetOperatedBy(v string)`

SetOperatedBy sets OperatedBy field to given value.


### SetOperatedByNil

`func (o *KayakFlightSegment) SetOperatedByNil(b bool)`

 SetOperatedByNil sets the value for OperatedBy to be an explicit nil

### UnsetOperatedBy
`func (o *KayakFlightSegment) UnsetOperatedBy()`

UnsetOperatedBy ensures that no value is present for OperatedBy, not even an explicit nil
### GetDepartureAirport

`func (o *KayakFlightSegment) GetDepartureAirport() KayakAirport`

GetDepartureAirport returns the DepartureAirport field if non-nil, zero value otherwise.

### GetDepartureAirportOk

`func (o *KayakFlightSegment) GetDepartureAirportOk() (*KayakAirport, bool)`

GetDepartureAirportOk returns a tuple with the DepartureAirport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDepartureAirport

`func (o *KayakFlightSegment) SetDepartureAirport(v KayakAirport)`

SetDepartureAirport sets DepartureAirport field to given value.


### GetArrivalAirport

`func (o *KayakFlightSegment) GetArrivalAirport() KayakAirport`

GetArrivalAirport returns the ArrivalAirport field if non-nil, zero value otherwise.

### GetArrivalAirportOk

`func (o *KayakFlightSegment) GetArrivalAirportOk() (*KayakAirport, bool)`

GetArrivalAirportOk returns a tuple with the ArrivalAirport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArrivalAirport

`func (o *KayakFlightSegment) SetArrivalAirport(v KayakAirport)`

SetArrivalAirport sets ArrivalAirport field to given value.


### GetDepartureTime

`func (o *KayakFlightSegment) GetDepartureTime() string`

GetDepartureTime returns the DepartureTime field if non-nil, zero value otherwise.

### GetDepartureTimeOk

`func (o *KayakFlightSegment) GetDepartureTimeOk() (*string, bool)`

GetDepartureTimeOk returns a tuple with the DepartureTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDepartureTime

`func (o *KayakFlightSegment) SetDepartureTime(v string)`

SetDepartureTime sets DepartureTime field to given value.


### GetArrivalTime

`func (o *KayakFlightSegment) GetArrivalTime() string`

GetArrivalTime returns the ArrivalTime field if non-nil, zero value otherwise.

### GetArrivalTimeOk

`func (o *KayakFlightSegment) GetArrivalTimeOk() (*string, bool)`

GetArrivalTimeOk returns a tuple with the ArrivalTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArrivalTime

`func (o *KayakFlightSegment) SetArrivalTime(v string)`

SetArrivalTime sets ArrivalTime field to given value.


### GetDurationMinutes

`func (o *KayakFlightSegment) GetDurationMinutes() int64`

GetDurationMinutes returns the DurationMinutes field if non-nil, zero value otherwise.

### GetDurationMinutesOk

`func (o *KayakFlightSegment) GetDurationMinutesOk() (*int64, bool)`

GetDurationMinutesOk returns a tuple with the DurationMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMinutes

`func (o *KayakFlightSegment) SetDurationMinutes(v int64)`

SetDurationMinutes sets DurationMinutes field to given value.


### GetAircraft

`func (o *KayakFlightSegment) GetAircraft() string`

GetAircraft returns the Aircraft field if non-nil, zero value otherwise.

### GetAircraftOk

`func (o *KayakFlightSegment) GetAircraftOk() (*string, bool)`

GetAircraftOk returns a tuple with the Aircraft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAircraft

`func (o *KayakFlightSegment) SetAircraft(v string)`

SetAircraft sets Aircraft field to given value.


### SetAircraftNil

`func (o *KayakFlightSegment) SetAircraftNil(b bool)`

 SetAircraftNil sets the value for Aircraft to be an explicit nil

### UnsetAircraft
`func (o *KayakFlightSegment) UnsetAircraft()`

UnsetAircraft ensures that no value is present for Aircraft, not even an explicit nil
### GetOvernight

`func (o *KayakFlightSegment) GetOvernight() bool`

GetOvernight returns the Overnight field if non-nil, zero value otherwise.

### GetOvernightOk

`func (o *KayakFlightSegment) GetOvernightOk() (*bool, bool)`

GetOvernightOk returns a tuple with the Overnight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOvernight

`func (o *KayakFlightSegment) SetOvernight(v bool)`

SetOvernight sets Overnight field to given value.


### GetLayoverMinutes

`func (o *KayakFlightSegment) GetLayoverMinutes() int64`

GetLayoverMinutes returns the LayoverMinutes field if non-nil, zero value otherwise.

### GetLayoverMinutesOk

`func (o *KayakFlightSegment) GetLayoverMinutesOk() (*int64, bool)`

GetLayoverMinutesOk returns a tuple with the LayoverMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLayoverMinutes

`func (o *KayakFlightSegment) SetLayoverMinutes(v int64)`

SetLayoverMinutes sets LayoverMinutes field to given value.


### SetLayoverMinutesNil

`func (o *KayakFlightSegment) SetLayoverMinutesNil(b bool)`

 SetLayoverMinutesNil sets the value for LayoverMinutes to be an explicit nil

### UnsetLayoverMinutes
`func (o *KayakFlightSegment) UnsetLayoverMinutes()`

UnsetLayoverMinutes ensures that no value is present for LayoverMinutes, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


