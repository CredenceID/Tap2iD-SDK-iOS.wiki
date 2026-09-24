# Tap2iD SDK for iOS

## Overview

The Tap2iD SDK complies with the ISO/IEC 18013-5:2021 standard, facilitating digital representation for mobile-based credentials, including mobile driver's licenses (mDL).

---

## System Requirements

- **Supported iOS Versions**: iOS 17.0 and later  
- **Dependencies**: Xcode 15.0 or later  
- **Hardware Requirements**: iPhone 11 or newer with NFC enabled  

---

## Installation

### Swift Package Manager

To add the Tap2iD SDK to your Xcode project using Swift Package Manager:

1. **Open Xcode**: Launch your project in Xcode.
2. **Add Package Dependency**:
   - Go to `File > Swift Packages > Add Package Dependency`.
   - Enter  
     ```
     https://github.com/CredenceID/Tap2iD-VerifierSDK-iOS.git
     ```
3. **Specify Version**:
   - Choose **Exact Version** and enter `2.2.0`.
   - Pin exactly rather than by range: releases are immutable, so an exact pin makes the
     binary your app builds against reproducible.
4. **Add to Target**:
   - Select **Tap2iD-VerifierSDK-iOS** and add it to your app target.

For troubleshooting, refer to Apple’s *Adding Package Dependencies to Your App* documentation.

### Simulator architecture

From **2.0.1** the simulator slice is **arm64 only**.

| Mac | Device builds | Simulator builds |
|---|---|---|
| Apple Silicon | supported | supported |
| Intel | supported | **not supported** |

On an Intel Mac a simulator build fails to link. Build to a physical device, or use an
Apple Silicon Mac. SDK 2.0.0 and earlier shipped a universal simulator slice, so this is
a change if you are upgrading.

---

## Enabling BLE and NFC Support

### Bluetooth Support

1. **Open `Info.plist`**
2. **Add Bluetooth Usage Description Keys**

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>Your app requires Bluetooth access to connect to nearby devices even in the background.</string>

<key>NSBluetoothPeripheralUsageDescription</key>
<string>Your app needs to advertise and communicate with other Bluetooth devices.</string>

<key>NSBluetoothWhenInUseUsageDescription</key>
<string>Your app requires Bluetooth access to connect to nearby devices while in use.</string>
```

---

# NFC Support

NFC support is detailed separately to ensure clarity and focus on configuration steps.

---

## Enable NFC Capability

1. Open Xcode and select your project  
2. Select your app target  
3. Go to **Signing & Capabilities**  
4. Click **+** and add **Near Field Communication Tag Reading**

---

## Modify `Info.plist`

```xml
<key>NFCReaderUsageDescription</key>
<string>Your app requires NFC access to read mobile identity documents.</string>

<key>com.apple.developer.nfc.readersession.iso7816.select-identifiers</key>
<array>
    <string>D2760000850101</string>
</array>

<key>com.apple.developer.nfc.readersession.felica.systemcodes</key>
<array>
    <string>12FC</string>
</array>
```

---

## Example Usage

```swift
import Tap2iDVerifierSDK

class TestSDK {

    var delegate: Tap2iDVerifySDKDelegate?

    func initSDK(
        apiKey: String,
        result: @escaping (LicenseKeyVerificationResult) -> Void
    ) {
        let sdkConfig = CoreSdkConfig(apiKey: apiKey)

        Tap2iDVerifySDK.shared.initSdk(config: sdkConfig) { licenseResult in
            // isValid, expiryDate, profileName, error
            result(licenseResult)
        }
    }

    func startQrEngagement(
        capturedQr: String,
        result: @escaping (Error?) -> Void
    ) {
        let error = Tap2iDVerifySDK.shared.verifyMdoc(
            engagementConfig: .qrCode(capturedQr),
            delegate: self
        )

        if let error {
            result(error)
        }
    }

    // PDF417 is verified with verifyPdf417, not verifyMdoc — see
    // "Verifying a PDF417 barcode" below.
    func startPdf417Verification(
        barcode: String,
        completion: @escaping (Result<Pdf417VerificationResult, Error>) -> Void
    ) {
        Task {
            do {
                let request = Pdf417VerificationRequest(pdf417Value: barcode)
                let result  = try await Tap2iDVerifySDK.shared.verifyPdf417(request: request)
                await MainActor.run { completion(.success(result)) }
            } catch {
                await MainActor.run { completion(.failure(error)) }
            }
        }
    }

