# BLACKCAM PRO

Starter Android project: Kotlin + Jetpack Compose + CameraX + Camera2Interop.

## Build
1. Open this folder in Android Studio (JDK 17).
2. Let Gradle sync.
3. Connect the Android phone with USB debugging enabled.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Debug APK: app/build/outputs/apk/debug/app-debug.apk

## Important device limitations
- The app currently binds the default rear camera only.
- EV, zoom, tap-to-focus, AE lock, JPEG capture and video recording are implemented.
- ISO manual and white-balance helpers use Camera2Interop and are capability-gated.
- RAW/DNG is not implemented: CameraX ImageCapture's normal output here is JPEG. RAW requires a separate Camera2 capture pipeline and a supported RAW stream.
- Stereo audio is not guaranteed by CameraX's standard recording API; actual channel layout depends on the device audio input/encoder path.
- 4K/60 and 1080p/60 must be selected only after querying Recorder Quality/FrameRate capabilities. This starter uses CameraX's quality selector fallback.
- Preview aspect ratio can be changed by configuring Preview/ImageCapture targetAspectRatio or ResolutionSelector and testing supported stream combinations.

## Inspect Camera2 capabilities
Use Camera2CameraInfo.from(camera.cameraInfo).getCameraCharacteristic(...) for:
- REQUEST_AVAILABLE_CAPABILITIES (RAW)
- SENSOR_INFO_SENSITIVITY_RANGE (ISO)
- CONTROL_AE_COMPENSATION_RANGE (EV)
- CONTROL_AWB_AVAILABLE_MODES (white balance)
- LENS_INFO_MINIMUM_FOCUS_DISTANCE
- SCALER_STREAM_CONFIGURATION_MAP (JPEG/RAW/video output sizes)
- CONTROL_AE_AVAILABLE_TARGET_FPS_RANGES

Check every nullable characteristic and catch camera binding failures. Camera IDs and lens facing do not reliably identify Xiaomi's marketing labels (ultrawide/tele); inspect focal lengths and physical camera metadata where exposed.

## Permissions
CAMERA is required for preview and capture. RECORD_AUDIO is requested for video audio; recording without audio is supported when denied. MediaStore handles saving to DCIM/Camera on modern Android without legacy storage permission.

## Scope
This is a buildable starter, not a claim that every requested advanced mode is exposed by the Xiaomi 17T firmware. Test on the target device and inspect Logcat for CameraX/Camera2 errors.
