---
title: Metrics
layout: default
---

# Metrics

--- row ---

## Get Database Metrics

`GET https://$DB_API_URL/api/databases/[:database_id]/metrics`

Get a snapshot of database and instance metrics. For historical disk usage or
disk I/O, use the [instance metrics endpoint](#get-instance-metrics).

### Database Metrics

{:.table}
| field             | type                                      | description                         |
| --                | --                                        | --                                  |
| `cpu_usage`       | Percentage (0-100)                        | CPU usage of the database           |
| `database_size`   | Bytes                                     | Database size, when available       |
| `real_disk_size`  | Bytes                                     | Size of the database on disk        |
| `memory`          | See Database Memory Metrics               | Memory usage of the database        |
| `database_stats`  | See Database Stats                        | Database engine-specific metrics    |
| `instances_metrics` | Object keyed by instance ID             | Metrics for each instance           |

### Database Memory Metrics

{:.table}
| field          | type  | description                   |
| --             | --    | --                            |
| `memory`       | Bytes | RAM used                      |
| `memory_max`   | Bytes | Highest RAM usage recorded    |
| `memory_limit` | Bytes | RAM limit                     |
| `swap`         | Bytes | Swap used                     |
| `swap_max`     | Bytes | Highest swap usage recorded   |
| `swap_limit`   | Bytes | Swap limit                    |

### Instance Snapshot Metrics

{:.table}
| field                   | type                        | description                             |
| --                      | --                          | --                                      |
| `instance_id`           | String                      | ID of the instance                      |
| `instance_address`      | String                      | Hostname and port of the instance       |
| `real_disk_size`        | Bytes                       | Size of the instance on disk            |
| `cpu.usage_in_percents` | Percentage (0-100)          | CPU usage of the instance               |
| `memory`                | See Instance Memory Metrics | Memory usage of the instance            |

### Instance Memory Metrics

{:.table}
| field            | type  | description                   |
| --               | --    | --                            |
| memory_usage     | Bytes | Total RAM bytes used          |
| swap_usage       | Bytes | Total SWAP bytes used         |
| memory_limit     | Bytes | Max memory allocated          |
| swap_limit       | Bytes | Max SWAP allocated            |
| max_memory_usage | Bytes | highest memory usage recorded |
| max_swap_usage   | Bytes | highest swap usage recorded   |

### Database Stats

The database stats are database dependent

**InfluxDB**

{:.table}
| field     | type | description                           |
| --        | --   | --                                    |
| data_size | Byte | Database size as reported by InfluxDB |

**MongoDB**

{:.table}
| field        | type    | description                                           |
| --           | --      | --                                                    |
| collections  | Integer | Collections count                                     |
| Objects      | Integer | Objects count                                         |
| avg_obj_size | Integer | Average size of an object                             |
| data_size    | Bytes   | Total size of uncompressed data held in this database |
| storage_size | Bytes   | Total amount of space allocated for document storage  |
| num_extents  | Integer | Number of extends in the database                     |
| indexes      | Integer | Count of all the indexes created on every collections |
| index_size   | Integer | Total size of all indexes created on this database    |
| file_size    | Integer | Total size of the data files that hold the database   |


**MySQL**

{:.table}
| field               | type    | description                                               |
| --                  | --      | --                                                        |
| data_size           | Bytes   | Database size as reported by MySQL                        |
| current_connections | Integer | Count of current opened connections to the database       |
| max_connections     | Integer | maximum simultaneous connections accepted by the database |

**PostgreSQL**

{:.table}
| field               | type    | description                                               |
| --                  | --      | --                                                        |
| data_size           | Bytes   | Database size as reported by PostgreSQL                   |
| current_connections | Integer | Count of current opened connections to the database       |
| max_connections     | Integer | maximum simultaneous connections accepted by the database |



||| col |||

Example request

```sh
curl -H "Accept: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  "https://$DB_API_URL/api/databases/my-awesome-db-1234/metrics"
```

Returns 200 OK

```json
{
  "cpu_usage": 0,
  "memory": {
    "memory": 156426240,
    "memory_max": 222314496,
    "memory_limit": 536870912,
    "swap": 20480,
    "swap_max": 0,
    "swap_limit": 536870912
  },
  "database_stats": {
    "data_size": 11044896
  },
  "database_size": 11044896,
  "real_disk_size": 37825858,
  "instances_metrics": {
    "9f20c633-3507-4585-8cd0-f9ada91165c0": {
      "instance_id": "9f20c633-3507-4585-8cd0-f9ada91165c0",
      "instance_address": "9f20c633-3507-4585-8cd0-f9ada91165c0.my-awesome-db-1234.influxdb.dbs.scalingo.com:31376",
      "real_disk_size": 37825858,
      "cpu": {
        "usage_in_percents": 0
      },
      "memory": {
        "memory_usage": 156426240,
        "swap_usage": 20480,
        "memory_limit": 536870912,
        "swap_limit": 536870912,
        "max_memory_usage": 222314496,
        "max_swap_usage": 0
      }
    }
  }
}
```

--- row ---

## Get Historical Database Metrics

`GET https://$DB_API_URL/api/databases/[:database_id]/metrics/[:type]`

Get a database-wide time series for `cpu`, `memory`, or `swap`. Use the optional
`since` query parameter to set the lookback in hours (default: `3`).
The response is an array of points with an ISO 8601 `time` and a `value`.
CPU values are percentages; memory and swap values are in bytes.

||| col |||

Example request

```sh
curl -H "Accept: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  "https://$DB_API_URL/api/databases/my-awesome-db-1234/metrics/cpu?since=6"
```

Returns 200 OK

```json
[
  {
    "time": "2024-01-01T00:00:00Z",
    "value": 12.5
  }
]
```

--- row ---

## Get Instance Metrics

`GET https://$DB_API_URL/api/databases/[:database_id]/instances/[:instance_id]/metrics/[:type]`

Use the `id` from the `instances` list in the
[database details response](/databases/databases#retrieve-database-information).

{:.table}
| Query parameter | Type    | Description                                     |
| --              | --      | --                                              |
| `since`         | Integer | Lookback in hours (default: `3`).               |
| `last`          | Boolean | Request only the latest point with `last=true` (default: `false`). |

{:.table}
| Type     | Response                                                                 |
| --       | --                                                                       |
| `cpu`    | Array of `time` and `value` points. Values are percentages.               |
| `memory` | Array of `time` and `value` points. Values are in bytes.                   |
| `swap`   | Array of `time` and `value` points. Values are in bytes.                   |
| `disk`   | Object with a `disk_metrics` array. Each point has `time`, `disk_used`, and `disk_total`. Disk sizes are in bytes. |
| `diskio` | Object with a `diskio_metrics` array. Each point has `time` and the read and write rates described below. |

Each `time` is an ISO 8601 timestamp. If instance-level CPU, memory, or swap
metrics are not found, the API falls back to the database-wide series rather
than returning instance data.

For `diskio`, `diskio_reads` and `diskio_writes` are measured in operations per
second. `diskio_read_bytes` and `diskio_write_bytes` are measured in bytes per
second.

Requests for `disk` or `diskio` return `200 OK` with `{}` when the instance has
no volume. The API returns `404` when it cannot find the instance, its volume, or
the requested volume metrics, and `422` for an unsupported metric type.

||| col |||

Example request for disk I/O

```sh
curl -H "Accept: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  "https://$DB_API_URL/api/databases/my-awesome-db-1234/instances/9f20c633-3507-4585-8cd0-f9ada91165c0/metrics/diskio?since=6"
```

Returns 200 OK

```json
{
  "diskio_metrics": [
    {
      "time": "2024-01-01T00:00:00Z",
      "diskio_reads": 10.5,
      "diskio_writes": 20,
      "diskio_read_bytes": 4096,
      "diskio_write_bytes": 8192.5
    }
  ]
}
```

--- row ---

## Database Health

> This endpoint is only available for Elasticsearch databases

--- row ---

`GET https://$DB_API_URL/api/databases/[:db_id]/health`

{:.table}
| field   | type      | description                               |
| --      | --        | --                                        |
| epoch   | Timestamp | Timestamp of the reported health status   |
| status  | String    | Elasticsearch status (green, yellow, red) |
| cluster | string    | Name of the cluster                       |
| shards  | integer   | total shards count                        |


||| col |||

Example request

```sh
curl -H "Accent: application/json" \
  -H "Authorization: Bearer $DB_BEARER_TOKEN" \
  -X GET https://$DB_API_URL/api/my-awesome-db-1234/health
```

Returns 200 OK
```json
{
  "epoch": "1550839427",
  "status": "green",
  "cluster": "my-cluster",
  "shards": "141",
  "pending_tasks": "0"
}
```
