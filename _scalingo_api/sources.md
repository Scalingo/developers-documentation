---
title: Sources
layout: default
---

# Sources

--- row ---

Sources let you upload a tarball for an application deployment. After uploading the archive,
use its source ID to [create a deployment](/deployments#trigger-manually-a-deployment-from-an-archive).

--- row ---

**Source attributes**

{:.table}
| field        | type   | description                                      |
| ------------ | ------ | ------------------------------------------------ |
| id           | string | UUID to pass as `deployment.source_id`           |
| upload_url   | string | Pre-authenticated URL to upload a source archive |
| expired_at   | string | Source expiration timestamp in ISO 8601 format   |
| download_url | string | Deprecated download URL. Still returned for backward compatibility until a future release. |

||| col |||

Example object:

```json
{
  "id": "123e4567-e89b-12d3-a456-426655440000",
  "upload_url": "https://objects.example.com/sources/12/123e4567-e89b-12d3-a456-426655440000?X-Amz-Signature=example",
  "expired_at": "2026-12-23T13:00:00Z",
  "download_url": "https://objects.example.com/sources/12/123e4567-e89b-12d3-a456-426655440000?X-Amz-Signature=download-example"
}
```

--- row ---

## Create a source

--- row ---

`POST https://$SCALINGO_API_URL/v1/sources`

By default, each user can create 10 sources per region in a rolling one-hour window. The API returns
`429 Too Many Requests` when you reach your limit. [Contact Scalingo support](mailto:support@scalingo.com)
if you need a higher limit.

The `upload_url` is valid for one hour. The `expired_at` timestamp indicates when the source's upload window ends.
Use the full URL from the API response, including its query string.

The `upload_url` is designed to be used in a `PUT` HTTP Request:

```shell
curl --fail -H "Content-Type: application/x-gzip" -X PUT --upload-file ./archive.tar.gz "$UPLOAD_URL"
```

After uploading, send `source.id` as `deployment.source_id` before `expired_at`, using the same
authenticated account that created the source. Do not send `source_url` in the same request.
Use `source.id` instead of `download_url` in new integrations. The API still returns `download_url`
for compatibility with older clients until the new Scalingo CLI is published. A separate rollout
change will then remove the field.

||| col |||

Example request

```shell
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $BEARER_TOKEN" \
  -X POST https://$SCALINGO_API_URL/v1/sources
```

Returns 201 Created

```json
{
  "source": {
    "id": "123e4567-e89b-12d3-a456-426655440000",
    "upload_url": "https://objects.example.com/sources/12/123e4567-e89b-12d3-a456-426655440000?X-Amz-Signature=example",
    "expired_at": "2026-12-23T13:00:00Z",
    "download_url": "https://objects.example.com/sources/12/123e4567-e89b-12d3-a456-426655440000?X-Amz-Signature=download-example"
  }
}
```
