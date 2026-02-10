# Tap2iD SDK for iOS

## Table of Contents

- [Tap2iD SDK for iOS](#tap2id-sdk-for-ios)
- [CoreTap2iDVerifySDK](#coretap2idverifysdk)
- [Methods](#methods)
  - [initSdk](#initsdk)
  - [verifyMdoc](#verifymdoc)
  - [stopMonitoring](#stopmonitoring)
- [CoreSdkConfig](#coresdkconfig)
- [EngagementConfig](#engagementconfig)
- [Tap2iDVerifySDKDelegate](#tap2idverifysdkdelegate)
- [NfcExternalReaderDelegate](#nfcexternalreaderdelegate)
- [VerificationStage](#verificationstage)
- [Verification Result Model](#verification-result-model)
- [Security & Trust Models](#security--trust-models)
- [Enums](#enums)
- [JSON Export](#json-export)
- [Example Usage](#example-usage)

---

## CoreTap2iDVerifySDK

The CoreTap2iDVerifySDK protocol defines the core functionalities of the Tap2iD Verify SDK.

---

## Methods

### initSdk

```swift
func initSdk(
    config: CoreSdkConfig,
    initResult: @escaping (String?, String?, String?) -> Void
)
```

Initializes the SDK with the provided configuration.

**Parameters**
- `config` – Core SDK configuration  
- `initResult` – Callback returning status, message, and optional additional information  

---

### verifyMdoc

```swift
func verifyMdoc(
    engagementConfig: EngagementConfig,
    delegate: Tap2iDVerifySDKDelegate?,
    readerDelegate: NfcExternalReaderDelegate?
) -> Error?
```

Starts verification of a mobile document (mDL / mDoc).

**Parameters**
- `engagementConfig` – Engagement method (NFC, QR, PDF417, External NFC Reader)  
- `delegate` – Verification lifecycle delegate  
- `readerDelegate` – External NFC reader delegate (optional)  

---

### stopMonitoring

```swift
func stopMonitoring()
```

Stops monitoring for NFC tags or external NFC readers.

---

## CoreSdkConfig

```swift
public struct CoreSdkConfig {
    public var apiKey: String
}
```

**Properties**
- `apiKey` – API key  

---

## EngagementConfig

```swift
public enum EngagementConfig {
    case nfc
    case qrCode(String)
    case pdf417(String)
    case nfcExternalReader
}
```

---

## Tap2iDVerifySDKDelegate

```swift
func onVerificationStageStarted(stage: VerificationStage)
func onVerificationStageError(stage: VerificationStage?, error: CoreCredenceErrorStruct?)
func onVerificationStageCompleted(stage: VerificationStage)
func onVerificationCompleted(verificationResult: VerificationResult?)
```

---

## NfcExternalReaderDelegate

The `NfcExternalReaderDelegate` protocol defines delegate methods for handling NFC external reader and smart card events.

```swift
public protocol NfcExternalReaderDelegate: AnyObject {

    func didDetectReaders()

    func didDisconnectFromReader()

    func didDetectSmartCard()

    func didDisconnectFromSmartCard()
}
```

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

public struct AuthenticationDetails {
    public let security: SecurityDetails
    public let msoValidity: MsoValidityDetails
    public let trust: TrustDetails
    public let errors: [String]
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

## Enums

```swift
public enum VerificationStatus {
    case success
    case partialSuccess
    case failure
}

public enum MsoStatus {
    case valid
    case notYetValid
    case expired
    case unknown
}

public enum TrustResult {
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
```

---
