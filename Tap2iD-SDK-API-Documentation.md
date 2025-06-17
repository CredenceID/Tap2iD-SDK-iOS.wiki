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

```
public struct ValidationResult {
    public let isIssuerSignedAuthenticated: Bool
    public let isDeviceSignedAuthenticated: Bool
    public let issuerInfo: String
    public let isIssuerVerified: Bool
    public let isMsoSigned: Bool
    public let validationErrors: [CoreCredenceErrorStruct]
}
```

- isIssuerSignedAuthenticated – Confirms data integrity using issuer-signed authentication
- isDeviceSignedAuthenticated – Validates mDoc authentication using device-signed data
- issuerInfo – Displays issuer details for transparency 
- isIssuerVerified – Performs a trusted issuer check against known issuing authorities
- isMsoSigned – Verifies mDL certificate validity through MSO signature validation
- validationErrors – Returns detailed validation errors (Certificate Validation, Attribute Validation..etc)

```
public class MdlAttributes {
    public var firstName: String?
    public var lastName: String?
    public var birthDate: String?
    public var issueDate: String?
    public var expiryDate: String?
    public var documentNumber: String?
    public var portrait: String?
    public var sex: String?
    public var eyeColor: String?
    public var residentAddress: String?
    public var issuingCountry: String?
    public var issuingAuthority: String?
    public var unDistinguishingSign: String?
    public var administrativeNumber: String?
    public var height: String?
    public var weight: String?
    public var hairColor: String?
    public var birthPlace: String?
    public var portraitCaptureDate: String?
    public var ageInYears: String?
    public var ageBirthYear: String?
    public var ageOverNN: Bool?
    public var ageOver18: Bool?
    public var ageOver21: Bool?
    public var issuingJurisdiction: String?
    public var nationality: String?
    public var residentCity: String?
    public var residentState: String?
    public var residentPostalCode: String?
    public var residentCountry: String?
    public var biometricTemplateXX: String?
    public var familyNameNationalCharacter: String?
    public var givenNameNationalCharacter: String?
    public var signatureUsualMark: String?
    public var organizationName: String?
    public var drivingPrivileges: [CredDrivingPrivilege]?

}

public struct CredDrivingPrivilege {
    public var codes: [CredDrivingPrivilegeCodes] = []
    public var expiryDate: String?
    public var issueDate: String?
    public var vehicleCategoryCode: String?
}

public struct CredDrivingPrivilegeCodes {
    public var code: String?
    public var sign: String?
    public var value: String?
}
```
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