    func startNativeNfcEngagement(
        result: @escaping (Error?) -> Void
    ) {
        let error = Tap2iDVerifySDK.shared.verifyMdoc(
            engagementConfig: .nfc,
            delegate: self
        )

        if let error {
            result(error)
        }
    }

    func startExternalNfcReaderEngagement(
        readerDelegate: NfcExternalReaderDelegate,
        result: @escaping (Error?) -> Void
    ) {
        let error = Tap2iDVerifySDK.shared.verifyMdoc(
            engagementConfig: .nfcExternalReader,
            delegate: self,
            readerDelegate: readerDelegate
        )

        if let error {
            result(error)
        }
    }

    func stopMonitoring() {
        Tap2iDVerifySDK.shared.stopMonitoring()
    }
}
```

---

### Tap2iDVerifySDKDelegate

```swift
extension TestSDK: Tap2iDVerifySDKDelegate {

    func onVerificationStageStarted(stage: VerificationStage) {
        // Handle verification stage start
    }

    func onVerificationStageError(
        stage: VerificationStage?,
        error: CoreCredenceErrorStruct?
    ) {
        // Handle verification error
    }

    func onVerificationStageCompleted(stage: VerificationStage) {
        // Handle verification stage completion
    }

    func onVerificationCompleted(
        verificationResult: VerificationResult?
    ) {
        // Handle final verification result
    }
}
```

---

### NfcExternalReaderDelegate

```swift
extension TestSDK: NfcExternalReaderDelegate {

    func didDetectReaders() {
        // External NFC reader detected
    }

    func didDisconnectFromReader() {
        // External reader disconnected
    }

    func didDetectSmartCard() {
        // Smart card detected
    }

    func didDisconnectFromSmartCard() {
        // Smart card disconnected
    }
}
```

---

## Reading the verification result

`onVerificationCompleted` delivers a ``VerificationResult``. A result carries one entry
per document the holder presented, each with its namespaces and their attributes.

```swift
func onVerificationCompleted(verificationResult: VerificationResult?) {
    guard let result = verificationResult else { return }

    // Overall outcome: success, partialSuccess or failure.
    print("status: \(result.status.rawValue)")

    for document in result.documents {
        print("docType: \(document.docType)")

        // Whether the credential itself stood up: issuer and device signatures,
        // digests, MSO validity and issuer trust, reduced to one verdict.
        switch document.authentication.authenticationStatus {
        case .success: print("authentication: passed")
        case .warning: print("authentication: passed with warnings")
        case .failure: print("authentication: failed")
        }

        for namespace in document.nameSpaces {
            for (element, value) in namespace.attributes {
                // Ask whether the element was actually returned before reading it.
                // An element your profile requested but the holder declined is absent
                // here, and `requestedAttributeStatus` is what tells the two apart.
                guard namespace.requestedAttributeStatus[element] == true else { continue }
                print("\(element): \(value ?? "-")")
            }
        }
    }
}
```

**Date elements are text, not `Date`.** From 2.2.0 a date element — `birth_date`,
`expiry_date`, `issue_date` and the rest — is the string the wallet sent: `"1971-09-01"`
for a full-date, `"2020-05-04T10:30:00Z"` for a tdate. Earlier releases returned a `Date`,
which forced a full-date onto midnight UTC and rendered it as `1971-09-01 00:00:00 +0000`.
If you were casting these with `as? Date`, that cast now yields nil — read them as `String`.

**Check `requestedAttributeStatus` before trusting an attribute.** The holder consents
per element, so a profile that requests ten elements may return six. Reading
`attributes` alone cannot distinguish "not disclosed" from "disclosed as empty".

**Prefer `authenticationStatus` over the individual checks.** `AuthenticationDetails`
also exposes `security`, `msoValidity` and `trust` for when you need to explain *why* a
credential failed, but the derived status is what most integrations should branch on.

For the full shape of these types — `SecurityDetails`, `MsoValidityDetails`,
`TrustDetails` and the enums — see the API documentation.

**Exporting a result.** Both ``VerificationResult`` and ``Pdf417VerificationResult``
provide `toJsonString()`, which is useful for logging or handing a result to a backend.
Note that it renders every value as text, so binary elements such as the portrait do not
survive it intact; read those from `attributes` directly.

---

## Refreshing the reader profile

`initSdk` fetches the reader profile once. When the profile changes in the portal — a
new document type, a different element set — a running app would otherwise keep using
the profile it started with until it is relaunched.

```swift
Tap2iDVerifySDK.shared.refreshConfiguration { result in
    if result.isRefreshed {
        print("profile now: \(result.profileName ?? "-")")
    } else {
        print(result.error?.localizedDescription ?? "refresh failed")
    }
}
```

Call it when your app is told the profile changed — a push notification, or simply when
the app returns to the foreground.

- The refreshed profile applies to the **next** transaction. A verification already in
  flight is unaffected.
- The completion is **not** guaranteed to run on the main thread. Hop to the main queue
  before touching UI.
- It fails with `ConfigurationRefreshError.sdkNotInitialized` if `initSdk` has not
  completed.

---

## Device identifier and SDK version

```swift
// Identifies this device when provisioning a reader profile in the portal.
let deviceId = Tap2iDVerifySDK.shared.getDeviceIdentifier()

