# Tap2iD SDK for iOS

API reference for `Tap2iDVerifierSDK` **2.3.0**.

## Table of Contents

- [Tap2iDVerifySDK](#tap2idverifysdk)
- [Methods](#methods)
  - [initSdk](#initsdk)
  - [verifyMdoc](#verifymdoc)
  - [verifyPdf417](#verifypdf417)
  - [verifyMdocWithEntitlement](#verifymdocwithentitlement)
  - [isProximityReaderSupported](#isproximityreadersupported)
  - [refreshConfiguration](#refreshconfiguration)
  - [stopMonitoring](#stopmonitoring)
  - [getSdkVersion](#getsdkversion)
  - [getDeviceIdentifier](#getdeviceidentifier)
- [CoreSdkConfig](#coresdkconfig)
- [LicenseKeyVerificationResult](#licensekeyverificationresult)
- [EngagementConfig](#engagementconfig)
- [Tap2iDVerifySDKDelegate](#tap2idverifysdkdelegate)
- [NfcExternalReaderDelegate](#nfcexternalreaderdelegate)
- [CoreCredenceErrorStruct](#corecredenceerrorstruct)
- [VerificationStage](#verificationstage)
- [Verification Result Model](#verification-result-model)
- [Security & Trust Models](#security--trust-models)
- [PDF417 Models](#pdf417-models)
- [Tap to Present ID Models](#tap-to-present-id-models)
- [Configuration Refresh Models](#configuration-refresh-models)
- [Enums](#enums)
- [JSON Export](#json-export)

---

## Tap2iDVerifySDK

All SDK functionality is reached through a single shared instance.

```swift
import Tap2iDVerifierSDK

Tap2iDVerifySDK.shared
```

`Tap2iDVerifySDK` is a singleton — there is no public initialiser.

---

## Methods

### initSdk

```swift
public func initSdk(
    config: CoreSdkConfig,
    initResult: @escaping (LicenseKeyVerificationResult) -> Void
)
```

Verifies the license key and fetches the reader profile. Call this once, before any
verification.

**Parameters**
- `config` – SDK configuration carrying the API key
- `initResult` – Receives a ``LicenseKeyVerificationResult``

```swift
let config = CoreSdkConfig(apiKey: "<your-api-key>")
Tap2iDVerifySDK.shared.initSdk(config: config) { result in
    if result.isValid {
        // ready
    } else {
        print(result.error?.localizedDescription ?? "license invalid")
    }
}
```

---

### verifyMdoc

```swift
public func verifyMdoc(
    engagementConfig: EngagementConfig,
    delegate: Tap2iDVerifySDKDelegate?,
    readerDelegate: NfcExternalReaderDelegate? = nil
) -> Error?
```

Starts verification of a mobile document (mDL / mDoc). Progress and results arrive on
the delegate; the return value is non-`nil` only when verification could not be *started*.

**Parameters**
- `engagementConfig` – engagement method (see ``EngagementConfig``)
- `delegate` – receives stage callbacks and the final result
- `readerDelegate` – required only for `.nfcExternalReader`

---

### verifyPdf417

```swift
public func verifyPdf417(
    request: Pdf417VerificationRequest
) async throws -> Pdf417VerificationResult
```

Verifies a PDF417 barcode from the back of a driver's licence using the on-device
classifier and jurisdiction cryptography.

This is the **only** PDF417 entry point. Unlike `verifyMdoc`, it is `async`, returns its
result directly, and emits **no** ``VerificationStage`` callbacks.

**Throws** ``Pdf417ImplError``

```swift
do {
    let request = Pdf417VerificationRequest(pdf417Value: scannedBarcode)
    let result  = try await Tap2iDVerifySDK.shared.verifyPdf417(request: request)
    print(result.verdict.rawValue, result.confidenceLevel)
} catch {
    print(error.localizedDescription)
}
```

---

### verifyMdocWithEntitlement

```swift
public func verifyMdocWithEntitlement(
    request: ProximityReaderRequest,
    delegate: ProximityReaderDelegate
) -> ProximityReaderError?
```

*New in 2.3.0.* Runs an Apple Tap to Present ID request. `.display` shows the requested
elements to the verifier through iOS and returns only the outcome. `.data` reads the
attributes in your verification profile and verifies them like `verifyMdoc`, with no
fallback to another engagement.

Progress, the result and errors go to the delegate. The return value is
`.sdkNotInitialized` when `initSdk` has not completed, otherwise `nil`.

Requires Apple's Tap to Present ID entitlements — see the
[Integration Guide](https://github.com/CredenceID/Tap2iD-SDK-iOS/wiki/Guide-to-Integrate-Tap2iD-iOS-SDK#tap-to-present-id).

```swift
let error = Tap2iDVerifySDK.shared.verifyMdocWithEntitlement(request: .data, delegate: self)
```

---

### isProximityReaderSupported

```swift
public func isProximityReaderSupported() -> Bool
```

*New in 2.3.0.* Whether this device can run Tap to Present ID requests. The host app does
not need to import `ProximityReader`.

---

### refreshConfiguration

```swift
public func refreshConfiguration(
    completion: @escaping (ConfigurationRefreshResult) -> Void
)
```

Re-fetches the reader profile and device trust-management settings while the SDK is
running — for example on a profile-update push, or when the app returns to the
foreground. The refreshed profile applies to the next transaction; a verification
already in flight is unaffected.

> The completion is **not** guaranteed to be called on the main thread.

---

### stopMonitoring

```swift
public func stopMonitoring()
```

Stops monitoring for engagement or active scanning.

---

### getSdkVersion

```swift
public func getSdkVersion() -> String
```

Returns a version string for the linked SDK.

---

### getDeviceIdentifier

```swift
public func getDeviceIdentifier() -> String?
```

Returns the decrypted device identifier, used when provisioning a reader profile.

---

## CoreSdkConfig

```swift
public struct CoreSdkConfig {
    public var apiKey: String
    public init(apiKey: String)
}
```

---

## LicenseKeyVerificationResult

```swift
public struct LicenseKeyVerificationResult {
    public let isValid: Bool
    public let expiryDate: Int64?      // epoch milliseconds
    public let profileName: String?
    public let error: Error?
}
```

---

## EngagementConfig

```swift
public enum EngagementConfig {
    case nfc                // NFC engagement
    case qrCode(String)     // QR code engagement
    case nfcExternalReader  // external NFC reader over cable
}
```

> **Changed in 2.0.1** — the `pdf417(String)` case has been removed. PDF417 barcodes are
> verified with [`verifyPdf417`](#verifypdf417), which runs the classifier and the
> jurisdiction signature checks. The removed case performed neither.

---

## Tap2iDVerifySDKDelegate

```swift
public protocol Tap2iDVerifySDKDelegate: AnyObject {
    func onVerificationStageStarted(stage: VerificationStage)
    func onVerificationStageError(stage: VerificationStage?, error: CoreCredenceErrorStruct?)
    func onVerificationStageCompleted(stage: VerificationStage)
    func onVerificationCompleted(verificationResult: VerificationResult?)
}
```

---

## NfcExternalReaderDelegate

```swift
public protocol NfcExternalReaderDelegate: AnyObject {
    func didDetectReaders()
    func didDisconnectFromReader()
    func didDetectSmartCard()
    func didDisconnectFromSmartCard()
}
```

---

## CoreCredenceErrorStruct

```swift
public struct CoreCredenceErrorStruct: Error {
    public var componentCode: Int
    public var combinedCode: Int     // the code listed in the errors guide
    public var errorMessage: String
}
```

Delivered by `onVerificationStageError` and `onProximityReaderError`. See the
[Guide for Credential Verification Errors](https://github.com/CredenceID/Tap2iD-SDK-iOS/wiki/Guide-for-Credential-Verification-Errors).

---

## VerificationStage

```swift
public enum VerificationStage {
    case NFC_ENGAGEMENT
    case QR_ENGAGEMENT
    case PDF417
    case CONNECTION
    case SEND_MDOC_REQUEST
    case READ_MDOC_RESPONSE
    case PARSE_MDOC_RESPONSE
    case VALIDATE_MDOC_RESPONSE
}
```

> `PDF417` is never emitted from 2.0.1 — `verifyPdf417` returns its result directly rather
> than reporting stages.

---

## Verification Result Model

```swift
public struct VerificationResult {
    public let documents: [VerifiedDocument]
    public let status: VerificationStatus
}

public struct VerifiedDocument {
    public let docType: String
    public let nameSpaces: [VerifiedNamespace]
    public let authentication: AuthenticationDetails
}

public struct VerifiedNamespace {
    public let name: String
    public let attributes: [String: Any?]
    public let requestedAttributeStatus: [String: Bool]
}

// Values in `attributes` are the element as the wallet encoded it. Date elements are
// String from 2.2.0 ("1971-09-01", or "2020-05-04T10:30:00Z" for a tdate), not Date.

public struct AuthenticationDetails {
    public let security: SecurityDetails
    public let msoValidity: MsoValidityDetails
    public let trust: TrustDetails
    public let errors: [String]

    // Derived from the three checks above.
    public var authenticationStatus: VerificationAuthenticationStatus { get }
}
```

---

## Security & Trust Models

```swift
public struct SecurityDetails {
    public let isIssuerSignedValid: Bool
    public let isDeviceSignedValid: Bool
    public let areDigestsValid: Bool
}

public struct MsoValidityDetails {
    public let status: MsoStatus
    public let signedTimestamp: Int64?
    public let validFromTimestamp: Int64?
    public let validUntilTimestamp: Int64?
}

public struct TrustDetails {
    public let isIssuerTrusted: Bool
    public let chainStatus: TrustResult
    public let issuerDistinguishedName: String?
}
```

---

## PDF417 Models

```swift
public struct Pdf417VerificationRequest {
    public let pdf417Value: String
    public init(pdf417Value: String)
}

public struct Pdf417VerificationResult {
    public let verdict: PDF417Verdict
    public let nativeVerdict: String        // raw classifier token
    public let confidenceLevel: Int
    public let stateCode: String?           // e.g. "CA"
    public let fields: [String: Any?]       // ISO 18013-5 attribute names
    public let errors: [PDF417ValidationError]
    public let cryptoVerification: CryptoVerification

    public func toJsonString() -> String?
}

public enum PDF417Verdict: String {
    case authentic
    case likelyAuthentic
    case likelyFraudulent
    case error
}

public struct CryptoVerification {
    public let authority: String   // e.g. "CA_DMV"
    public let checked: Bool
    public let verified: Bool
    public let detail: String

    public static let none: CryptoVerification
}

public struct PDF417ValidationError {
    public let code: Int
    public let message: String
}

public enum Pdf417ImplError: Error {
    case sdkNotInitialized
    case classificationFailed
    case noProfileDefined
}
```

`Pdf417ImplError` conforms to `LocalizedError`, so `errorDescription`, `failureReason`
and `recoverySuggestion` carry user-readable text.

**Reading the crypto outcome.** `cryptoVerification.checked` says whether a jurisdiction
signature check was attempted; `verified` says whether it passed. Both `false` means the
barcode carried no verifiable signature — not that it failed.

---

## Tap to Present ID Models

*New in 2.3.0.*

```swift
public enum ProximityReaderRequest {
    case display(document: ProximityDocumentType, elements: [ProximityDisplayElement])
    case data   // elements come from the verification profile
}

public enum ProximityDocumentType: Equatable {
    case driversLicense
    case nationalIDCard(region: Locale.Region)   // iOS 18 and later
    case photoID                                 // iOS 26 and later
}

// Apple allows only these elements in a display request.
public enum ProximityDisplayElement: Hashable {
    case givenName
    case familyName
    case age
    case ageAtLeast(Int)
}

public enum ProximityDisplayOutcome {
    case approved
    case rejected
    case dismissed
}

public enum ProximityReaderStage {
    case PREPARE_READER
    case REQUEST_DOCUMENT
    case VALIDATE_RESPONSE    // data requests only
}

public enum ProximityReaderError: Error, Equatable {
    case sdkNotInitialized
}

// All callbacks are delivered on the main thread.
public protocol ProximityReaderDelegate: AnyObject {
    func onProximityReaderStageStarted(stage: ProximityReaderStage)
    func onProximityReaderStageCompleted(stage: ProximityReaderStage)
    func onProximityReaderError(stage: ProximityReaderStage?, error: CoreCredenceErrorStruct)
    func onDisplayRequestCompleted(outcome: ProximityDisplayOutcome)       // display requests
    func onVerificationCompleted(verificationResult: VerificationResult)   // data requests
}
```

A data request delivers the same `VerificationResult` as `verifyMdoc`.

---

## Configuration Refresh Models

```swift
public struct ConfigurationRefreshResult {
    public let profileName: String?
    public let error: Error?
    public var isRefreshed: Bool { get }   // true when error == nil
}

public enum ConfigurationRefreshError: Error {
    case sdkNotInitialized
}
```

---

## Enums

```swift
public enum VerificationStatus: String {
    case success
    case partialSuccess
    case failure
}

public enum VerificationAuthenticationStatus {
    case success
    case warning
    case failure
}

public enum MsoStatus: String {
    case valid
    case notYetValid
    case expired
    case unknown
}

public enum TrustResult: String {
    case verified
    case untrustedRoot
    case unchecked
}
```

---

## JSON Export

```swift
extension VerificationResult {
    public func toJsonString() -> String?
}

extension Pdf417VerificationResult {
    public func toJsonString() -> String?
}
```

---
