# Changelog

## 1.0.8

This release removes public methods, so it is source-breaking for apps that use them.

### Breaking
- Removed `TrackingService.addEnrichment(pluginId:arguments:variables:)` and `TrackingService.addCustomEnrichment(pluginId:arguments:variables:)`. The SDK no longer sends enrichment data (`data.enrichment` is gone from the payload).
  **Migration:** delete the calls.

### Added
- `TrackingService.userID` (get/set): read the User-ID or set your own. A custom ID is kept across launches and does not have to follow the generated format.
- `TrackingService.sessionID` (get/set): read the current session ID (starts a session if none is active) or set your own.
- `JentisService.configure(with:userID:sessionID:)`: pass the User-ID and Session-ID at startup when they are already known. Both are optional and behave like the `userID` / `sessionID` setters.
- `TrackingService.consents`: the vendor consents last set; empty if none were set.
- `TrackingService.updateConsents(_:) async throws`: stores the consents and sends them to JENTIS; throws if sending fails.
- `JentisPropertyValue`: `push(_:)` and `addToCart(_:)` now take `[String: JentisPropertyValue]`. `String`, `Bool`, `Int`, `Double`, `Float`, arrays and sets conform, so you pass native values and the compiler rejects unsupported types. Dictionary literals keep compiling unchanged.
- `TrackingService.isAdIDCollectionEnabled` (get/set, default `false`, kept across launches): sends the advertising ID (IDFA) as `app_device_ad_id` when tracking is authorized via App Tracking Transparency. The SDK never shows the ATT prompt.
- Privacy manifest (`PrivacyInfo.xcprivacy`) in the framework: tracking, Device ID, User ID, Product Interaction, and `UserDefaults` access (reason `CA92.1`).

### Changed
- Sessions now follow the product rules:
  - a session never expires while the app is in the foreground;
  - the timeout only counts while the app is in the background;
  - the session ends when the app is terminated.
  
  The SDK observes the app lifecycle automatically.
- `TrackConfig.sessionTimeoutInSeconds` is now applied (it was ignored before). `nil`, `0` or negative values use the default of 1800 seconds.
- A new or changed User-ID or Session-ID is reported with action `new` on the next request, then `update`.
- The identity and session state is safe to use from any thread.

### Deprecated
- `TrackingService.push(_: [String: Any])` and `addToCart(_: [String: Any])` → pass `[String: JentisPropertyValue]`. They still work; only calls with a `[String: Any]` variable see the warning.
- `TrackingService.setConsents(_:)` → use `updateConsents(_:)`. It still works.
- `SessionManager.getCurrentSessionID()` / `setCurrentSessionID(_:)` → use `TrackingService.shared.sessionID`.
- `SessionManager.startObservingAppLifecycle()`: no longer needed.
- `SessionManager.getLastActiveTimestamp()` / `setLastActiveTimestamp(_:)`: will be removed.

### Fixed
- Calling `TrackingSettings.clearConfigFromUserDefaults()` after configuring made the next `submit()` crash (`fatalError`), and `/monitor` requests as well. Submits now use the settings the SDK was configured with; `/monitor` fails with an error instead.
- The authorization token was written to the system log with every request. The `Authorization` header is now redacted in logs.
- `app_device_id` was a new random value on every event. It is now a random ID created once and kept across launches (it resets when the app is deleted).
- `app_device_network_type` and `app_device_carrier` were always `Unknown`. The network type is now followed live and sent as `wifi`, `mobile`, `ethernet`, `other` or `offline` (same values as Android, plus `ethernet` and `other`). The carrier is sent when iOS provides it; since iOS 16.4 Apple no longer exposes it, so it stays `Unknown` there.
- Numbers from Objective-C or `JSONSerialization` (`NSNumber`) with value `0` or `1` were sent as `false`/`true`. They are now sent as numbers; only real booleans are sent as booleans.
- Numbers inside arrays (for example `[1, 2, 3]`) and nested arrays were silently left out. They are now sent.
- Pushing a value of an unsupported type (for example `Date`) crashed the app. The value is now left out and a warning is logged.
