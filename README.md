# TKT Parcel Android Releases

Public signed production APK releases for TKT Parcel. Source code lives in
[n3k00/tkt_parcel](https://github.com/n3k00/tkt_parcel). Do not upload dev or
fixture APKs, signing keys, credentials, or database backups here.

## Release Contract

- Publish a non-prerelease GitHub Release with tag `vVERSION+BUILD`, for example
  `v1.0.21+24`. `BUILD` must be the Android `versionCode` and increase for each
  update. The release body is shown as update notes in the app.
- Upload the signed production APK as `tkt-parcel-prod.apk`. The app checks the
  GitHub asset SHA-256 digest and byte size before opening Android's installer.
- Use the same production application ID (`com.theinkhathu.parcel`) and release
  signing certificate as installed versions. Test an in-place update on a real
  device and confirm local parcels/settings remain available.
- Never publish an untested APK. Complete the source repository's
  `RELEASE_CHECKLIST.md` before distribution.

The first APK containing the updater must be installed manually. Later versions
can be discovered from Settings > App Update or the optional check on Home.
Starting with 1.0.23+26, Home checks once per fresh app launch instead of daily.
Android still asks the user to confirm installation.
