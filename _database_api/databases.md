---
title: Databases
layout: default
---

# Databases

--- row ---

**Databases attributes**

{:.table}
| field                         | type    | description                                    |
| ----------------------------  | ------- | ---------------------------------------------- |
| id                            | string  | unique ID                                      |
| resource_id                   | string  | resource reference                             |
| app_name                      | string  | name of the linked application                 |
| created_at                    | date    | creation date of the database                  |
| encryption_at_rest            | boolean | is encryption at rest enabled on this database |
| plan                          | string  | name of the application plan                   |
| status                        | string  | status of the current database                 |
| type_id                       | string  | database type ID                               |
| type_name                     | string  | database type Name                             |
| version_id                    | string  | database version ID                            |
| readable_version              | string  | human readable database version                |
| hostname                      | string  | FQDN and port of the database                  |
| instances                     | array   | list of all database instances                 |
| next_version_id               | string  | ID of the next database version to upgrade to  |
| features                      | array   | list of all database features                  |
| current_operation_id          | string  | ID of the operation currently being executed   |
| cluster                       | boolean | is this database in a cluster setup            |
| periodic_backups_enabled      | boolean | true if periodic backups are enabled           |
| periodic_backups_scheduled_at | array   | hours of the day of the periodic backup (UTC)  |
| maintenance_window            | object  | database maintenance window                    |

**Instance attributes**

{:.table}
| field    | type    | description                               |
| -------- | ------  | ----------------------------------------- |
| id       | string  | unique ID                                 |
| hostname | string  | FQDN of the instance                      |
| port     | integer | instance port                             |
| status   | string  | status of the current instance            |
| type     | string  | is this node a database node or a gateway |

**Maintenance window attributes**

{:.table}
| field             | type    | description                                                 |
| ----------------- | ------  | ----------------------------------------------------------- |
| weekday_utc       | integer | day of the week on which the maintenance window will start  |
| starting_hour_utc | integer | hour at which the maintenance window will start             |
| duration_in_hour  | integer | duration of the maintenance window in hours (not updatable) |

||| col |||

Example object:

```json
{
  "database": {
    "id": "5c599fd6f18b3202f7ab4e66",
    "resource_id": "my-db-123",
    "app_name": "my-app",
    "created_at": "2019-02-05T15:38:14.343+01:00",
    "encryption_at_rest": true,
    "features": [
      {
        "name": "redis-rdb",
        "status": "ACTIVATED"
      }
    ],
    "maintenance_window": {
      "weekday_utc": 3,
      "starting_hour_utc": 21,
      "duration_in_hour": 8
    },
    "plan": "redis-sandbox",
    "status": "running",
    "type_id": "5bf30d1104c87f000161285a",
    "type_name": "redis",
    "version_id": "5bf30d1104c87f000161285b",
    "instances": [
      {
        "id": "a7ecbaf9-7f3c-4324-bf35-975f546718c2",
        "hostname": "a7ecbaf9-7f3c-4324-bf35-975f546718c2.test-db.redis.dbs.scalingo.com",
        "port": 1234,
        "status": "running",
        "type": "db-node"
      }
    ],
    "next_version_id": "668be5e8b07f4c00121ab5e6",
    "readable_version": "3.2.9-1",
    "hostname": "my-db-123.redis.b.osc-fr1.scalingo-dbs.com:35123",
    "current_operation_id": null,
    "cluster": true,
    "periodic_backups_enabled": true,
    "periodic_backups_scheduled_at": [0]
  }
}
```

--- row ---

## Retrieve Database Information

--- row ---

`GET https://$DB_API_URL/api/databases/[:db_id]`

Retrieve information of a specific database.

To find the database ID you must use our [addon API documentation](/addons).
The ID to use correspond to the addon's `id` field.


||| col |||

Example request

```shell
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X GET https://$DB_API_URL/api/databases/my-db-123
```

Returns 200 OK

```json
{
  "database": {
    "id": "5c599fd6f18b3202f7ab4e66",
    "resource_id": "my-db-123",
    "app_name": "my-app",
    "created_at": "2019-02-05T15:38:14.343+01:00",
    "encryption_at_rest": true,
    "features": [
      {
        "name": "redis-rdb",
        "status": "ACTIVATED"
      }
    ],
    "maintenance_window": {
      "weekday_utc": 3,
      "starting_hour_utc": 21,
      "duration_in_hour": 8
    },
    "plan": "redis-sandbox",
    "status": "running",
    "type_id": "5bf30d1104c87f000161285a",
    "type_name": "redis",
    "version_id": "5bf30d1104c87f000161285b",
    "instances": [],
    "next_version_id": "668be5e8b07f4c00121ab5e6",
    "readable_version": "3.2.9-1",
    "hostname": "my-db-123.redis.b.osc-fr1.scalingo-dbs.com:35123",
    "current_operation_id": null,
    "cluster": true,
    "periodic_backups_enabled": true,
    "periodic_backups_scheduled_at": [0]
  }
}
```

