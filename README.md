# Shift start check in Android

Here is a Android project in Kotlin that handles this case. Makes sure the right worker starts a shift on a shared device.

Worker captures at the tablet, match runs against the roster photo, and the shift starts.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

Feel free to copy any of this into your own project.
