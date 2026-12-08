# Codemagic build 13: ExpoModulesJSI / Xcode 27

Build 13 used commit `1e4515a` and Xcode 27.2 (27B52). The native background-mode
check passed, but archive failed. The raw `RoadReadyIT.log` contains:

- Line 42949: `error: the following command failed with exit code 0 but produced no further output`.
- Line 42950: `SwiftCompile normal arm64` in `ExpoModulesJSI`.
- Line 43017: ExpoModulesJSI reports that the xcframework was built successfully.

This matches the SDK 57 nested `xcodebuild -quiet` false-positive described in
[Expo issue #50311](https://github.com/expo/expo/issues/50311). Removing that flag
was confirmed there on SDK 57 / React Native 0.86. Expo also addressed this class
of false errors in [PR #51451](https://github.com/expo/expo/pull/51451) for newer
packages; upgrading the entire SDK is outside this fix.

After `npm ci`, Codemagic runs `scripts/patch-expo-jsi-xcode27.py`. It removes
only the nested `-quiet` argument from the locked `expo-modules-jsi@57.0.3` script.
It does not ignore exit codes, suppress errors, or change native application code.
The patch is idempotent, and fails clearly if the package version or expected
script structure changes. Re-evaluate it when upgrading ExpoModulesJSI.

The correction is tested against a copy of the installed package script; local
shared `node_modules` are not modified. A successful native archive and IPA check
must still be confirmed by the next Codemagic build.

Local validation passed: only the expected line is removed from the installed
package script, a second run makes no changes, and the resulting script passes
`bash -n`. Changed package versions, unexpected or duplicated commands, missing
scripts, and corrupt package metadata all fail without writing. Codemagic YAML
parses and applies the workaround after dependency installation and before prebuild.
