# Getting Started

## Requirements

- macOS with Xcode 27 or newer
- Swift 6.4 toolchain
- `xcodegen` for the macOS Hub project

Clone the repository, then run the focused package checks:

```sh
swift test --package-path packages/PlateKit
swift test --package-path packages/AccountabilityKit
swift test --package-path packages/VehicleML
swift test --package-path packages/HubAgents
```

Build the Hub:

```sh
xcodegen --spec apps/macos-hub/project.yml
xcodebuild -project apps/macos-hub/PlateWatchHub.xcodeproj \
  -scheme PlateWatchHub -configuration Debug \
  -destination 'platform=macOS' \
  -derivedDataPath build/hub \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO build
```

Run the resulting `PlateWatchHub.app` locally. Credentials, local evidence, model weights, and evaluation images stay outside the repository. Never commit them.
