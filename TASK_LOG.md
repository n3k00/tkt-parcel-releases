# Task Log

## Current Status

Published `v1.0.22+25` as the latest Android release for controlled updater
testing at the operator's request.
The operator subsequently reported that Automatic Update worked and local
data was retained.

## Completed Work

- Created a separate public Android release channel.
- Uploaded signed `tkt-parcel-prod.apk` (89,953,331 bytes), verified GitHub
  asset SHA-256 against the local APK, and verified the public latest API.

## Known Issues

- Operator-reported update passed; independent ADB version verification is
  pending because the connected device still reports 1.0.21+24.

## Next Tasks

- Verify the updated device's installed version and remaining release smoke
  checks before wider distribution.

## Decisions

- Windows and Android releases stay separate.
- Updates are optional and Android installation requires user confirmation.
