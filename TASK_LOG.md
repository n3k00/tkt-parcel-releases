# Task Log

## Current Status

Published `v1.0.24+27` as latest, a version-only release for testing the
fresh-launch update dialog introduced in `v1.0.23+26`. The earlier
`v1.0.22+25` was published for controlled updater testing.
The operator subsequently reported that Automatic Update worked and local
data was retained.

## Completed Work

- Created a separate public Android release channel.
- Uploaded signed `tkt-parcel-prod.apk` (89,953,331 bytes), verified GitHub
  asset SHA-256 against the local APK, and verified the public latest API.
- Published `v1.0.23+26` after 89 Flutter tests and signing checks; verified
  public latest-release metadata and APK SHA-256/size again.
- Published `v1.0.24+27` after 89 passing tests, signature continuity and
  public latest-release APK SHA-256/size verification.

## Known Issues

- Operator-reported update passed; independent ADB version verification is
  pending because the connected device still reports 1.0.21+24.
- Real-device fresh-launch update dialog validation remains pending.

## Next Tasks

- Verify the updated device's installed version and remaining release smoke
  checks before wider distribution.
- Fully close and reopen 1.0.23+26 to test the fresh-launch prompt for
  1.0.24+27. Verify installation and retained data on the device.

## Decisions

- Windows and Android releases stay separate.
- Updates are optional and Android installation requires user confirmation.
