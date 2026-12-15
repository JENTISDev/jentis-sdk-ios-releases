
# JentisSDK Documentation

## Overview
JentisSDK is a robust iOS SDK designed to facilitate app tracking to Jentis. This documentation provides details on installation, initialization, and usage of the SDK, including advanced configuration options.

Requires iOS 15 or later. See [CHANGELOG.md](CHANGELOG.md) for changes between releases.

---

## Table of Contents
1. [Installation](#installation)
2. [Initialization](#initialization)
3. [Usage](#usage)
   - [Setting User Consents](#setting-user-consents)
   - [User and Session Identifiers](#user-and-session-identifiers)
   - [How Sessions Work](#how-sessions-work)
   - [Advertising ID](#advertising-id)
   - [Tracking Custom Events](#tracking-custom-events)
   - [Submitting Data](#submitting-data)
   - [Add to Cart](#add-to-cart)
   - [Configuring Log Level](#configuring-log-level)
4. [TrackConfig Details](#trackconfig-details)
5. [Offline Mode](#offline-mode)
6. [License](#license)

---

## Installation

### Swift Package Manager
Add `JentisSDK` as a dependency in your `Package.swift` file:
```swift
dependencies: [
    .package(url: "https://github.com/JENTISDev/jentis-sdk-ios-releases.git", from: "1.0.0")
]
```

### Manual Integration
Download `JentisSDK.xcframework` and add it to your project dependencies.

---

## Initialization

Before using the SDK, configure it with a `TrackConfig` instance. This should be done in the app’s startup code, typically in `AppDelegate` or the SwiftUI `@main` struct.

### Example:
```swift
import JentisSDK

@main
struct MyApp: App {
    init() {
        let config = TrackConfig(
            trackDomain: "tracking.yourdomain.com",
            container: "your-container",
            environment: .stage, // live or stage
            version: "1",
            debugCode: "optional-debug-code",
            authorizationToken: "your-authorization-token",
            customProtocol: "https" // Optional custom protocol
        )
        JentisService.configure(with: config)
    }
}
```

---

## Usage

### Setting User Consents
Set user consents per vendor (the key is the vendor ID configured in your JENTIS container). `updateConsents` stores the consents and sends them to JENTIS; it throws if sending fails (the consents are stored either way):
```swift
do {
    try await TrackingService.shared.updateConsents([
        "googleanalytics": .allow,
        "facebook": .deny
    ])
    print("Consents updated")
} catch {
    print("Failed to send consents: \(error)")
}
```

Read the consents that were last set (empty if none were set yet):
```swift
let consents = try TrackingService.shared.consents   // [String: ConsentStatus]
```

> `setConsents(_:)`, which returns a `Result<Bool, Error>`, is deprecated. It still works and calls `updateConsents(_:)`.

### User and Session Identifiers
Read or set the User-ID and Session-ID:
```swift
let tracking = try TrackingService.shared

let userID = tracking.userID          // generated and stored on first access
tracking.userID = "crm-customer-42"   // use your own ID; kept across app launches

let sessionID = tracking.sessionID    // starts a session if none is active
tracking.sessionID = "my-session-id"
```

If the IDs are already known at startup, pass them to `configure` instead. Both are optional; omit either one to let the SDK load or generate it:
```swift
JentisService.configure(with: config, userID: "crm-customer-42", sessionID: "restored-session")
```

- After an ID is created or changed, the next request reports it with action `new`; later requests report `update`.
- Setting an empty value is ignored (an error is logged).
- A custom User-ID is used as-is; it does not have to follow the SDK's generated format.

> `SessionManager.getCurrentSessionID()` and `SessionManager.setCurrentSessionID(_:)` are deprecated; use `TrackingService.shared.sessionID`.

### How Sessions Work
- A session starts with the first event (or `sessionID` read) after the app starts.
- It stays alive as long as the app is in the foreground, no matter how long there are no events.
- While the app is in the background, the session ends after `sessionTimeoutInSeconds` (default 1800 = 30 minutes). Coming back earlier continues the same session.
- When the app is terminated, the session ends. Every app launch starts a new session.

The SDK observes the app lifecycle automatically; you don't need to call `SessionManager.startObservingAppLifecycle()` (deprecated).

### Advertising ID
The SDK can send the device advertising ID (IDFA) as the standard property `app_device_ad_id`. Collection is off by default and the setting is kept across app launches:
```swift
try TrackingService.shared.isAdIDCollectionEnabled = true
```

`app_device_ad_id` is only sent when **all** of these are true (checked on every event):
- `isAdIDCollectionEnabled` is `true`,
- the user authorized tracking via App Tracking Transparency (`ATTrackingManager.trackingAuthorizationStatus == .authorized`),
- the system returns a non-zero identifier.

Otherwise the property is left out of the payload.

The SDK never shows the ATT prompt. Your app is responsible for obtaining the user's consent and ATT authorization (`ATTrackingManager.requestTrackingAuthorization`, with `NSUserTrackingUsageDescription` in your `Info.plist`). If you enable this, declare tracking and the Device ID data type in your App Store privacy label.

The SDK ships a privacy manifest (`PrivacyInfo.xcprivacy`) declaring tracking, the collected data types and its use of `UserDefaults`.

### Tracking Custom Events
Track custom events using `push`:
```swift
try TrackingService.shared.push([
    "track": "pageview",
    "title": "Home Page",
    "url": "https://example.com"
])
```

`"track"` names the command and `"type"` its type. Both are optional.

#### Property Values
`push` and `addToCart` take `[String: JentisPropertyValue]`. Pass native values: `String`, `Bool`, `Int`, `Double`, `Float`, or arrays and sets of them. Numbers and booleans are sent as JSON numbers and booleans, not as strings.
```swift
try TrackingService.shared.push([
    "track": "product",
    "id": "12345",
    "quantity": 2,
    "price": 49.99,
    "on_sale": true,
    "sizes": ["S", "M"]
])
```

If you build the properties in a variable, type it as `[String: JentisPropertyValue]`. Passing `[String: Any]` still works but is deprecated: values of unsupported types (for example `Date`) are left out and a warning is logged.

### Submitting Data
Submit all stored events to the server:
```swift
try await TrackingService.shared.submit()
```

### Add to Cart
Push an "Add to Cart" action and submit the data. The SDK adds the `product_` prefix, so `id` is sent as `product_id`:
```swift
try await TrackingService.shared.addToCart([
    "id": "12345",
    "quantity": 2,
    "price": 49.99
])
```

### Configuring Log Level
Configure the log level for the SDK to control the verbosity of logs:
```swift
JentisService.setLogLevel(.debug)
```

Available log levels:
- `.debug`: Detailed information for debugging.
- `.info`: Informational messages.
- `.warning`: Warnings about potential issues.
- `.error`: Errors that occurred during execution.
- `.critical`: Critical errors.
- `.none`: Disables all logging.

---

## TrackConfig Details
The `TrackConfig` class manages the configuration of the SDK. Below are its properties:

| Property              | Type            | Description                          | Default     |
|-----------------------|-----------------|--------------------------------------|-------------|
| `trackDomain`         | `String`        | The destination domain for requests | Required    |
| `container`           | `String`        | Container value from JENTIS DCP     | Required    |
| `environment`         | `.live/.stage`  | Tracking environment                | `.stage`    |
| `version`                | `String?`       | Optional version for debug          | `nil`       |
| `debugCode`              | `String?`       | Optional debug code                 | `nil`       |
| `sessionTimeoutInSeconds`| `TimeInterval?` | Max time in background before a new session starts | `nil` (1800) |
| `authorizationToken`     | `String`        | Token for authorization             | `""`        |
| `customProtocol`         | `String?`       | Custom protocol (e.g., `http`)      | `"https"`   |
| `enableOfflineTracking`  | `Bool`          | Enable offline event caching        | `false`     |
| `offlineTrackingTimeout` | `TimeInterval`  | Max cache age in seconds            | `3600`      |

---

### Offline Mode

The SDK supports offline tracking, allowing events to be cached locally and sent to the server once network connectivity is restored.

#### Configuration

To enable offline tracking, use the `enableOfflineTracking` property in the `TrackConfig`. Additionally, you can specify the maximum duration (in seconds) for which events should remain cached using the `offlineTrackingTimeout` property.

#### Example

```swift
let config = TrackConfig(
    trackDomain: "tracking.yourdomain.com",
    container: "your-container",
    environment: .live,
    enableOfflineTracking: true, // Enable offline tracking
    offlineTrackingTimeout: 7200 // Set timeout to 2 hours (in seconds)
)
JentisService.configure(with: config)
```

#### Properties

- `enableOfflineTracking`: Set this to `true` to enable offline event caching. When enabled, events will be stored locally if the network is unavailable.
- `offlineTrackingTimeout`: Specify the maximum time (in seconds) for events to remain in the local cache. Events older than this duration will be discarded.

#### Behavior

1. Events are stored locally if there is no network connection.
2. Stored events are automatically sent to the server when the network is restored.
3. Cached events exceeding the specified timeout will be discarded.

This configuration helps maintain reliable tracking even in scenarios with intermittent connectivity.


## License
This SDK is licensed under the MIT License.