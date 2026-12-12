# Overview

The External API lets your system maintain `Collections`, `Facilities`, `Measurement Points` and `Activity Purposes` in Vanda. It provides capabilities for:

- Creating, updating, deactivating and deleting `Collections`, `Facilities` and `Measurement Points`
- Linking `Facilities` to `Collections`
- Managing the `Activity Purposes` of a `Collection`
- Querying for `Collections`, `Facilities`, `Measurement Points` and `Activity Purposes` with different filters

The API has two parts:

| Part | Technology | Used for |
| ------ | ------ | ------ |
| Write | REST (JSON), described in Swagger | Create, update, deactivate, delete and link |
| Read | GraphQL | Query |

The data model is the [Common Exchange Format for Places](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md) (CEF). CEF defines `Collections`, `Facilities` and `Measurement Points`: their attributes, the allowed combinations of types, the data types and the code lists. This page does not repeat CEF. It describes how CEF is exchanged through the API, and the rules of the API itself. `Activity Purposes` are not part of CEF; they are described on this page.

The API works directly on the data of Vanda. What you write is immediately visible in the Vanda user interface, and what users change there is immediately visible in the API.

In Swagger and in the GraphQL schema, Vanda is called Jupiter. In CEF it is called Mimer.

# Authentication & Authorization

The API is for system-to-system integration. Danmarks Miljøportal (DMP) gives access to selected systems. Your system is registered in DMP Brugerstyring as a client of an organization, and gets a token with the OAuth 2.0 client credentials flow from the IdP of the environment. On SB2 the token endpoint is `https://log-in.test.miljoeportal.dk/runtime/oauth2/token.idp`.

The token is sent as `Authorization: Bearer <token>` on every REST and GraphQL call, except `GET /health`.

The Swagger page can also sign in with the authorization code flow, for trying out methods by hand.

The following claims are necessary to authenticate and authorize with the External API:

| Type | Usage |
| ------ | ------ |
| sub | Unique identifier for the caller |
| name | Name identifying the caller |
| vat | The organizational context |
| role | The roles assigned to the caller in DMP Brugerstyring |

The API applies the same rules as the Vanda user interface. What your system may do is decided by the **actor function** of its organization:

| Actor function | Value in the API | Can |
| ------ | ------ | ------ |
| Authority (Myndighed) | `Authority` | Create and update the types of `Collection` and `Facility` that an authority may create. Change owner and authority on them. |
| Data Reporter (Indberetter) | `DataReporter` | Create and update its own `Collections` and `Facilities` of the allowed types. Manage `Measurement Points` on its own `Facilities`. |
| Advisor (Rådgiver) | `Advisor` | Act for an organization that has delegated to it. |

Reading is not restricted by owner. With access to the API, your system can read all `Collections`, `Facilities` and `Measurement Points`.

A call that is not allowed returns `403`.

# Endpoints

| Environment | IdP | Endpoint | Swagger | GraphQL | Usage |
| ------ | ------ | ------ | ----- | ----- | ----- |
| SB2 | https://log-in.test.miljoeportal.dk | https://mimer.sb2.miljoeportal.dk/external/api/ | https://mimer.sb2.miljoeportal.dk/external/api/swagger/index.html | https://mimer.sb2.miljoeportal.dk/external/api/graphql/ | External test environment. For external developers to build and test integrations. |
| UDV | https://log-in.test.miljoeportal.dk | https://mimer.udv.miljoeportal.dk/external/api/ | https://mimer.udv.miljoeportal.dk/external/api/swagger/index.html | https://mimer.udv.miljoeportal.dk/external/api/graphql/ | Internal development environment |
| TEST | https://log-in.test.miljoeportal.dk | https://mimer.test.miljoeportal.dk/external/api/ | https://mimer.test.miljoeportal.dk/external/api/swagger/index.html | https://mimer.test.miljoeportal.dk/external/api/graphql/ | Internal test environment |
| DEMO | https://log-in.test.miljoeportal.dk | https://mimer.demo.miljoeportal.dk/external/api/ | https://mimer.demo.miljoeportal.dk/external/api/swagger/index.html | https://mimer.demo.miljoeportal.dk/external/api/graphql/ | Demo environment |
| PROD | https://log-in.miljoeportal.dk | https://mimer.miljoeportal.dk/external/api/ | https://mimer.miljoeportal.dk/external/api/swagger/index.html | https://mimer.miljoeportal.dk/external/api/graphql/ | Used for production |

