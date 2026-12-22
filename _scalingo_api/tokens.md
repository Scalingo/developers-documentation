---
title: Tokens
layout: default
---

# Tokens

--- row ---

API tokens are long-lived credentials. They are not usable directly against
our API: they must first be [exchanged for a Bearer
Token](#exchange-a-token-for-a-bearer-token), valid for an hour at most.

An API token can be given a limited lifetime when it is created. Once expired
or revoked, it can no longer be exchanged.

## Required authentication

Creating and rotating tokens require a session authenticated with your
username and password, an SSH key (through the CLI), or the dashboard. A Bearer
Token obtained by exchanging an API token cannot create or rotate tokens:
the request is refused with `403 Forbidden`. It can only revoke or delete the
API token it was exchanged from, for example to log out.

||| col |||

Example of a refused request

Returns 403 Forbidden

```json
{
  "error": "API tokens cannot be managed from a session authenticated by an API token. Log in with your password, an SSH key or the dashboard."
}
```

--- row ---

**Token attributes**

{:.table}
| field        | type                                                                  |
|--------------|-----------------------------------------------------------------------|
| id           | unique ID of the token                                                |
| name         | token name                                                            |
| created_at   | token creation date                                                   |
| issued_at    | date the token value was issued                                       |
| last_used_at | date of the last exchange of this token                               |
| expires_at   | expiration date of the token, `null` if it never expires              |
| token        | value of this token (this will only be shown once per token)          |


||| col |||

Example object

```json
{
  "id": "e061a292-bab4-47fa-bb08-d7f7895ae5b6",
  "name": "Test Token",
  "created_at": "2018-03-28T19:56:09.433Z",
  "issued_at": "2018-03-28T19:56:09.422Z",
  "last_used_at": null,
  "expires_at": "2018-04-27T19:56:09.422Z",
  "token": "tk-us-BQ3LRmLGc35pMjdgwjX6kI1IWh7MAYk2uqquYwLDxCd4fhSm"
}
```
--- row ---

## List your tokens

--- row ---

`GET https://auth.scalingo.com/v1/tokens`

List the active tokens of the authenticated user. Revoked and expired tokens
are not listed.

||| col |||
Example request

```sh
curl -H "Accept: application/json" -H "Content-Type: application/json" \
 -H "Authorization: Bearer $BEARER_TOKEN" \
 -X GET https://auth.scalingo.com/v1/tokens
```

Returns 200 OK

```json
{
  "tokens": [
    {
      "id": "7212518c-7eb3-47fd-a6da-a627d767d7eb",
      "name": "test-token",
      "created_at": "2018-03-28T20:13:48.704Z",
      "issued_at": "2018-03-28T20:13:48.698Z",
      "last_used_at": "2018-03-28T20:14:55.200Z",
      "expires_at": null
    },
    {
      "id": "00ac4742-8ff5-4306-932f-3078e28ecaff",
      "name": "CLI",
      "created_at": "2018-03-28T20:52:59.641Z",
      "issued_at": "2018-03-28T20:52:59.633Z",
      "last_used_at": null,
      "expires_at": "2018-04-27T20:52:59.633Z"
    }
  ]
}
```
--- row ---

## Create a token

`POST https://auth.scalingo.com/v1/tokens`

Parameters:

* `token.name`: Name of this token
* `token.expires_in` (optional): Lifetime of this token, one of `1h`, `1d`,
  `7d`, `30d` or `365d`. The token never expires when omitted or `null`. Any
  other value is refused with `422 Unprocessable Entity`.

This request must be authenticated with your username and password (see
[restrictions](#required-authentication)). If 2FA is enabled for this account, the
`X-Authorization-OTP` header must be defined.

||| col |||

Example request:

```sh
curl -H "Accept: application/json" -H "Content-Type: application/json" \
 -u "<your username>:<your password>" \
 -H "X-Authorization-OTP: 123456" \
 -X POST https://auth.scalingo.com/v1/tokens -d \
 '{
   "token": {
     "name": "Test Token",
     "expires_in": "30d"
   }
 }'
```

Returns 201 Created

```json
{
  "token": {
    "id": "e061a292-bab4-47fa-bb08-d7f7895ae5b6",
    "name": "Test Token",
    "created_at": "2018-03-28T19:56:09.433Z",
    "issued_at": "2018-03-28T19:56:09.422Z",
    "last_used_at": null,
    "expires_at": "2018-04-27T19:56:09.422Z",
    "token": "tk-us-BQ3LRmLGc35pMjdgwjX6kI1IWh7MAYk2uqquYwLDxCd4fhSm"
  }
}
```
--- row ---

## Rotate a token

Rotating a token replaces it with a new token, and revokes the old one in the
same operation: the old value can no longer be exchanged. The new token has a
new ID and a new value, and keeps the name and the lifetime of the old one: its
expiration date is computed again from the rotation date. Its `last_used_at` is
`null`.

The response contains the new token: its value is only shown once.

This request is refused with `403 Forbidden` when authenticated with a Bearer
Token exchanged from an API token (see [restrictions](#required-authentication)), even for the
token it was exchanged from. Revoked and expired tokens cannot be rotated
(`404 Not Found`).

`PATCH /v1/tokens/[:token_id]/renew` is a deprecated alias of this endpoint.

--- row ---

`PATCH https://auth.scalingo.com/v1/tokens/[:token_id]/rotate`

||| col |||

Example request

```sh
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $BEARER_TOKEN" \
  -X PATCH https://auth.scalingo.com/v1/tokens/00ac4742-8ff5-4306-932f-3078e28ecaff/rotate
```

Returns 200 OK


```json
{
  "token": {
    "id": "3f2c1b9e-6a5d-4c8e-9b7a-1d2e3f4a5b6c",
    "name": "CLI",
    "created_at": "2018-04-02T09:12:31.517Z",
    "issued_at": "2018-04-02T09:12:31.508Z",
    "last_used_at": null,
    "expires_at": "2018-05-02T09:12:31.508Z",
    "token": "tk-us-oW5StXWJ-SEQ1xDr6uyhe4_s4TUYcwWUJ-WWBHaM6sZnnvZs"
  }
}
```

--- row ---

## Exchange a token for a Bearer Token

Tokens are not usable directly against our API. To use a token against our API
you'll need to exchange it first. The generated Bearer Token is usable for an
hour, or until the API token expires if it expires sooner.

Exchanging an expired token returns `401 Unauthorized` with the error
`Token expired`. Exchanging a revoked, rotated or deleted token returns
`401 Unauthorized` with the error `Invalid credentials`.

--- row ---

`POST https://auth.scalingo.com/v1/tokens/exchange`

||| col |||

Example request:

```sh
curl -H "Accept: application/json" -H "Content-Type: application/json" \
 -u ":<your token>" \
 -X POST https://auth.scalingo.com/v1/tokens/exchange
```

Returns 200 OK

```json
{
  "token": "your-bearer-token"
}
```

--- row ---

## Revoke a token

Revoke the mentioned token: it can no longer be exchanged, and it is no longer
listed. Revoking a token that is already revoked or expired returns
`404 Not Found`.

When authenticated with a Bearer Token exchanged from an API token, only that
API token can be revoked: revoking any other token is refused with
`403 Forbidden` (see [restrictions](#required-authentication)).

--- row ---

`PATCH https://auth.scalingo.com/v1/tokens/[:token_id]/revoke`

||| col |||

Example request

```sh
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $BEARER_TOKEN" \
  -X PATCH https://auth.scalingo.com/v1/tokens/7212518c-7eb3-47fd-a6da-a627d767d7eb/revoke
```

Returns 204 No Content

--- row ---

## Delete a Token

Delete the mentioned token. Prefer [revoking a token](#revoke-a-token).

The same rules as for revocation apply: when authenticated with a Bearer Token
exchanged from an API token, only that API token can be deleted. Deleting a
revoked or expired token returns `404 Not Found`.

--- row ---

`DELETE https://auth.scalingo.com/v1/tokens/[:token_id]`

||| col |||

Example request

```sh
curl -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $BEARER_TOKEN" \
  -X DELETE https://auth.scalingo.com/v1/tokens/7212518c-7eb3-47fd-a6da-a627d767d7eb
```

Returns 204 No Content
