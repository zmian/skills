---
name: ios-web-native-shell
description: Audit, design, document, or implement native iOS shells for existing web apps using WKWebView. Use when Codex needs to inspect or build a native container around a web product, define a web/native bridge, map auth cookies or token handoff, handle deep links, add native SDK flows launched from web, or produce an architecture/implementation plan for turning a web app into an iOS app.
---

# iOS Web Native Shell

## Principle

Treat the iOS app as a native runtime, trust boundary, and capability layer around a web product. Focus on the web/native contract: URL loading, auth/session handoff, cookies, storage, JavaScript bridge, deep links, native overlays, and cache/security behavior. Ignore the app's state-management framework unless it directly affects that contract.

## Workflow

1. Identify the native shell entry point and the screen that hosts signed-in web content.
2. Locate the actual web view implementation: search for `WKWebView`, `UIViewRepresentable`, `UIViewControllerRepresentable`, `WKScriptMessageHandler`, `WKScriptMessageHandlerWithReply`, `WKNavigationDelegate`, `WKUIDelegate`, `evaluateJavaScript`, and `window.webkit.messageHandlers`.
3. Identify the loaded URL source: build settings, Info.plist, environment configuration, remote config, feature flag, or hard-coded URL.
4. Map native-to-web inputs: cookies, local storage, injected scripts, headers, custom user agent, device identifiers, app version/build, and native-client markers.
5. Map web-to-native messages: handler names, payload shapes, response values, async behavior, error behavior, and native side effects.
6. Map auth/session lifecycle: token storage, session bootstrap, refresh, lock/unlock, signout, cookie sync, data-store clearing, and protected data behavior.
7. Map navigation/deep links: incoming URL handling, deferred links, conversion to web routes, native route interception, and whether routing happens through URL loads or JavaScript.
8. Map native capability handoffs: payments, banking SDKs, auth SDKs, biometrics, push notifications, support chat, file pickers, camera, and external browser flows.
9. Produce the requested output: architecture doc, bridge contract, implementation plan, code changes, or gap analysis.

## Output Modes

When auditing an existing app, start with `references/audit-checklist.md`.

When implementing a new shell for an existing web app, start with `references/shell-implementation.md`.

When documenting the web/native API, use `references/bridge-contract-template.md`.

## Search Hints

Use fast source search before reading broad files:

```bash
rg -n "WKWebView|WebView|WKScriptMessageHandler|WKScriptMessageHandlerWithReply|WKNavigationDelegate|WKUIDelegate|evaluateJavaScript|window\\.webkit|messageHandlers|postMessage|HTTPCookie|localStorage|onOpenURL|NSUserActivity|universal link|deep link|SFSafariViewController|ASWebAuthenticationSession"
```

Also search package checkouts and local shared libraries; many apps wrap `WKWebView` in a design-system or platform package rather than defining it in the main target.

## Architecture Doc Shape

Prefer this structure unless the user asks for a different format:

```markdown
# Native Web Shell Architecture

## Summary
## Entry Points
## Web Container
## Loaded URLs
## Native-to-Web Inputs
## Web-to-Native Messages
## Auth and Session Lifecycle
## Deep Link Routing
## Native SDK / Capability Flows
## Cache, Storage, and Security Behavior
## Gaps and Risks
## Recommended Implementation Plan
```

## Implementation Bias

Keep the native shell small and explicit. Put only native-only capabilities in the bridge. Let the web app own ordinary product routing and UI when possible. Put secrets and long-lived tokens in native secure storage, not JavaScript storage. Use cookies or a one-time bootstrap token for web authentication only after deciding the threat model.

Define bridge messages as a versioned contract before adding many handlers. Every message should have an owner, payload schema, response schema, error behavior, and at least one manual verification case.
