# AGENTS.md

## Upgrading Flutter and Dart

When migrating the repository to a new Flutter or Dart version, update every place that pins the version in the same pull request:

- The SDK constraints in the `pubspec.yaml` files.
- The Flutter and Dart versions used in the workflows under `.github/workflows/`.
- `unicoder.yaml`: set the Flutter `version` under `sdks` to the new `major.minor` Flutter version (for example, `"3.50"`) so it matches the version used in CI.
