# Architecture

The Android app checks this repository's latest published GitHub Release.
It compares the tag's build number with its installed Android versionCode,
downloads only `tkt-parcel-prod.apk`, verifies the GitHub SHA-256 digest and
asset size, then opens the Android system installer. No CI or build pipeline
is configured in this repository.
