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

The Swagger endpoint describes the purpose of each methods in the Hydro API. The following details specific, common use cases for the Hydro API.

## Get a List of Existng Stations

**Required Roles** None

### Request 

### Response

## Set Station Active Or Inactive

**Required Roles** `miljoe_svf_station_admin` or `miljoe_svf_admin`



# Errors

# Defined Concepts

**Station** An observable location. A `Station` has a geographic location (x and y coordinate), and one or two `Measurement Points` where `Measurements` are taken.

**QH Equation**

**QH Time Segment**

**QH Curve**