--- row ---

## Update a Database

--- row ---

`PATCH https://$DB_API_URL/api/databases/[:db_id]`

or

`PUT https://$DB_API_URL/api/databases/[:db_id]`

Update database settings.

||| col |||

Example request

```shell
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X PATCH https://$DB_API_URL/api/databases/my-db-123 \
  -d '{
    "database": {
      "periodic_backups_enabled": true,
      "periodic_backups_scheduled_at": 3
    }
  }'
```

Returns 200 OK

```json
{
  "database": {
    "id": "5c599fd6f18b3202f7ab4e66",
    "resource_id": "my-db-123",
    "app_name": "my-app",
    "created_at": "2019-02-05T15:38:14.343+01:00",
    "encryption_at_rest": true,
    "features": [
      {
        "name": "redis-rdb",
        "status": "ACTIVATED"
      }
    ],
    "maintenance_window": {
      "weekday_utc": 3,
      "starting_hour_utc": 21,
      "duration_in_hour": 8
    },
    "plan": "redis-sandbox",
    "status": "running",
    "type_id": "5bf30d1104c87f000161285a",
    "type_name": "redis",
    "version_id": "5bf30d1104c87f000161285b",
    "instances": [],
    "next_version_id": "668be5e8b07f4c00121ab5e6",
    "readable_version": "3.2.9-1",
    "hostname": "my-db-123.redis.b.osc-fr1.scalingo-dbs.com:35123",
    "current_operation_id": null,
    "cluster": true,
    "periodic_backups_enabled": true,
    "periodic_backups_scheduled_at": [3]
  }
}
```

--- row ---

## Upgrade a database

--- row ---

`POST https://$DB_API_URL/api/databases/[:db_id]/upgrade`

Upgrade the database to the next available version.

||| col |||

Example request

```shell
curl -H "Accept: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X POST https://$DB_API_URL/api/databases/my-db-123/upgrade
```

Returns 202 Accepted (Asynchronous task)

Headers:
  * `Location`: 'https://db-api.osc-fr1.scalingo.com/api/operations/609145e66ffbd934f6745bb4'

```json
{
  "message": "Database upgrade to 12.6.0-1 is pending",
  "operation_id": "609145e66ffbd934f6745bb4",
  "build": 1,
  "created_at": "2021-03-23T10:00:09.498+01:00",
  "database_type_id": "5d0b95b801dcea2f34b18f1a",
  "deleted_at": null,
  "features": [
    "tls"
  ],
  "maintenance_window": {
    "weekday_utc": 3,
    "starting_hour_utc": 21,
    "duration_in_hour": 8
  },
  "major": 12,
  "minor": 6,
  "patch": 0,
  "release_number": 230,
  "updated_at": "2021-03-23T10:00:09.498+01:00",
  "warning_message": "",
  "allowed_plugins": [],
  "id": "6051fe19406c31aaafd31a05"
}
```


--- row ---

## Recovery window for Point-in-Time Restoration

--- row ---

`GET https://$DB_API_URL/api/databases/[:db_id]/pitr/recovery_window`

Fetch the recovery window for a given database, to then use the restore endpoint. This is available for PostgreSQL databases and
MySQL databases on Dedicated Resources.

||| col |||

Example request

```shell
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X GET https://$DB_API_URL/api/databases/my-db-123/pitr/recovery_window
```

Returns 200 OK

```json
{
  "recovery_window": {
    "earliest_recoverable_at": "2026-04-23T08:00:00Z",
    "latest_recoverable_at": "2026-04-30T22:00:00Z"
  }
}
```

--- row ---

## Point-in-Time Restoration

--- row ---

`POST https://$DB_API_URL/api/databases/[:db_id]/pitr/restore`

Restore the database data at a specific point in time. This is available for PostgreSQL databases and
MySQL databases on Dedicated Resources.

||| col |||

Example request

```shell
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X POST https://$DB_API_URL/api/databases/my-db-123/pitr/restore \
  -d '{
    "restore_time": "2019-07-18T23:00:00Z"
  }'
```

Returns 201 Created

```json
{
  "operation": {
    "id": "54100930736f7563d5030000",
    "created_at": "2019-07-19T10:17:52.690+02:00",
    "status": "pending",
    "type": "pitr_restore"
  }
}
```

--- row ---

## Reset the Default Password

--- row ---

`POST https://$DB_API_URL/api/databases/[:db_id]/reset_default_password`

