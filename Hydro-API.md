# Prerequisites
## Authentication & Authorization

The endpoints support authentication using either client credentials or authorization code flow. For system-system integrations, using client credentials is the recommended approach. 

Users working directly with the Hydro API, e.g. from script or command line, may use authorization code flow with their existing user account.

The following claims are necessary, to authenticate and authorize with the Hydro API:

| Type | Usage |
| ------ | ------ |
| vat | The organizational context |
| role | `miljoe_vanda_write`, `miljoe_vanda_operator`, or `miljoe_vanda_admin` |

## Hydro API Endpoints

| Environment | IdP | Endpoint | Swagger | Usage |
| ------ | ------ | ------ | ----- | ----- |
| TEST | https://log-in.test.miljoeportal.dk | https://vandah.test.miljoeportal.dk/api/ | https://vandah.test.miljoeportal.dk/api/swagger/index.html | Internal test environment |
| DEMO | https://log-in.test.miljoeportal.dk | https://vandah.demo.miljoeportal.dk/api/ | https://vandah.demo.miljoeportal.dk/api/swagger/index.html | External test environment. E.g. for operators to test integrations. |
| PROD | https://log-in.miljoeportal.dk | https://vandah.miljoeportal.dk/api/ | https://miljoeportal.dk/api/swagger/index.html | Used for production |

# Getting Started

1. Get client credentials from DMP Support (support@mlijoeportal.dk) to authenticate with the endpoint. Authorization code flow is also supported.
1. 

# Use Cases
The Swagger endpoint describes the purpose of each methods in the Hydro API. The following details specific, common use cases for the Hydro API.

## Get a List of Existing Stations

**Required Roles** None

To get a list of existing `Hydrometry` stations, call `GET /stations`

It supports several query parameters to filter the returned list. See swagger for details.

## Create a Station

**Required Roles** `miljoe_vanda_admin` or `miljoe_vanda_operator`

### Request
A station is created with the following request object. 

```json
{
  "operatorStationId": "string",
  "locationTypeSc": 0,
  "stationOwnerCvr": "string",
  "operatorCvr": "string",
  "name": "string",
  "description": "string",
  "location": {
    "x": 0,
    "y": 0,
    "datum": "string"
  },
  "waterAreaNr": "string",
  "measurementPointTypeSc": 0
}
```

**operatorStationId** is an optional external reference to the `Station`, e.g. if the `Station` is being run and managed by an `Operator`. If the `Station` owner is also managing the station, then this property should not be set. Note that this property if defined, must be globally unique to Vanda.

**locationType** stancode list SC1002 item reference to the type of location. Valid values are Valid options are {"Ej Oplyst" (SC1002:0),"Vandløb" (SC1002:1), "Sø" (SC1002:2), "Dræn" (SC1002:5), "Pumpestation" (SC1002:22)}

**stationOwnerCvr** is the CVR of the organization owning the station. It must be the CVR number of the organization, with "DK" prepended. E.g. DK12345678. This will never be th CVR of an `Operator`.

**operatorCvr** If the `Station` is being managed and run by an external organization, then this should be set to the CVR of that organization. It must be different from `stationOwnerCvr`.

**name** of the `Station`

**description** of the `Station`

**location** of the station. Must be provided as x, and y coordinates in UTM ETRS89 32N.

**waterAreaNr** reference to the water area number where the `Station` is located.

**measurementPointTypeSc** stancode list SC1002 item reference to the type of `Measurement Point` location. 
   - **IF** Station.LocationType != "Pumpestation" (SC1002:22) **THEN** must select MeasurementLocationType to use for the MeasurementPoint, that is created. Valid options are {"Ej Oplyst" (SC1002:0),"Vandløb" (SC1002:1), "Sø" (SC1002:2), "Dræn" (SC1002:5)}


### Response

The response is the Vanda station number for the created `Station`.

```json
{
  "stationId": "string"
}
```

The `stationId` is globally unique in Vanda, and never re-used.


## Add Measurements To a Station

**Required Roles** `miljoe_vanda_write`, `miljoe_vanda_admin`, or `miljoe_vanda_operator`

### Request
Measuremenst are added to a station with the following request object.

```json
{
  "station": {
    "id": "string",
    "operatorStationId": "string"
  },
  "measurementPointNumber": 0,
  "examinationTypeSc": 0,
  "loggerId": "string",
  "parameterSc": 0,
  "unitSc": 0,
  "transactionBased": true,
  "measurements": [
    {
      "formulaId": "string",
      "measurementDateTime": "2023-10-13T04:50:33.370Z",
      "result": 0,
      "reasonCodeSc": 0
    }
  ]
}
```

**station** either Vanda station number or external reference to the station.

**measurementPointNumber** is the number (1 or 2) for the `Measurement Point` on which the `Measurement was taken.

**examinationTypeSc** stancode list SC1101 item refence to the type of `Examination` this `Measurement` is. Valid examination types are 21, 22, 24, 25, and 27. See the stancode list for further details about each examination type.

### Response

```json
{
  "created": "2023-10-13T04:50:33.382Z",
  "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "successful": [
    {
      "timestamp": "2023-10-13T04:50:33.382Z",
      "action": "string"
    }
  ],
  "failed": [
    {
      "timestamp": "2023-10-13T04:50:33.382Z",
      "isSuccess": true,
      "errorCode": 0,
      "errorMessage": "string"
    }
  ]
}
```




## Update Existing Measurements

**Required Roles** `miljoe_vanda_write`, `miljoe_vanda_admin`, or `miljoe_vanda_operator`

A `Measurement` is identified by the measurementDateTime rounded to nearest minute.

When identifying which existing `Measurement` to update, Hydro API will first round, the provided measurementDateTime to the nearest minute, and use that to identify the corresponding measurement. 

If attempting to batch update multiple `Measurements`, and several measurementDateTime in the request object rounds to the same, nearest dateTime, by minute, the request will be rejected.

# Defined Concepts

**Station** An observable location. A `Station` has a geographic location (x and y coordinate), and one or two `Measurement Points` where `Measurements` are taken.

**Measurement Point** The specific place, on a `Station` where `Measurements are taken. A `Measurement Point` has its own geographic location, for its specific place.

**Logger** Used to collect `Measurements`.

**Examination** The act of collecting `Measurements` from a `Measurement Point` on a `Station`. An `Examination` starts on the date of the first `Measurement` and ends on the date of the last `Measurement.

**Measurement** is taken, when a `Result` is collected. A `Measurement` has a `Result` value, and associated metadata, including `Parameter` and `Unit.

**Result** The meaured value of a `Measurement`.

