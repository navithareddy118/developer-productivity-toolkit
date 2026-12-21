# API Documentation Template

Fill in this layout. Replace text in angle brackets. Omit body sections that do not apply; never fill them with generic text. Use `[TBD: <what is missing>]` where a source does not give the information. If the project has its own API doc format, follow it instead and keep the Documentation notes.

---

**Audience:** <Developer | Tester | End user> | **Sources:** <n> files (see Documentation notes)

# <API name>

<One or two sentences: what this API does and who calls it.>

## Overview

| Item | Value |
|---|---|
| Base URL / prefix | `<e.g. /api/v1>` |
| Format | `<e.g. JSON>` |
| Authentication | <scheme, e.g. Bearer token in `Authorization` header> |
| Version | <version, only if defined> |

## Authentication

<How to authenticate, from the auth middleware or spec. Omit if the API has no auth.>

## Endpoints

| Method | Path | Summary | Auth |
|---|---|---|---|
| `GET` | `/<path>` | <summary> | <Yes / No> |

---

### `<METHOD> /<path>`

<What the endpoint does.>

**Path parameters**

| Name | Type | Required | Description |
|---|---|---|---|
| `<id>` | `<string>` | Yes | <description> |

**Query parameters**

| Name | Type | Required | Default | Description / constraints |
|---|---|---|---|---|
| `<name>` | `<type>` | No | `<default>` | <description> |

**Headers** *(only non-standard or required ones)*

| Name | Required | Description |
|---|---|---|
| `<Header-Name>` | Yes | <description> |

**Request body**

| Field | Type | Required | Description / constraints |
|---|---|---|---|
| `<field>` | `<type>` | Yes | <description> |

```json
{
  "<field>": "<example value matching the schema>"
}
```

**Responses**

| Status | Meaning | Body |
|---|---|---|
| `200` | <meaning> | <schema name or short description> |
| `4xx` | <meaning> | <error format> |

```json
{
  "<field>": "<example value matching the schema>"
}
```

**Example request**

```bash
curl -X <METHOD> "https://api.example.com/<path>" \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{"<field>": "<value>"}'
```

*Repeat the endpoint block for each endpoint. For testers, add the valid ranges and the error message for each validation rule. For end users, replace schemas with plain-language descriptions of what to send and what comes back.*

## Errors

<Common error format and shared error cases, from the error handler.>

| Status | Code / message | When it happens |
|---|---|---|
| `<status>` | `<code or message>` | <condition> |

## Pagination, rate limits and other conventions

<Only if implemented or specified.>

---

## Documentation notes

### Sources
| Source | What it confirmed |
|---|---|
| `<path/to/file:line>` | <e.g. route definition for GET /users> **[Verified]** |

### Missing information
| # | What is missing | Where it is needed | Question to ask / file to check |
|---|---|---|---|
| M1 | <e.g. response body for 404> | <section> | <question> |

### Assumptions
- **A-1** <assumption> (affects: <section>)

### Recommendations
- **R-1** <suggestion>: <reason>
