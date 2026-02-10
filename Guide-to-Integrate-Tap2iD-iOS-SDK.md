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
   - Choose **Up to Next Major** and specify `X.X.X` as the earliest version.
4. **Add to Target**:
   - Select **Tap2iD-VerifierSDK-iOS** and add it to your app target.

For troubleshooting, refer to Apple’s *Adding Package Dependencies to Your App* documentation.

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
        result: @escaping (String?, String?, String?) -> Void
    ) {
        let sdkConfig = CoreSdkConfig(apiKey: apiKey)

        Tap2iDVerifySDK.shared.initSdk(config: sdkConfig) { error, message, profile in
            result(error, message, profile)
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

    func startPdfEngagement(
        pdf417: String,
        result: @escaping (Error?) -> Void
    ) {
        let error = Tap2iDVerifySDK.shared.verifyMdoc(
            engagementConfig: .pdf417(pdf417),
            delegate: self
        )

        if let error {
            result(error)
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
