# Tap2iD SDK for iOS

## CoreTap2iDVerifySDK

The `CoreTap2iDVerifySDK` protocol defines the core functionalities of the Tap2iD Verify SDK. This section provides an overview of the key methods and configuration options.

### Methods

- **`func initSdk(config: CoreSdkConfig, initResult: @escaping(String) -> Void)`**

  Initializes the SDK with the provided configuration.

- **`func verifyMdoc(engagementConfig: EngagementConfig, delegate: Tap2iDVerifySDKDelegate?, readerDelegate: NfcExternalReaderDelegate? = nil) -> Error?`**

  Verifies the mobile driver's license (mDL) using the specified engagement configuration.

## CoreSdkConfig

The `CoreSdkConfig` represents the configuration settings for the Core SDK.

- **Properties**:
  - `apiKey: String` - Your API key for accessing the SDK.

## EngagementConfig

The `EngagementConfig` defines the methods for mDL verification.

- **Cases**:
  - `nfc` - Engagement via native NFC.
  - `qrCode(String)` - Engagement via a QR code.
  - `nfcExternalReader` - NFC engagement with external NFC reader connected via cable.

## Tap2iDVerifySDKDelegate

The `Tap2iDVerifySDKDelegate` protocol defines delegate methods for handling verification events.

### Methods

- **`func onVerificationStageStarted(stage: VerificationStage)`**

  Called when the verification process starts.

- **`func onVerificationStageError(stage: VerificationStage, error: Error)`**

  Called when an error occurs during the verification process.

- **`func onVerificationStageCompleted(stage: VerificationStage)`**

  Called when a verification stage is completed.

- **`func onVerificationCompleted(result: MdlAttributes, validationResult: ValidationResult)`**

  Called when the verification process is completed with the final result.

## NfcExternalReaderDelegate

The `NfcExternalReaderDelegate` protocol defines methods for handling NFC reader and smart card events.

### Methods

- **`func didDetectReader()`**

  Called when NFC reader (slots) are detected.

- **`func didDisconnectFromReader()`**

  Called when the NFC reader is disconnected.

- **`func didDetectSmartCard()`**

  Called when a valid smart card is detected in a slot.

- **`func didDisconnectFromSmartCard()`**

  Called when the smart card is disconnected.
