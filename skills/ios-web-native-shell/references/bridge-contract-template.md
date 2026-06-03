# Bridge Contract Template

Use this template when documenting or creating the web/native API.

```markdown
# Web/Native Bridge Contract

## Overview

- Native platform:
- Web app:
- Bridge namespace/channel:
- Contract version:
- Authentication model:
- Allowed hosts:

## Native-To-Web Inputs

| Name | Mechanism | Source | Lifetime | Sensitive | Required before first paint | Notes |
|---|---|---|---|---|---|---|
| exampleKey | localStorage | native device id | install | no | yes | Used for device identification |

## Cookies

| Name | Domain | Path | Secure | HttpOnly | SameSite | Source | Lifetime | Notes |
|---|---|---|---|---|---|---|---|---|
| session | .example.com | / | yes | yes | Lax | native/server | session | Web auth |

## Web-To-Native Messages

### `message.name`

- Direction: web -> native
- Purpose:
- Payload:

```json
{
  "action": "example",
  "data": {}
}
```

- Success response:

```json
{
  "ok": true
}
```

- Error response:

```json
{
  "ok": false,
  "code": "cancelled",
  "message": "User cancelled"
}
```

- Native side effects:
- Cancellation behavior:
- Timeout behavior:
- Owner:
- Manual tests:

## Native-To-Web Events

### `event.name`

- Direction: native -> web
- Trigger:
- Delivery mechanism: JavaScript call, URL load, storage update, or cookie update
- Payload:
- Retry behavior:

## Deep Link Routing

| Incoming URL | Auth required | Native action | Web route | Deferred while locked | Notes |
|---|---|---|---|---|---|
| example://settings | yes | route to web | /settings | yes |  |

## Native Capability Flows

| Flow | Trigger message | Native SDK/API | Presentation | Result returned to web | Cancel behavior |
|---|---|---|---|---|---|
| Link account | native.startFlow | SDK name | modal | success boolean | returns cancelled |

## Security Notes

- Token exposure:
- Cookie clearing:
- Website data clearing:
- External URL policy:
- Logging restrictions:

## Open Questions

- 
```
