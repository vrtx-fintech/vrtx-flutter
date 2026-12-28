# Local Testing

Use the `example` app for validation through the same flow used by real
consumers. `example/pubspec.yaml` depends on the plugin through `path: ../`, so
local runs and CI both build the code in this repository. Don't replace it
with a pub.dev version constraint: CI would then test the published package
instead of the change under review.

## First-time setup

After cloning, copy the credential template:

```bash
cp example/lib/local_config.example.dart example/lib/local_config.dart
```

`example/lib/local_config.dart` is gitignored. The VRTX iOS SDK is pulled
automatically by CocoaPods (`pod install`, run transparently by
`flutter build`) — it is a binary pod published to CocoaPods trunk, declared
as `s.dependency 'VRTX', '<version>'` in `ios/vrtx_flutter.podspec`. No fetch
step is needed.

## After SDK changes

When changing files in `lib/`, `android/`, or `ios/`:

1. Get dependencies in the example app:

   ```bash
   cd example
   flutter pub get
   ```

2. Run the example app on the platform you touched:

   ```bash
   flutter run -d android
   # or
   flutter run -d ios
   ```

   Hot reload is enough for Dart-only changes in `lib/`. Native changes in
   `android/` or `ios/` require a full rebuild — stop the app and re-run
   `flutter run`.

## Bumping the VRTX iOS SDK

Update the pinned version in `ios/vrtx_flutter.podspec`
(`s.dependency 'VRTX', '<version>'`), then refresh the example's pods:

```bash
cd example/ios && pod update VRTX
```

The version must match a release published to CocoaPods trunk
(<https://github.com/vrtx-fintech/vrtx-ios/releases>).

## Releasing

Bump the version in `pubspec.yaml` and `ios/vrtx_flutter.podspec` together and
add a `CHANGELOG.md` section for it. When the bump lands on `main`,
`auto-release.yml` tags it and `release.yml` publishes to pub.dev after
approval.

Before cutting a release, validate that the package can be published:

```bash
flutter pub publish --dry-run
```

## Testing notes

- `flutter pub get` in `example/` is required after any change to the plugin's
  `pubspec.yaml`.
- Rebuild the example app after native changes; hot reload alone is not enough
  for Android or iOS code changes.
- Run `flutter analyze`, `dart format --set-exit-if-changed .` and
  `flutter test` from the repo root before pushing. CI checks `lib/`, analyzes
  the example and runs the tests.