All paths on this page are relative to the endpoint, e.g. `POST /collections` is `POST https://mimer.sb2.miljoeportal.dk/external/api/collections` on SB2.

Each environment has its own Swagger page and GraphQL schema. They describe the API as it is deployed in that environment.

The GraphQL address has two uses:

- `POST /graphql` is the endpoint that queries are sent to.
- `GET /graphql/` in a browser opens an IDE where the schema can be browsed and queries tried out. The trailing `/` is required.

The GraphQL schema can be downloaded as a file from `GET /graphql?sdl`. Introspection is refused without a valid token.

# Use Cases

The Swagger endpoint describes each write method and its request object, and the GraphQL schema describes each query. The following details common use cases for the External API.

CEF defines which attributes an entity has for each type. The Swagger schemas state what the API accepts: the schemas `CreateCollection`, `CreateFacility` and `CreateMeasurementPoint` each have a table of the mandatory and the optional attributes per type. Where a Swagger schema differs from CEF, the Swagger schema applies.

Every method has an ID, e.g. `C-01`. Use it when contacting DMP Support. The ID is in the Swagger definition as `x-method-id` and in the description of each GraphQL query. See [Method Overview](#method-overview).

## General Rules

These rules apply to all the use cases.

### Identifiers

| Identifier | Set by | Rules |
| ------ | ------ | ------ |
| `externalRef` | You | Your own reference to the entity, defined in CEF. It is mandatory on create and can never change. It must be unique among all `Collections`, among all `Facilities` and among all `Measurement Points` in Vanda, also those of other organizations. Start it with something that identifies your system, e.g. `jar:`. |
| `extId` | Vanda | Assigned when the entity is created, and never reused. E.g. `urn:dmp:vanda:collection:00012345` for a `Collection`, `urn:dmp:vanda:facility:00023456` for a `Facility` and `00023456_0001` for a `Measurement Point`. |

Where a path or a request object has a reference to a `Collection`, a `Facility` or a `Measurement Point`, you may send either its `externalRef` or its `extId`. This applies to `{ref}`, `{facilityRef}` and `{mpRef}` in a path, to `facilityRef` and `collectionRef` in a request object, and to `ref` in a GraphQL query. URL-encode the reference when it is part of a path.

An entity created in the Vanda user interface has no `externalRef`. Use its `extId`.

An `Activity Purpose` is identified by its `externalRef` only. The `externalRef` is unique within the `Collection`, and `{apRef}` in a path is always the `externalRef`.

### Writing

- **One entity per call.** Every write method handles one entity. The only exception is creating a `Facility` together with its `Measurement Points`.
- **Update is full replace.** An update sends the complete entity. An attribute that is left out is cleared.
- **Links and active state have their own methods.** A create or an update never changes the links between `Collections` and `Facilities`, or whether a `Collection`, a `Facility` or an `Activity Purpose` is active.
- **Locked by API.** A `Collection` or a `Facility` that is created through the API cannot be changed in the Vanda user interface.

### Retrying

All write methods can be repeated after a timeout:

- A create with an `externalRef` that already exists returns `200` if the content is the same, and nothing is changed. It returns `409` if the content is different.
- An update or a link with the current content changes nothing and returns `204`. A set-active sets a state, and can be repeated.
- A delete or an unlink that is repeated returns `404`, because the entity or the link is gone.

## Check Your Access

**Required Actor Function** None

**Method** `X-02` `GET /claims`, `X-01` `GET /health`

### Request

Both methods are called without a request object. `GET /health` needs no token.

### Response

`GET /claims` returns what the API sees for your token. Use it to check your setup before you start writing.

```json
{
  "clientId": "string",
  "organisation": { "ownerType": "Organisation", "identifier": "DK12345678" },
  "actorFunctions": [ "DataReporter" ],
  "roles": [ "string" ],
  "claims": { }
}
```

**clientId** is the client your system is registered as.

**organisation** is the organization your system acts for.

**actorFunctions** are the actor functions of the organization: `Authority`, `DataReporter`, `Advisor` or `AccreditedSampler`.

**roles** are the roles of the client.

**claims** are the claims in the token.

`GET /health` returns the health of the API: `Healthy`, `Degraded` or `Unhealthy`.

```json
{
  "status": "Healthy"
}
```

## Create a Collection

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `C-01` `POST /collections`

### Request

A `Collection` of type Contaminated Location (SC1191:3) is created with the following request object.

```json
{
  "title": "Tidl. renseri, Hovedgaden 12",
  "externalRef": "jar:lok:851-00123",
  "collectionType": { "scList": 1191, "scCode": 3 },
  "collectionOwnerVat": "DK12345678",
  "location": {
    "epsg": 25832,
    "x": 552345.12,
    "y": 6312345.34,
    "coordinateMethod": { "scList": 1199, "scCode": 16 }
  },
  "addressId": "0a3f50a0-1234-4f2e-9a1b-2c3d4e5f6a7b",
  "linkToJar": "https://jar.example.dk/lokalitet/851-00123"
}
```

**externalRef** is your own reference to the `Collection`. See [Identifiers](#identifiers).

**collectionType** decides which other attributes may and must be sent. See [CEF 5.1.2](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#512-collection-specializations) and the schema `CreateCollection` in Swagger. An attribute that does not belong to the type is rejected. The type cannot be changed later.

**collectionOwnerVat** is the Vat of the organization that owns the `Collection`.

**authorityVat** is optional. It is the Vat of the supervisory authority of the `Collection`.

**location**, **addressId** and the other attributes are sent as described in [Mapping Between CEF and the API](#mapping-between-cef-and-the-api).

A new `Collection` is always active. `Facilities` are not part of the request; they are linked afterwards.

### Response

`201 Created` with your reference and the id assigned by Vanda.

```json
{
  "externalRef": "jar:lok:851-00123",
  "extId": "urn:dmp:vanda:collection:00012345"
}
```

If the `Collection` already exists with the same content, the response is `200` with the same response object. See [Retrying](#retrying).

## Create a Facility With Measurement Points

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `F-01` `POST /facilities`

### Request

A `Facility` of type Storage on Land (SC1002:40) with one `Measurement Point` of type Point (SC1195:2) is created with the following request object.

```json
{
  "title": "Oplag, Hovedgaden 12",
  "externalRef": "jar:fac:851-00123-01",
  "facilityType": { "scList": 1002, "scCode": 40 },
  "facilityOwnerVat": "DK12345678",
  "location": {
    "epsg": 25832,
    "x": 552346.10,
    "y": 6312344.80,
    "coordinateMethod": { "scList": 1199, "scCode": 16 },
    "horizontalPrecisionM": 10
  },
  "addressId": "0a3f50a0-1234-4f2e-9a1b-2c3d4e5f6a7b",
  "cadastre": "12a",
  "storageForm": { "scList": 1198, "scCode": 1 },
  "storageMaterial": { "scList": 1129, "scCode": 4 },
  "measurementPoints": [
    {
      "title": "Prøvested 1",
      "externalRef": "jar:mp:851-00123-01-1",
      "type": { "scList": 1195, "scCode": 2 },
      "subtype": { "scList": 1196, "scCode": 14 },
      "active": true,
      "location": {
        "epsg": 25832,
        "x": 552346.10,
        "y": 6312344.80,
        "coordinateMethod": { "scList": 1199, "scCode": 16 },
        "horizontalPrecisionM": 10
      },
      "referenceLevel": { "measurementM": 12.345, "date": "2026-11-02T14:34Z" }
    }
  ]
}
```

**facilityType** decides which other attributes may and must be sent. See [CEF 5.2.2](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#522-facility-specializations) and the schema `CreateFacility` in Swagger. The type cannot be changed later.

**facilityOwnerVat** is the Vat of the organization that owns the `Facility`.

**measurementPoints** is optional and holds at most 1000 `Measurement Points`. The `Facility` and its `Measurement Points` are created all or nothing: if one `Measurement Point` is invalid, nothing is saved. After the `Facility` is created, its `Measurement Points` are managed one at a time, see [Add, Update and Remove Measurement Points](#add-update-and-remove-measurement-points).

   - **type** decides which attributes of the `Measurement Point` may and must be sent. See [CEF 5.3.2](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#532-measurement-point-specializations) and the schema `CreateMeasurementPoint` in Swagger. The types that are allowed depend on the type of `Facility`, see [CEF 5.3.8](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#538-allowed-measurement-point-types-per-facility-type). The type cannot be changed later.
   - **subtype** The subtypes that are allowed depend on the type of `Measurement Point`, see [CEF 5.3.9](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#539-allowed-subtypes-per-measurement-point-type).
   - **active** states if the `Measurement Point` is active. It is sent on both create and update.

A new `Facility` is always active. The `Collection` is not part of the request; the `Facility` is linked afterwards.

A `Facility` of type Well (SC1002:23) and a `Measurement Point` of type Well Intake (SC1195:6) cannot be created through the API. See [Link a Well to a Collection](#link-a-well-to-a-collection).

### Response

`201 Created` with the references and ids of the `Facility` and of each `Measurement Point`.

```json
{
  "externalRef": "jar:fac:851-00123-01",
  "extId": "urn:dmp:vanda:facility:00023456",
  "measurementPoints": [
    { "externalRef": "jar:mp:851-00123-01-1", "extId": "00023456_0001" }
  ]
}
```

If the `Facility` already exists with the same content, the response is `200` with the same response object. The content includes the `Measurement Points` that are sent. See [Retrying](#retrying).

## Link a Facility to a Collection

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `C-05` `POST /collections/{ref}/facilities`, `F-05` `PUT /facilities/{ref}/primary-collection`

A `Facility` can be linked to one `Collection` as primary and to other `Collections` as secondary. Only the primary link can be made through the API. Secondary links are made in the Vanda user interface, and are returned when reading.

The link can be made from the `Collection` with `C-05` or from the `Facility` with `F-05`. The result is the same.

### Request

From the `Collection`, with `C-05`:

```json
{
  "facilityRef": "jar:fac:851-00123-01",
  "relation": "Primary"
}
```

From the `Facility`, with `F-05`:

```json
{
  "collectionRef": "jar:lok:851-00123"
}
```

**facilityRef** and **collectionRef** are references to the `Facility` and the `Collection`. See [Identifiers](#identifiers).

**relation** must be `Primary`. `Secondary` returns `422`.

Linking a `Facility` replaces its current primary `Collection`.

The link returns `422` if the type of `Facility` is not allowed in the type of `Collection`, see [CEF 5.2.3](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#523-allowed-facility-types-per-collection-type), or if the `Collection` is inactive.

### Response

`204` with no content.

## Unlink a Facility From a Collection

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `C-06` `DELETE /collections/{ref}/facilities/{facilityRef}`, `F-06` `DELETE /facilities/{ref}/primary-collection`

### Request

Both methods are called without a request object. They remove the primary link only. The `Facility` and the `Collection` are never deleted.

### Response

`204` with no content. `404` if the `Collection` is not the primary `Collection` of the `Facility`, or the `Facility` has no primary `Collection`.

## Link a Well to a Collection

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `C-05` `POST /collections/{ref}/facilities`, `C-06` `DELETE /collections/{ref}/facilities/{facilityRef}`

A `Facility` of type Well (SC1002:23) and its `Measurement Points` of type Well Intake (SC1195:6) are maintained by GEUS, the Geological Survey of Denmark and Greenland. They cannot be created, updated, deactivated or deleted through the API. They can be read, and a Well can be linked to a `Collection`.

### Request

A Well is linked and unlinked from the `Collection`, with the same request object as for other `Facilities`. `F-05` and `F-06` return `422` for a Well.

Refer to the Well by its `extId`. To find it, read the `Facilities` of type Well; the DGU number is returned in `dguNumber`.

### Response

`204` with no content.

## Update a Collection or a Facility

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `C-02` `PUT /collections/{ref}`, `F-02` `PUT /facilities/{ref}`

### Request

The request objects are the schemas `UpdateCollection` and `UpdateFacility` in Swagger. They are the request objects for create, without what an update cannot change:

- `externalRef`
- `collectionType` and `facilityType`
- `measurementPoints`

The entity is identified by the path. Send the complete entity; an attribute that is left out is cleared.

### Response

`204` with no content.

## Add, Update and Remove Measurement Points

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `M-01` `POST /facilities/{ref}/measurement-points`, `M-02` `PUT /facilities/{ref}/measurement-points/{mpRef}`, `M-03` `DELETE /facilities/{ref}/measurement-points/{mpRef}`

The `Facility` of the `Measurement Point` is given by the path. A `Measurement Point` cannot be moved to another `Facility`.

### Request

A `Measurement Point` of type Area (SC1195:5) is created with the following request object.

```json
{
  "title": "Oplagsplads",
  "externalRef": "jar:mp:851-00123-01-2",
  "type": { "scList": 1195, "scCode": 5 },
  "subtype": { "scList": 1196, "scCode": 14 },
  "active": true,
  "location": {
    "epsg": 25832,
    "x": 552346.00,
    "y": 6312345.00,
    "coordinateMethod": { "scList": 1199, "scCode": 16 },
    "horizontalPrecisionM": 10
  },
  "extent": "POLYGON((552341 6312340, 552351 6312340, 552351 6312350, 552341 6312350, 552341 6312340))"
}
```

The attributes are the same as for a `Measurement Point` that is created with its `Facility`.

**extent** is the area as WKT, in the coordinate system of `location`.

An update is the same request object without `externalRef` and `type`. To deactivate a `Measurement Point`, update it with `active` set to `false`.

A delete is called without a request object. A `Measurement Point` can only be deleted if it has no data, see [Delete](#delete).

### Response

Create returns `201 Created` with `externalRef` and `extId`. If the `Measurement Point` already exists with the same content, the response is `200` with no content.

```json
{
  "externalRef": "jar:mp:851-00123-01-2",
  "extId": "00023456_0002"
}
```

Update and delete return `204` with no content.

## Deactivate or Reactivate

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `C-03` `POST /collections/{ref}/set-active`, `F-03` `POST /facilities/{ref}/set-active`

Deactivating is the normal way to end a `Collection` or a `Facility` that is no longer in use. An inactive entity is kept and can still be read.

### Request

```json
{
  "active": false
}
```

**active** is `false` to deactivate, and `true` to make the entity active again.

### Response

`204` with no content.

## Delete

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `C-04` `DELETE /collections/{ref}`, `F-04` `DELETE /facilities/{ref}`, `M-03` `DELETE /facilities/{ref}/measurement-points/{mpRef}`, `A-04` `DELETE /collections/{ref}/activity-purposes/{apRef}`

Deleting removes the entity. It is meant for an entity that was created by mistake. It is only allowed when nothing uses the entity. Otherwise the call returns `409`, and the entity should be deactivated instead.

| Entity | Can be deleted when |
| ------ | ------ |
| `Collection` | It has no `Facilities`, no `Activity Purposes` and no activities |
| `Facility` | It is not linked to a `Collection`, and neither the `Facility` nor its `Measurement Points` have data, e.g. samples. Its `Measurement Points` are deleted with it. |
| `Measurement Point` | It has no data, e.g. samples |
| `Activity Purpose` | No activity uses it |

To remove a `Collection` with its `Facilities`, first unlink each `Facility`, then delete the `Facilities` and the `Activity Purposes`, and delete the `Collection` last.

### Request

All four methods are called without a request object.

### Response

`204` with no content.

## Manage the Activity Purposes of a Collection

**Required Actor Function** `Authority`, `DataReporter` or `Advisor`

**Method** `A-01` `POST /collections/{ref}/activity-purposes`, `A-02` `PUT /collections/{ref}/activity-purposes/{apRef}`, `A-03` `POST /collections/{ref}/activity-purposes/{apRef}/set-active`, `A-04` `DELETE /collections/{ref}/activity-purposes/{apRef}`

An `Activity Purpose` is the reason why an activity is performed. A user chooses it when creating an activity on a `Collection`. There are two kinds:

- **Generic** purposes are maintained by DMP as the code list SC1081. They apply to all `Collections` of a type, and can only be read.
- **Collection-specific** purposes belong to one `Collection`, and are created through the API. Only a `Collection` of type Contaminated Location (SC1191:3) can have them.

When a `Collection` has collection-specific purposes, those are the purposes a user can choose for a new activity on it. Otherwise the user chooses among the generic purposes for its type.

### Request

A collection-specific purpose is created with the following request object.

```json
{
  "name": "Hovedgaden 12_Videregående undersøgelse_(2026-2027)",
  "description": "string",
  "order": "2026-11-02T00:00Z",
  "externalRef": "jar:phase:851-00123-2"
}
```

**name** is the name shown to users. For a phase in JAR, the regions' system for contaminated locations, it can be `Projektnavn_Projektfase_(Start-Slut dato)`.

**description** is optional.

**order** is an optional date used to sort the purposes shown to users. Purposes without `order` come first, then alphabetically by name.

**externalRef** is your own reference to the purpose. See [Identifiers](#identifiers).

An update is the same request object without `externalRef`.

A new purpose is always active. To deactivate or reactivate it, use `A-03` with the same request object as in [Deactivate or Reactivate](#deactivate-or-reactivate). An inactive purpose cannot be used by new activities.

To delete a purpose, see [Delete](#delete).

### Response

Create returns `201 Created`. If the purpose already exists with the same content, the response is `200` with no content. The other methods return `204` with no content.

## Read Collections, Facilities, Measurement Points and Activity Purposes

**Required Actor Function** None

**Method** `R-01` to `R-06` `POST /graphql`

| ID | Query | Arguments | Filters in `where` |
| ------ | ------ | ------ | ------ |
| R-01 | `collections` | `where`, `first`, `after` | `collectionType`, `ownerVat`, `createdTimestamp`, `modifiedTimestamp`, `externalRefs`, `active` |
| R-02 | `collection` | `ref` | |
| R-03 | `facilities` | `where`, `first`, `after` | `facilityType`, `ownerVat`, `createdTimestamp`, `modifiedTimestamp`, `externalRefs`, `collectionRef`, `active` |
| R-04 | `facility` | `ref` | |
| R-05 | `measurementPoints` | `where`, `first`, `after` | `facilityRef`, `type`, `createdTimestamp`, `modifiedTimestamp`, `active` |
| R-06 | `activityPurposes` | `collectionRef` | |

### Request

The following query reads the `Collections` of type Contaminated Location (SC1191:3) that were created in October 2026.

```graphql
query {
  collections(
    where: {
      collectionType: [{ scList: 1191, scCode: 3 }]
      createdTimestamp: { from: "2026-10-01T00:00:00Z", to: "2026-11-01T00:00:00Z" }
    }
    first: 100
  ) {
    totalCount
    pageInfo { hasNextPage endCursor }
    nodes {
      externalRef
      extId
      title
      active
      collectionType { scList scCode }
      collectionOwner { vat name }
      primaryFacilities
      modifiedTimestamp
    }
  }
}
```

The following query reads the next page of the `Facilities` that are linked to a `Collection`, with their `Measurement Points`.

```graphql
query {
  facilities(
    where: { collectionRef: "jar:lok:851-00123" }
    first: 100
    after: "<endCursor of the previous page>"
  ) {
    pageInfo { hasNextPage endCursor }
    nodes {
      externalRef
      extId
      title
      facilityType { scList scCode }
      primaryCollection
      measurementPoints
    }
  }
}
```

**where** holds the filters. All filters are optional.

   - A filter on a code list, e.g. `collectionType`, takes a list of code list values.
   - A filter on `createdTimestamp` or `modifiedTimestamp` takes an interval in UTC, where `from` is inclusive and `to` is exclusive.
   - `collectionRef` on `facilities` finds the `Facilities` that are linked to the `Collection` as primary or secondary.

**first** is the page size. The default is 100 and the maximum is 1000. Asking for more returns an error.

**after** is the cursor to continue from. To get the next page, repeat the query with `after` set to `pageInfo.endCursor` of the previous page, until `pageInfo.hasNextPage` is `false`.

**ref** on `collection` and `facility` is a reference to one entity. See [Identifiers](#identifiers). There is no query for one `Measurement Point`; read the `Measurement Points` of its `Facility` with `facilityRef`.

**collectionRef** on `activityPurposes` is optional. Without it, the query returns all generic purposes. With it, the query returns the purposes that can be chosen on that `Collection`. The result is a list without paging.

To keep a copy up to date, ask for the entities with a `modifiedTimestamp` since your last run. An entity that has been deleted is not returned, so deletions are not found this way.

### Response

A `Collection`, a `Facility` and a `Measurement Point` are returned with the attributes they are written with, and the following differences:

- They also have `extId`, `createdTimestamp` and `modifiedTimestamp`, set by Vanda.
- Related entities are returned as their `externalRef`: `primaryFacilities` and `secondaryFacilities` on a `Collection`; `primaryCollection`, `secondaryCollections`, `measurementPoints` and `partOf` on a `Facility`; `facility` on a `Measurement Point`.
- Organizations and addresses are returned as objects, see [Mapping Between CEF and the API](#mapping-between-cef-and-the-api).
- An entity created in the Vanda user interface has no `externalRef`.
- A Well and a Well Intake are returned with the attributes maintained by GEUS.

An `Activity Purpose` is returned with `name`, `description`, `externalRef`, `active`, `createdTimestamp`, `modifiedTimestamp` and:

- `kind`, which is `Generic` or `CollectionSpecific`
- for a generic purpose: its code on SC1081 as `externalRef`, and the types of `Collection` it applies to in `collectionTypes`
- for a collection-specific purpose: the reference to its `Collection` in `collection`, and `order`

# Errors

The External API follows standard conventions for setting HTTP codes according to result.

| Status | When |
| ------ | ------ |
| 200 | Creating an entity that already exists with the same content. Also the response of `GET /claims`, `GET /health` and every GraphQL query. |
| 201 | Created |
| 204 | Updated, deleted, linked, unlinked, deactivated or reactivated |
| 400 | Invalid request or validation error, e.g. a missing mandatory attribute or a code from the wrong code list |
| 401 | Missing or invalid token |
| 403 | Your organization is not allowed to do this |
| 404 | Entity or link not found |
| 409 | `externalRef` already exists with other content, or deleting an entity that is in use |
| 422 | A business rule is broken, e.g. the type of `Facility` is not allowed in the type of `Collection`, a link to an inactive `Collection`, or a change to a Well |
| 500 | Unexpected error |

REST errors are returned as Problem Details (RFC 9457) with the content type `application/problem+json`. A validation error lists each failing attribute in `errors`.

```json
{
  "type": "/external/api/problems/validation",
  "title": "Validation failed",
  "status": 400,
  "detail": "1 field failed validation",
  "instance": "/facilities/jar:fac:851-00123-01/measurement-points",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
  "errors": [
    { "field": "subtype", "errorCode": "REQUIRED", "message": "subtype is mandatory" }
  ]
}
```

**traceId** identifies the call. Include it when contacting DMP Support with a problem about using the External API.

GraphQL errors follow the GraphQL specification. The HTTP status is `200`, and the errors are returned in the `errors` array of the response, not as Problem Details. Each error has a code and a `traceId`.

```json
{
  "errors": [
    {
      "message": "The current user is not authorized to access this resource.",
      "path": [ "collections" ],
      "extensions": {
        "code": "AUTH_NOT_AUTHENTICATED",
        "traceId": "00-f8811a9313a4c1170bcaf7daab51320a-04d96a5d2c3b1588-01"
      }
    }
  ],
  "data": { "collections": null }
}
```

# Mapping Between CEF and the API

CEF defines the logical model. The Swagger schemas and the GraphQL schema define how it is exchanged, and only the attributes in them can be exchanged. The table shows how each kind of value in CEF is sent and returned.

| CEF | Write (REST) | Read (GraphQL) |
| ------ | ------ | ------ |
| Code list value, `SCnnnn` | Object with the list and the code: `{ "scList": 1191, "scCode": 3 }`. `scList` must be the list the attribute expects. | Object with `scList` and `scCode` |
| Organization (`Owner`) | The Vat as a string, in an attribute ending in `Vat`: `"collectionOwnerVat": "DK12345678"`. The Vat is the CVR number with `DK` prepended, in upper case. | Object without the `Vat` ending: `collectionOwner { vat name }` |
| Real estate (`Owner`) | The BFE number as a string, in `suppliedProperties` | The BFE number as a string |
| `Address` | `addressId`, the id of the access address (adgangsadresse) in DAR, the Danish address register | `address { darAddressId darHouseNumberId fullText }` |
| `Location` | Object: `{ "epsg": 25832, "x": 552345.12, "y": 6312345.34, "coordinateMethod": { "scList": 1199, "scCode": 16 } }`. `coordinateMethod` accepts the codes 1, 2, 3, 5, 6, 8, 15, 16, 17 and 18 on stancode list 1199 only. The optional `horizontalPrecisionM` is a number: `"horizontalPrecisionM": 0.05`. It is not used on a `Collection`. | Same object |
| `Kote` | Object: `{ "measurementM": 12.345, "date": "2026-11-02T14:34Z" }` | Same object |
| `Polygon`, `MultiPolygon`, `MultiLineString` | WKT as a string in `extent` or `lines`: `"POLYGON((552341 6312340, 552351 6312340, 552351 6312350, 552341 6312350, 552341 6312340))"` | WKT as a string |
| `DateTime` | UTC timestamp in the RFC 3339 date+time format without seconds: `2026-11-02T14:34Z`. This is narrower than CEF. An attribute that holds a date only uses the same format: `2026-11-02T00:00Z`. | UTC timestamp in the RFC 3339 date+time format |
| Reference to another entity | Not part of create and update. Use the link methods. | The `externalRef` of the related entity |
| `Active` | Not part of create and update of a `Collection`, a `Facility` or an `Activity Purpose`. Use the set-active methods. A normal attribute on a `Measurement Point`. | `active` |

An attribute has the name it has in CEF, starting with a lower-case letter, e.g. `CollectionType` is `collectionType`. The exceptions are:

| CEF | API |
| ------ | ------ |
| A unit in parentheses, e.g. `DistanceToOutlet (m)` and `Measurement (m)` | The unit is added to the name: `distanceToOutletM`, `measurementM` |
| An organization, e.g. `CollectionOwner` and `Authority` | The name ends in `Vat` on write: `collectionOwnerVat`, `authorityVat` |
| `Established`, `Decommissioned` | `establishedDate`, `decommissionedDate` |
| `ProjectType` as text, on a `Collection` of type Topical Collections (SC1191:8) | `projectTypeText` |
| `DARid` | `addressId` |
| `LinkToJAR` | `linkToJar` |

The attributes of a Well and a Well Intake, which can only be read, are named as in the GraphQL schema.

For the rules of each type, see CEF: [Owner](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#54-owner-ejer), [Location](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#55-location-placering), [Extent](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#56-extent-udbredelse), [Kote](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#57-elevation-kote), [Data Types](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#59-data-types-datatyper) and [Code Lists](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md#6-code-lists).

# Method Overview

| ID | Method | Path |
| ------ | ------ | ------ |
| C-01 | Create collection | `POST /collections` |
| C-02 | Update collection | `PUT /collections/{ref}` |
| C-03 | Set collection active or inactive | `POST /collections/{ref}/set-active` |
| C-04 | Delete collection | `DELETE /collections/{ref}` |
| C-05 | Link facility to collection as primary | `POST /collections/{ref}/facilities` |
| C-06 | Unlink facility from collection | `DELETE /collections/{ref}/facilities/{facilityRef}` |
| F-01 | Create facility, optionally with measurement points | `POST /facilities` |
| F-02 | Update facility | `PUT /facilities/{ref}` |
| F-03 | Set facility active or inactive | `POST /facilities/{ref}/set-active` |
| F-04 | Delete facility | `DELETE /facilities/{ref}` |
| F-05 | Set primary collection on facility | `PUT /facilities/{ref}/primary-collection` |
| F-06 | Remove primary collection from facility | `DELETE /facilities/{ref}/primary-collection` |
| M-01 | Create measurement point on facility | `POST /facilities/{ref}/measurement-points` |
| M-02 | Update measurement point | `PUT /facilities/{ref}/measurement-points/{mpRef}` |
| M-03 | Delete measurement point | `DELETE /facilities/{ref}/measurement-points/{mpRef}` |
| A-01 | Create activity purpose on collection | `POST /collections/{ref}/activity-purposes` |
| A-02 | Update activity purpose | `PUT /collections/{ref}/activity-purposes/{apRef}` |
| A-03 | Set activity purpose active or inactive | `POST /collections/{ref}/activity-purposes/{apRef}/set-active` |
| A-04 | Delete activity purpose | `DELETE /collections/{ref}/activity-purposes/{apRef}` |
| R-01 to R-06 | Read | `POST /graphql` |
| X-01 | Health | `GET /health` |
| X-02 | Claims | `GET /claims` |

# Versioning

- The path has no version.
- Changes are backwards compatible: new optional attributes, new methods and new code list values.
- A breaking change is announced at least 6 months before it takes effect.
- New code list values may appear at any time. Your system must accept unknown codes when reading.

# Defined Concepts

The attributes of `Collections`, `Facilities` and `Measurement Points` are defined in [CEF](https://github.com/danmarksmiljoeportal/common-exchange-format/blob/master/Common-Exchange-Format-Places.md). The terms used on this page are:

**Collection** (Samling) A group of `Facilities` that are worked with as one whole, e.g. a water supply, a contaminated location or a monitoring network.

**Facility** (Sted) A physical place in the environment, e.g. a well, a lake or a building, where samplings and measurements are performed.

**Measurement Point** (Målested) A specific point, line or area on a `Facility` where samples are taken or measurements are made.

**Activity** (Aktivitet) Describes why a piece of work is performed. The work produces e.g. an examination, where samplings and measurements are performed. Activities are not part of this API.

**Activity Purpose** (Aktivitetsformål) The reason why an activity is performed.

**Primary Collection** (Primær samling) The one `Collection`, among those a `Facility` belongs to, that the `Facility` primarily belongs to. The others are its secondary `Collections`. A `Facility` can be without a primary `Collection`.

**Actor Function** (Aktørfunktion) A role that an organization can have in Vanda, e.g. Authority or Data Reporter. It decides what the organization may do.

**Vat** The identifier of an organization, e.g. `DK12345678`.

**Code list** A list of values maintained by DMP as Stancode. A list is written `SC1191`, and a value on it `SC1191:3`.