// The linked SDK version — worth logging, and worth quoting in a support request.
let version = Tap2iDVerifySDK.shared.getSdkVersion()
```

---

## Verifying a PDF417 barcode

The barcode on the back of a driver's licence is verified with `verifyPdf417`, which runs
the on-device classifier and the jurisdiction signature checks. It is `async` and returns
its result directly — it does **not** emit `VerificationStage` callbacks, so this path is
independent of `Tap2iDVerifySDKDelegate`.

```swift
func verifyBarcode(_ scanned: String) {
    Task {
        do {
            let request = Pdf417VerificationRequest(pdf417Value: scanned)
            let result  = try await Tap2iDVerifySDK.shared.verifyPdf417(request: request)

            await MainActor.run {
                print("verdict:    \(result.verdict.rawValue)")
                print("confidence: \(result.confidenceLevel)")
                print("state:      \(result.stateCode ?? "-")")

                let crypto = result.cryptoVerification
                if crypto.checked {
                    print("signature (\(crypto.authority)): \(crypto.verified ? "valid" : "invalid")")
                } else {
                    print("no verifiable signature on this barcode")
                }
            }
        } catch {
            await MainActor.run { print("failed: \(error.localizedDescription)") }
        }
    }
}
```

**Reading the result**

- `verdict` — `authentic`, `likelyAuthentic`, `likelyFraudulent` or `error`
- `nativeVerdict` — the classifier's own token, unmapped. Use this when passing the
  verdict to another system that expects the classifier's vocabulary; `verdict` is the
  typed form for display.
- `confidenceLevel` — classifier confidence
- `cryptoVerification.checked` — whether a signature check was attempted at all;
  `verified` — whether it passed. Both `false` means the barcode carried no verifiable
  signature, which is not the same as failing one.
- `errors` — per-check validation failures
- `fields` — disclosed attributes, named per ISO 18013-5, filtered by your VwC profile

**Profile requirement.** Your VwC profile must include an `aamva.pdf417` document
request. Without it the SDK throws `Pdf417ImplError.noProfileDefined`.

**Errors.** `verifyPdf417` throws `Pdf417ImplError`:

- `sdkNotInitialized` — `initSdk` has not completed successfully
- `classificationFailed` — the classifier could not read the barcode
- `noProfileDefined` — the profile has no `aamva.pdf417` document request

It conforms to `LocalizedError`, so `errorDescription`, `failureReason` and
`recoverySuggestion` carry text you can show the operator directly rather than
mapping the cases yourself.

> **Removed in 2.0.1** — `EngagementConfig.pdf417(String)` no longer exists. If you are
> upgrading from 2.0.0, replace `verifyMdoc(engagementConfig: .pdf417(value), ...)` with
> `verifyPdf417(request:)`. The result type changes from `VerificationResult` to
> `Pdf417VerificationResult`, and results arrive by return value rather than delegate.
