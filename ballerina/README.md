## Overview

A data service exposes the tables of a database as a REST (HTTP) CRUD API, with no hand-written service code. `bal persist` generates it from a persist model, and the `ballerina/dataservice.http` package is its HTTP runtime. Generated HTTP services call it to build error responses and `Location` headers, so fixes reach them without regeneration.

### Key Features

- Status code records for each response of a data service, with the `DataserviceError` body
- Mapping of persist and query errors to `400`, `404`, `409` and `500` responses
- An authenticator that checks Basic, JWT and OAuth2 credentials and each operation's scopes before dispatch
- `Location` headers for created records, and the runtime settings: port, listener, CORS, auth and page sizes

### When to use

Use a data service when the API is the tables as they are: create, read, update and delete, with filters, sorting, paging, relations and auth scopes. For custom business logic, a response shaped differently from the tables, or an operation that spans entities, write an `http` or `graphql` service that calls the generated persist client instead, as `ballerinax/persist.sql` shows. A service of the same protocol in the same package can attach to the generated `dataserviceListener` under another base path, so both are served on one port.

## Quick start

The package is used by generated code, not imported by hand. For an existing database, `bal persist pull --dataservice http` creates the model from its tables and enables the data service in one step; see `ballerina/tool.persist`. For a new model:

1. Add the persist entry with an HTTP data service to the package:

    ```bash
    bal persist add --datastore h2 --dataservice http
    ```

2. Annotate each entity to expose in `persist/model.bal` with `@dataservice:Expose`.

3. Build and run the package. The service is served on port `9090` under `/api`:

    ```bash
    bal run
    curl localhost:9090/api/employees
    ```

A failed request is answered with a status code and a JSON body that names the error category:

```
GET /api/employees/99  →  404  {"code": "NOT_FOUND", "message": "A record with the key '99' does not exist for the entity 'Employee'."}
```

The runtime settings go in the `[dataserviceConfig]` table of `Config.toml`, such as `port`, and `allowOrigins` under `[dataserviceConfig.serviceConfig.cors]` for a browser application on another origin.

To require credentials, set `auth = true` in the `[tool.persist.options.dataservice]` table of `Ballerina.toml`, and give at least one provider in `Config.toml`. Each action then requires the scope `<collection>:<action>`, such as `employees:read`, unless `scopes` of `@dataservice:Expose` names others. For example, Basic auth with a file user store:

```toml
[[dataserviceConfig.serviceConfig.auth]]
[dataserviceConfig.serviceConfig.auth.fileUserStoreConfig]

[[ballerina.auth.users]]
username = "reader"
password = "<password>"
scopes = ["employees:read"]
```

## The generated HTTP API

Each exposed entity is a collection named after it, with the first word in lowercase and the last in plural: `employees` for `Employee`, `projectAssignments` for `ProjectAssignment`. For an entity `Employee` with the key `id`, under the default base path `/api`:

| Operation | Request | Success response |
|---|---|---|
| List | `GET /api/employees` | `200`, `{"items": [...], "hasMore": false}` |
| Get one | `GET /api/employees/{id}` | `200`, the record |
| Get related | `GET /api/employees/{id}/department` | `200`, the related record, or a list as above for a to-many relation |
| Create | `POST /api/employees` with a record, or an array of records | `201`, the created record with a `Location` header, or a list for an array |
| Update | `PATCH /api/employees/{id}` with the fields to change | `200`, the updated record |
| Delete | `DELETE /api/employees/{id}` | `200`, the deleted record |

The table shows the responses when the caller can read the entity. When the entity does not allow read, or, with auth, when the caller has no read scope, the response has no body: create answers `201`, and update and delete answer `204`. Update also answers `204` when the record is saved but cannot be read back.

An entity with a composite key takes one path segment per key field. An operation that `@dataservice:Expose` does not allow is answered with `405`. A relation is served only when both of its entities are exposed and allow read. `OPTIONS /api` answers with a `Link` header that names the OpenAPI definition and Swagger UI of the service.

List takes these query parameters:

| Parameter | Example | Meaning |
|---|---|---|
| `filter` | `filter={"name":{"startsWith":"A"},"hiredOn":{"gte":"2024-01-01"}}` | A JSON object of field conditions: `eq`, `ne`, `anyOf`, `lt`, `lte`, `gt`, `gte`, `contains`, `startsWith` and `isNull` |
| `sort` | `sort=name,-hiredOn` | Field names; `-` sorts a field descending |
| `size`, `offset` | `size=20&offset=40` | The page size and the records to skip. Without `size`, a page holds `pageSize` records, `100` by default, and `size` is at most `maxPageSize`, `1000` by default; both are runtime settings |
| `fields` | `fields=name,email,department` | The fields to return; a relation name includes the related record |

For the details, see the [specification](https://github.com/ballerina-platform/module-ballerina-dataservice.http/blob/main/docs/spec/spec.md).
