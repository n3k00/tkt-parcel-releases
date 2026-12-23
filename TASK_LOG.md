# Task Log

## Current Status

Published `v1.0.23+26` as the latest Android release with fresh-launch update
checks. The earlier `v1.0.22+25` was published for controlled updater testing.
The operator subsequently reported that Automatic Update worked and local
data was retained.

## Completed Work

- Created a separate public Android release channel.
- Uploaded signed `tkt-parcel-prod.apk` (89,953,331 bytes), verified GitHub
  asset SHA-256 against the local APK, and verified the public latest API.
- Published `v1.0.23+26` after 89 Flutter tests and signing checks; verified
  public latest-release metadata and APK SHA-256/size again.

## Known Issues

- Operator-reported update passed; independent ADB version verification is
  pending because the connected device still reports 1.0.21+24.
- Real-device fresh-launch update dialog validation remains pending.

## Next Tasks

- Verify the updated device's installed version and remaining release smoke
  checks before wider distribution.
- Install 1.0.23+26 and test the fresh-launch prompt against a later release.

## Decisions

- Windows and Android releases stay separate.
- Updates are optional and Android installation requires user confirmation.
