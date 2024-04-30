# Overview

This API provides capabilities for managing QH Equations used in calculating water flows from water levels (now cast calculation):

- Create, update, and query QH equations
- Set station active and inactive for now cast calculation

# Authentication & Authorization

The endpoints support authentication using either client credentials or authorization code flow. For system-system integrations, using client credentials is the recommended approach. 

Users working directly with the QH API, e.g. from script or command line, may use authorization code flow with their existing user account. This is also relevant when using Swagger to set a specific station active or inactive.

The following claims are necessary, to authenticate and authorize with the QH API:

| Type | Usage |
| ------ | ------ |
| sub | Unique identifier for the caller |
| name | Name identifying the caller |
| email | Used to identify the caller in transaction logs | 
| vat | The organizational context |
| role | User authorization |

## Accepted roles

| Role                     | Who                                               | Description                              |
|:-------------------------|:--------------------------------------------------|------------------------------------------|
| miljoe_svf_qh_write      | Persons that can write/update/delete QH equations | Updating QH equations through API        |
| miljoe_svf_station_admin | Station administrators                            | Set station active and inactive          |
| miljoe_svf_admin         | Administrators                                    | Technical system role. Not assigned to users |

# Endpoints

| Environment | IdP | Endpoint | Swagger | Usage |
| ------ | ------ | ------ | ----- | ----- |
| UDV | https://log-in.test.miljoeportal.dk | https://straksvandfoering.udv.miljoeportal.dk/api/ | https://straksvandfoering.udv.miljoeportal.dk/api/swagger/index.html | Internal development environment |
| TEST | https://log-in.test.miljoeportal.dk | https://straksvandfoering.test.miljoeportal.dk/api/ | https://straksvandfoering.test.miljoeportal.dk/api/swagger/index.html | Internal test environment |
| DEMO | https://log-in.test.miljoeportal.dk | https://straksvandfoering.demo.miljoeportal.dk/api/ | https://straksvandfoering.demo.miljoeportal.dk/api/index.html | External test environment. E.g. for operators to test integrations. |
| PROD | https://log-in.miljoeportal.dk | https://straksvandfoering.miljoeportal.dk/api/ | https://straksvandfoering.miljoeportal.dk/api/swagger/index.html | Used for production |

# Use Cases

The Swagger endpoint describes the purpose of each methods in the QH API and the associated data models. The following details specific, common use cases for the QH API.

## Get a List of Existing Stations

**Required Roles** None

To get a list of stations for which QH equations have been defined, call `GET /qh-equations/stations`.

It returns a list of stations including all `QH equations` for that station. Effectively all QH equations that are registered.

## Set Station Active Or Inactive

**Required Roles** `miljoe_svf_station_admin` or `miljoe_svf_admin`

One or more `station` can be set active or inactive using `POST /stations`. This is an administrative function, and is thus not placed under the "qh-equations" path.

Water flow is only calculated for active stations. Setting a station active or inactive, it can be controlled, if water flow calculation is performed, and consequently, if a water flow measurement is registered in the Vanda Hydro database.

This is usefull to take a `station` "out of service" for a limited time period, or while QH Equations are being prepared for that station, and are not yet ready.

## Update QH Equations for Multiple Stations

**Required Roles** `miljoe_svf_qh_write`

It is possible to batch update `QH Equations` on multiple `stations` using `POST/DELETE /qh-equations/stations`

This can be used to update (add, change) and delete all `QH Equations` that are registered in one API call.

It is not possible to update individual attributes. An update is performed by adding or replacing all `QH Equations` registered on a `station`.

If a batch operation fails, the system is left in the same state it was, before the batch operation. nothing is comitted to the database, and all changes are rolled back.

## Update QH Equations for A Single Station

**Required Roles** `miljoe_svf_qh_write`

Convinience methods exist for updating `QH Equations` a single `station` using `POST/
DELETE /qh-equations/stations/{stationNumber}`

Where `stationNumber` is the specific station to perform the operation on.

# Errors 
The QH API follows standard conventions for setting HTTP codes according to result.

In general, there are three status code ranges you can expect:
- `2xx` status means success
- `4xx` errors relate to the provided information. E.g. lack of access (roles) or bad data.
- `5xx` errors are typically internal server errors. Something that causes a transaction to fail.


Methods that take a list as input are indicated with a plural **s** in the name, e.g. `POST /qh-equations/stations`. 

# Defined Concepts

**Station** An observable location. A `Station` has a geographic location (x and y coordinate), and one or two `Measurement Points` where `Measurements` are taken.

# Data Model
The QH API is built on top of this logical data model.

```mermaid
erDiagram
    station ||--o{ qhEquation : has
    qhEquation ||--o{ qhTimeSegment : has
    qhTimeSegment ||--o{ qhCurve : has
    station {
        string stationNumber PK, FK "Station number from VanDa"
        isActive bool "True if  NowCast is performed on the station"
        dateTimeOffset updated "UTC time when record was updated"
        dateTimeOffset created "UTC time when record was created"
    }

    qhEquation {
        guid id PK "Internal id"
        string ReferenceUserId "Optional UserId provided by the integrationSystem"
        guid _userId "Internal UserId of user"
        dateTimeOffset updated "UTC time when record was updated"
        dateTimeOffset created "UTC time when record was created"
    }

    qhTimeSegment {
        guid id PK "Internal id"
        int measurementPointNumber "Measurementpoint number from vanda"
        int  method "1,2,3,4 "
        float hFocalPoint "Only for method 1"
        dateTimeOffset from "UTC Time. Segments must not overlap on same measurement point"
        dateTimeOffset to "UTC Time. Segments must not overlap on same measurement point"
        dateTimeOffset updated "UTC time when record was updated"
        dateTimeOffset created "UTC time when record was created"
    }
    qhCurve {
        guid id PK "Internal id"
        int subCurve "Mandatory. 1, 2, 3. Unique"
        float a "Mandatory. No constraints"
        float n "Mandatory. No constraints"
        float h0 "Mandatory. No constraints"
        float hMax "Optional. No constraints"
        dateTimeOffset updated "UTC time when record was updated"
        dateTimeOffset created "UTC time when record was created"
    }

    User {
        guid id PK "UserId"
        string subject "Subject from claim which links the user to the internal use"
        string name "Name from Claims"
        string email "Email from Claims"
        string vat "Vat from Claims"
        dateTimeOffset updated "UTC time when record was updated"
        dateTimeOffset created "UTC time when record was created"
    }
```

