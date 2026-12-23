# Task Log

## Current Status

Published `v1.0.22+25` as the latest Android release for controlled updater
testing at the operator's request.

## Completed Work

- Created a separate public Android release channel.
- Uploaded signed `tkt-parcel-prod.apk` (89,953,331 bytes), verified GitHub
  asset SHA-256 against the local APK, and verified the public latest API.

## Known Issues

- Real-device in-place upgrade and installer flow need verification.

## Next Tasks

- Verify the in-app download and installation from 1.0.21+24 on the test phone,
  confirm retained parcels/settings, then approve wider distribution.

## Decisions

- Windows and Android releases stay separate.
- Updates are optional and Android installation requires user confirmation.
