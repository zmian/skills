# Audit Checklist

Use this checklist to reverse-engineer an existing iOS app that hosts web content.

## 1. Entry and Shell

- Find `@main`, `UIApplicationDelegate`, `SceneDelegate`, root `View`, root `UIViewController`, and any app coordinator.
- Identify when the app shows onboarding/native screens versus web content.
- Record only framework mechanics that affect the web/native contract; do not center the analysis on state-management architecture.

## 2. Web Container

Search for:

```bash
rg -n "WKWebView|WebView|UIViewRepresentable|UIViewControllerRepresentable|WKNavigationDelegate|WKUIDelegate|WKScriptMessageHandler|WKScriptMessageHandlerWithReply|evaluateJavaScript|load\\(|URLRequest"
```

Capture:

- Where the `WKWebView` is created.
- Whether it is SwiftUI, UIKit, or a shared package wrapper.
- Delegates and message handlers.
- `WKWebViewConfiguration`, `WKUserContentController`, `WKWebsiteDataStore`, process pool, preferences, custom user agent, inspection/debug flags.
- Pull-to-refresh, progress loaders, back/forward gestures, link preview behavior, new-window handling.

## 3. URL Source

Trace the web URL to its source:

- Static URL or path.
- Environment config.
- Info.plist or build setting.
- Remote config or feature flag.
- Per-route URL construction.

Record whether app links are loaded by changing the URL, injecting JavaScript, or letting the web app route internally.

## 4. Native-To-Web Inputs

Look for:

- `HTTPCookie`, `WKHTTPCookieStore`, `HTTPCookieStorage`.
- `WKUserScript`.
- `localStorage`, `sessionStorage`.
- Request headers.
- Custom user agent.
- Query parameters or bootstrap URLs.

For each input, record name, value source, lifetime, security sensitivity, and whether web relies on it before first paint.

## 5. Web-To-Native Bridge

Search for:

```bash
rg -n "addScriptMessageHandler|WKScriptMessage|WKScriptMessageHandlerWithReply|window\\.webkit\\.messageHandlers|postMessage|userContentController|evaluateJavaScript"
```

For each handler:

- Handler/channel name.
- Accepted payload shapes.
- Return value shape.
- Async behavior.
- Native side effects.
- Web call sites if available.
- Error behavior and timeout behavior.

## 6. Auth And Session

Trace:

- Where access, refresh, device, and widget/API tokens are stored.
- How native signs in and signs out.
- How the web app becomes authenticated.
- Token refresh behavior.
- Cookie updates after refresh.
- Session lock/unlock behavior.
- Cache, cookie, and website-data purging.

Flag any token exposed to JavaScript storage, broad cookie domains, missing `Secure`, missing `HttpOnly` where applicable, or stale cookies after signout.

## 7. Deep Links

Trace:

- `onOpenURL`, `continue userActivity`, app links, custom schemes, notification taps, deferred attribution links.
- Whether links are deferred while signed out or locked.
- Whether the final route is loaded as a URL or sent to web via JavaScript.
- Whether native intercepts specific paths for native flows.

## 8. Native Capability Flows

Find flows where web asks native to do something:

- Payments, Plaid/banking, identity verification, auth providers.
- Push notification permissions.
- Biometrics/session unlock.
- Camera/photo/file picker.
- Support chat.
- External browser/auth sessions.

Record trigger message, native SDK used, presentation style, callback/result sent to web, and failure/cancel states.

## 9. Output

Summarize confirmed behavior separately from likely or missing behavior. Include file links and line numbers for every important claim when working in a local repo.
