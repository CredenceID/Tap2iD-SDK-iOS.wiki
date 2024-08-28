# Tap2iD SDK for iOS

## CoreTap2iDVerifySDK

The `CoreTap2iDVerifySDK` protocol defines the core functionalities of the Tap2iD Verify SDK. This section provides an overview of the key methods and configuration options.

### Methods

- **`func initSdk(config: CoreSdkConfig, initResult: @escaping(String) -> Void)`**

  Initializes the SDK with the provided configuration.

- **`func verifyMdoc(engagementConfig: EngagementConfig, delegate: Tap2iDVerifySDKDelegate?) -> Error?`**

  Verifies the mobile driver's license (mDL) using the specified engagement configuration.

## CoreSdkConfig

The `CoreSdkConfig` represents the configuration settings for the Core SDK.

- **Properties**:
  - `apiKey: String` - Your API key for accessing the SDK.
  - `enableLogging: Bool` - A flag to enable or disable logging.

## EngagementConfig

The `EngagementConfig` defines the methods for mDL verification.

- **Cases**:
  - `nfc` - Engagement via NFC.
  - `qrCode(String)` - Engagement via a QR code.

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


## Example Usage

Here is an example of how to use the Tap2iD Verify SDK:

```swift
class TestSDK {
    
    func initSDK() throws {
        let sdkConfig = CoreSdkConfig(apiKey: "000000001067")
        Tap2iDVerifySDK.shared.initSdk(config: sdkConfig) { error in
            if let error = error {
                print(error)
                return
            }
        }
    }

    func startQrEngagement(capturedQr: String) {
        let error = Tap2iDVerifySDK.shared.verifyMdoc(engagementConfig: .qrCode(capturedQr), delegate: self)
        if let error = error {
            print(error)
        }
    }
}

extension TestSDK: Tap2iDVerifySDKDelegate {
    
    func onVerificationStageStarted(stage: VerificationStage) {
        print(stage)
    }
    
    func onVerificationStageError(stage: VerificationStage, error: Error) {
        print(stage, error)
    }
    
    func onVerificationStageCompleted(stage: VerificationStage) {
        print(stage)
    }
    
    func onVerificationCompleted(result: MdlAttributes, validationResult: ValidationResult) {
        print(result, validationResult)
    }
}

```
