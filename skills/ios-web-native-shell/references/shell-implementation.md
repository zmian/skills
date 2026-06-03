# Shell Implementation Guide

Use this guide when turning an existing web app into an iOS app using a native shell.

## Recommended Components

- `NativeWebContainer`: owns the `WKWebView` and rendering policy.
- `WebEnvironment`: resolves base URL, allowed hosts, app build/version, and feature flags.
- `WebBridge`: defines message handlers and typed payload/response models.
- `SessionCoordinator`: owns sign-in, signout, lock/unlock, token refresh, and auth state.
- `CookieSynchronizer`: mirrors native auth/session state into the web data store.
- `DeepLinkRouter`: converts app links, push notification links, and attribution links into web routes or native flows.
- `NativeFlowPresenter`: presents native SDK flows launched from web and returns results.
- `StorageCleaner`: clears cookies, website data, caches, and native persisted data on signout or account switch.

Use the host app's existing architecture and naming conventions. These component names are roles, not mandatory type names.

## Minimal WKWebView Wrapper

The wrapper should support:

- URL or `URLRequest` loading.
- `WKWebViewConfiguration` setup before creating the web view.
- Script message handlers.
- Cookie injection before first load.
- User script injection at document start for required bootstrap values.
- Navigation policy for external schemes and disallowed hosts.
- New-window handling for `target=_blank`.
- Process termination reload.
- Optional pull-to-refresh and progress state.

Avoid repeatedly calling `load` from every SwiftUI update unless the wrapper protects against unnecessary reloads.

## Auth Handoff Options

Choose one explicitly:

- Cookie session: native stores tokens securely, server/web session is represented by secure cookies.
- Access-token cookie: native stores tokens securely and mirrors a short-lived access token cookie to web.
- One-time bootstrap token: native loads web with a single-use token that web exchanges server-side for a session.
- Web-owned auth: web handles auth fully, native only hosts it. Use this only when native secure storage and native SDK flows are not needed.

Prefer native secure storage for long-lived secrets. Do not put refresh tokens in local storage. If JavaScript must see a token, make it short-lived and document why.

## Bridge Design

Use one bridge namespace/channel unless there is a clear separation reason. Keep messages typed and versionable.

Recommended initial messages:

- `session.refresh`: web reports expired session; native refreshes and updates web auth state.
- `session.signOut`: web requests native signout and cleanup.
- `native.openExternalUrl`: web asks native to open a URL with policy checks.
- `native.requestPushPermission`: web asks native to request notifications.
- `native.startFlow`: web launches a named native SDK flow with typed payload.
- `app.ready`: web tells native first meaningful app state is ready.

Each message must define:

- Direction.
- Payload schema.
- Response schema.
- Error codes.
- Cancellation behavior.
- Threading/main-actor expectations.
- Web and native owners.

## Deep Link Strategy

Pick one:

- Load route URL: native turns the app link into `https://web.app/path?...` and loads or reloads the web view.
- JavaScript routing: native waits for web readiness, then calls a web router function.
- Web self-routing: native only launches base URL and web reads the original link from query/cookie/storage.

For locked or signed-out states, store pending links and replay after authentication/unlock. Define which links can be handled before auth.

## Security Defaults

- Restrict navigations to allowed hosts unless opening externally.
- Open `mailto:`, `tel:`, and `sms:` externally.
- Clear `WKWebsiteDataStore` on signout/account switch when auth is cookie-based.
- Avoid broad cookie domains unless required for shared subdomains.
- Use `Secure`; use `HttpOnly` when JavaScript does not need to read the cookie.
- Keep debug-only trust exceptions and web inspection behind debug checks.
- Avoid logging tokens, session cookies, and bridge payloads containing PII.

## Verification Matrix

Before shipping, manually verify:

- First launch and first web load.
- Sign-in and web authenticated state.
- Token expiration and refresh.
- Signout clears cookies and web state.
- Lock/unlock does not leak sensitive web content.
- Deep link while cold-started, backgrounded, locked, and signed out.
- Native SDK flow success, failure, and cancel.
- External link handling.
- Offline and web process termination recovery.
