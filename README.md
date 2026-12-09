## BlockID

- Overview: https://developer.1kosmos.com/devportal/docs/mobile-sdk/overview 
- Integration Guide: https://developer.1kosmos.com/devportal/docs/mobile-sdk/ios/integration-guide
- API Reference: https://developer.1kosmos.com/devportal/docs/mobile-sdk/ios/api-reference

## Installation

### Swift Package Manager

BlockID can be integrated using Swift Package Manager (SPM).

#### Using Xcode

1. Open your project in Xcode.
2. Go to **File → Add Package Dependencies...**
3. In the search bar, enter the repository URL:
   ```
   https://github.com/1KBlockID/ios-blockidsdk.git
   ```
4. Set the **Dependency Rule** to **Exact Version** and enter `1.40.00` (or the desired version).
5. Click **Add Package**.
6. Select the `BlockID` library and add it to your app target.

#### Using Package.swift

Add the following dependency to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/1KBlockID/ios-blockidsdk.git", exact: "1.40.00")
]
```

Then add `BlockID` to your target's dependencies:

```swift
.target(
    name: "YourApp",
    dependencies: [
        .product(name: "BlockID", package: "ios-blockidsdk")
    ]
)
```

> **Note:** The minimum deployment target is iOS 16.0.

## License

BlockID is available under the MIT license. See the LICENSE file for more info.

## Change Logs
### v1.40.00
- iOS 27 and Xcode 27 compatibilty update

### v1.30.90
- Bug fixes and improvements
- Updated E_SESSION_AUTH event data format

### v1.30.81
- Added support for External TOTP 

### v1.30.80
- Bug fixes and improvements 

### v1.30.70
- Added support for mil environments (fedramp)
- Aligned SSN & Document Store hashing with AdminAPI (SHA-512 salted)

### v1.30.60
- Bug fixes and improvements

### v1.30.51
- Bug fixes and improvements 

### v1.30.50
- Added simulator support
- Improved API error response handling

### v1.30.40
- Updated sdk with swift package manager
- Updated minimum deployment target to 16.0
- Updated logic for trusted sessions sources while authentication and user-onboarding

### v1.30.30
- Bug fixes and improvements
- Updated support for trusted sessions sources

### v1.30.22
- Bug fixes and improvements

### v1.30.20
- Added authentication rejection

### v1.30.10
- Updated supporting libraries
- Added improvement on creating session api
- Updated BIDSessionMetaData access specifier for purpose property
- Updated passkey registration to use username 

### v1.30.00
- Updated compatibility with Xcode 26.0.1

### v1.20.90
- Removed otp seed from shared account object after authentication
- Removed Workstation OTP, SCEP and Windows login related implementation
- Bug fixes and improvements

### v1.20.80
- Updated authentication with UWL 
- SDK now allows to accept uid as store id during id proofing session creation
- Updated support for trusted sessions sources

### v1.20.71
- Updated nonce signature authentication

### v1.20.70
- Bug fixes and improvements 

### v1.20.60
- Fixed OTP remaining time issue, now OTP time will be 1 to 30 sec
- Updated logic of account transfer while restoring
- Added a public function to fetch community configurations

### v1.20.55
- Added support for Passkey registration and verification

### v1.20.54
- Fixed an issue on removing account

### v1.20.53
- Added updateAccounts function to update accounts from the app
  
### v1.20.51
- Added nonce signing during authentication

### v1.20.50
- Send the session ID upon clicking "Done" during document scanning
- Bug fixes

### v1.20.40
- Removed document data migration related codebase
- Updated document scanning process
- Removed FIDO related codebase

### v1.20.30
- Added context while creating 1kWallet session
- Updated minimum deployment target to 15.0
- EXPIRED and ABANDONED statuses added for document session polling
- Added support to re-enroll biometry if updated to iOS device
- Bug fixes and other improvements 

### v1.20.20
- Updated caching for application configuration api
- Bug fixes and other improvements 

### v1.20.10
- Enhanced deep link support

### v1.20.00
- Introduced a new method that enables face liveness and face compare to run in parallel, enhancing the Live ID authentication process.

### v1.10.90
- Added functionality to get removed accounts
- Removed unwanted api calls
- Bug fixes

### v1.10.80
- Added support for Xcode 16

### v1.10.70
- Fixed issue related to document scanning
- Introduced live id identifiers

### v1.10.60
- Fixed issue related to scopes info evaluation by SDK and empty strings in Origin object
- Fixed an issue with Sim binding work flow when QR code is scanned

### v1.10.51
- Added code signed sdk

### v1.10.50
- Added support for Xcode 15.0.1
- Added logging events support from application 
- Fixed issue of LiveID capture button visibility for iPhoneSE generation 2/3 devices

### v1.10.40
- Fixed bug in user authentication server request handling
- Fixed bug of live id shutter button not showing in iPhoneSE device

### v1.10.32
- Removed WalletConnect and related references
- Bug fixes

### v1.10.30
- Updated authenticate user function to record auth factor

### v1.10.21
- Added events for app reset and account removal
- Changed the prototype for resetSDK() for recording the reason

### v1.10.20
- Removed expressions prompts during LiveID scanning
- Added iOS 17 support

### v1.10.10
- Updated tenant registration to derive root tenant if the application supplies client tenant
- Added restoration of wallet and documents through LiveID Selfie

### v1.10.00
- Fixed bug in the LiveID Verification 

### v1.9.90
- The legacy scanners have been substituted with a new web based ID proofing experience
- Fixed a bug in the cache manager

### v.1.9.83
- Fixed error handling for ACR code redemption

### v1.9.80
- Added a new function to issue a scep certificate for non scep users
- Updated IP Address provider to efficiently fetch and cache IP addresses

### v1.9.70
- Resolved a crash issue during drivers license enrolment if the verification configuration is unavailable on server
- Enhanced device details now include device name, make and model for improved reporting capabilities
- Fixed a crash in tenant registration while attempting to restore after first attempt failed

### v1.9.60
- Version update

### v1.9.50
- Fixed an issue of unable to perform password-less login after device is unlinked and invite is resent
- Handled auth requests for linked accounts when tenant has two DNS mappings

### v1.9.40
- Added a new function to fetch user documents which are registered against application DID
- Added a new function to update linked account Device Info and Push ID

### v1.9.31
- Fixed an issue of passing account object as string during authenticate user

### v1.9.30
- Added a new function to consume Verifiable Credentials
- Added a new function to generate Verifiable Presentations which allows for the sharing of VCs with verifiers
- Introduced FIDO2 Pin Management functionality
- Fixed FIDO2 authentication failure caused by multiple registrations of the same security key for a user. Now, one security key can only be registered once for a user, ensuring unique and secure authentication
