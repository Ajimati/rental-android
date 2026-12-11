# Android: Rental driver check

Matches the driver at handover to the booking photo. This is the Android version, written in Kotlin.

Quick selfie at the desk, one match call, and the keys get released or held.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