Rotate the default database password. You need permission to update the add-on.

The database must be running.
Redis and Valkey restart during the reset. A stopped or unsupported database returns HTTP 422.

The response contains the operation, not the new password. Track its progress with
`GET /api/databases/[:db_id]/operations/[:operation_id]`.

Once the operation succeeds, the new password is available in the updated database
connection string. See [Accessing your database](https://doc.scalingo.com/platform/databases/access)
for more information.

||| col |||

Example request

```shell
curl -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X POST https://$DB_API_URL/api/databases/my-db-123/reset_default_password
```

Returns 202 Accepted

```json
{
  "operation": {
    "id": "op-123",
    "database_id": "my-db-123",
    "type": "reset_default_password",
    "status": "pending",
    "created_at": "2026-12-21T09:00:00Z",
    "finished_at": null,
    "error": null
  }
}
```

--- row ---

## Enable Feature

--- row ---

`POST https://$DB_API_URL/api/databases/[:db_id]/features`

Enable a togglable feature for the given database.

Generic features are:

* `force-ssl`: Enforce database configuration to accept only TLS encrypted connections from clients
* `publicly-available`: Require `force-ssl`, make the database accessible through its URL on the internet and not only in Scalingo infrastructure

Redis-specific features are:

* `redis-rdb`: Enable RDB dump persistency mode writing down on disk database data (enabled by default)
* `redis-aof`: Enable Append-Only File persistency mode to write down all commands and prevent data loss
* `redis-cache`: Enable cache mode for Redis deployments (least used data are automatically dropped)

A `status` is returned, its state can be one of the following:
* `PENDING_TO_ACTIVATE`: The feature is being enabled asynchronously, please poll the database resource to get updates
* `PENDING_TO_REMOVE`: The feature is being disabled asynchronously, please poll the database resource to get updates
* `ACTIVATED`: The feature has been successfuly enabled
* `FAILED`: Something wrong happened, please reach our support to get more information

||| col |||

Example request

```shell
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X POST https://$DB_API_URL/api/databases/my-db-123/features \
  -d '{ "feature": {"name": "force-ssl"} }'
```

Returns 200 OK

```json
{
  "name": "force-ssl",
  "status": "PENDING_TO_ACTIVATE",
  "message": "force-ssl feature is being enabled"
}
```

--- row ---

## Disable Database Feature

--- row ---

`DELETE https://$DB_API_URL/api/databases/[:db_id]/features?feature=feature_name`

Disable a togglable feature for the given database.

||| col |||

```shell
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X DELETE https://$DB_API_URL/api/databases/my-db-123/features?feature=force-ssl
```

Returns 200 OK

```json
{
  "message": "force-ssl feature has been disabled",
}
```

--- row ---

## Actions over Database Management System

--- row ---

`POST https://$DB_API_URL/api/databases/[:db_id]/action`

This generic endpoint aims at wrapping direct actions over the running
database. The different possible actions depend on the type of the database,
as well as their parameters and return value.

Generic Parameters:

```json
{
  "action_name": "name-of-the-action",
  "params": {
    "option1": "value1"
  }
}
```

Generic Success response

```json
{
  "ok": 1,
  "result": {"prop1": "value1"}
}
```

Generic Error Response:

```json
{
  "ok": 0,
  "error": "something bad happened"
}
```

### MySQL

#### MySQL Logical Databases Management

* `list-databases`: List all logical databases of the database deployment

||| col |||

Result:

```json
{
  "ok": 1,
  "result": [
    {
      "name": "database-name-1234",
      "protected": true
    }, {
      "name": "custom-db",
      "protected": false
    }
  ]
}
```

--- row ---

* `create-database`: Create a new logical database

||| col |||

Params:

```json
{
  "action_name": "create-database",
  "params":  {
    "database_name": "custom-db"
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": {
    "name": "custom-db",
    "protected": false
  }
}
```

--- row ---

* `delete-database`: Delete a logical database

||| col |||

Params:

```json
{
  "action_name": "delete-database",
  "params":  {
    "database_name": "custom-db"
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

* `reset-database`: Delete all data inside a logical database

||| col |||

Params:

```json
{
  "action_name": "delete-database",
  "params":  {
    "database_name": "custom-db"
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

#### MySQL SQL Mode Configuration

* `get-sqlmode`: Get the current SQL Mode of the database

||| col |||

Params:

```json
{
  "action_name": "get-sqlmode",
  "params":  null
}
```

Response:

```json
{
  "ok": 1,
  "result": "ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION"
}
```

--- row ---

* `set-sqlmode`: Set the SQL Mode of the database

||| col |||

```json
{
  "action_name": "set-sqlmode",
  "params":  "NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO"
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

[MySQL documentation](https://dev.mysql.com/doc/refman/8.0/en/sql-mode.html)

### PostgreSQL

#### PostgreSQL Extensions Management

* `list-extensions`: List enabled PostgreSQL extensions and their version

||| col |||

```json
{
  "action_name": "list-extensions",
  "params": null
}
```

Response:

```json
{
  "ok": 1,
  "result": [
    {
      "name": "plpgsql",
      "version": "v1.0"
    }, {
      "name": "postgis",
      "version": "v2.5.0"
    }
  ]
}
```

--- row ---

#### PostgreSQL Running Queries Management

* `pg-list-queries`: List running and idle queries of the database

||| col |||

Params:

```json
{
  "action_name": "pg-list-queries"
}
```

Response:

```javascript
{
  "ok": 1,
  "result": [
    {
      "query": "SELECT * FROM users",
      "state": "active",
      "username": "username_1234",
      "query_start": "2020-05-10T09:00:00Z",
      "pid": 2000,
      "query_duration": 1000000000
    }, {
      // ...
    }
  ]
}
```

*`query_duration` is in nanoseconds*

--- row ---

* `pg-cancel-query`: Ask PostgreSQL to cancel: (`pg_cancel_backend` method)

||| col |||

Params:

```json
{
  "action_name": "pg-cancel-query",
  "params": {
    "pid": 2000
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

* `pg-terminate-query`: Force stop a running query (`pg_terminate_backend` method)

||| col |||

Params:

```json
{
  "action_name": "pg-terminate-query",
  "params": {
    "pid": 2000
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

[PostgreSQL documentation](https://www.postgresql.org/docs/12/functions-admin.html#FUNCTIONS-ADMIN-SIGNAL)

#### PostgreSQL Query Stats

* `pg-stat-statements-enable`: Enable the collect of stats using the extension pg-stat-statements.

||| col |||

Params:

```json
{
  "action_name": "pg-stat-statements-enable"
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

* `pg-stat-statements-reset`: Reset stats collect

||| col |||

Params:

```json
{
  "action_name": "pg-stat-statements-reset"
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

* `pg-stat-statements-list`: List current stats

||| col |||

Params:

```json
{
  "action_name": "pg-stat-statements-list"
}
```

Response:

```javascript
{
  "ok": 1,
  "result": [
    {
      "user_id": 1000,
      "query": "SELECT * FROM users",
      "calls": 24512,
      "rows": 500,
      "total_time": 1837.1,
      "min_time": 0.2,
      "max_time": 3.5,
      "mean_time": 0.6,
      "std_dev": 0.1
    }, {
       // ...
    }
  ]
}
```

--- row ---

[PostgreSQL documentation](https://www.postgresql.org/docs/12/pgstatstatements.html)

### MongoDB

#### MongoDB Logical Databases Management

* `list-databases`: List all logical databases of the database deployment

||| col |||

Result:

```json
{
  "ok": 1,
  "result": [
    {
      "name": "database-name-1234",
      "protected": true
    }, {
      "name": "custom-db",
      "protected": false
    }
  ]
}
```

--- row ---

* `create-database`: Create a new logical database

||| col |||

Params:

```json
{
  "action_name": "create-database",
  "params":  {
    "database_name": "custom-db"
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": {
    "name": "custom-db",
    "protected": false
  }
}
```

--- row ---

* `delete-database`: Delete a logical database

||| col |||

Params:

```json
{
  "action_name": "delete-database",
  "params":  {
    "database_name": "custom-db"
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

* `reset-database`: Delete all data inside a logical database

||| col |||

Params:

```json
{
  "action_name": "delete-database",
  "params":  {
    "database_name": "custom-db"
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

### InfluxDB

#### InfluxDB Retention Policy Management

* `list-retention-policies`: List existing retention policies

||| col |||

Params:

```json
{
  "action_name": "list-retention-policies"
}
```

Response:

```json
{
  "ok": 1,
  "result":  [
    {
      "name": "autogen",
      "duration": "0",
      "default": true
    }, {
      "name": "30-days",
      "duration": "30d",
      "default": false
    }
  ]
}
```

--- row ---

* `add-retention-policy`: Create a new retention policy

||| col |||

Params:

```json
{
  "action_name": "add-retention-policy",
  "params":  {
    "name": "30-days",
    "duration": "30d",
    "default": true
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

* `del-retention-policy`: Delete an existing retention policy

||| col |||

Params:

```json
{
  "action_name": "del-retention-policy",
  "params":  {
    "name": "30-days"
  }
}
```

Response:

```json
{
  "ok": 1,
  "result": null
}
```

--- row ---

[InfluxDB documentation](https://docs.influxdata.com/influxdb/v1.8/query_language/manage-database/)
