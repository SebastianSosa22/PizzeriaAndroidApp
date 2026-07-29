# Fix Unresolved Reference 'viewModel'

The build error `Unresolved reference 'viewModel'` in `MainActivity.kt` occurs because the `lifecycle-viewmodel-compose` dependency is missing and the function is not imported.

## Proposed Changes

### Build Configuration

#### [MODIFY] [libs.versions.toml](file:///Users/sebastiansosa/AndroidStudioProjects/Pizzeria/gradle/libs.versions.toml)
- Add `androidx-lifecycle-viewmodel-compose` to the `[libraries]` section, using the same version as `lifecycleRuntimeKtx`.

#### [MODIFY] [build.gradle.kts (app)](file:///Users/sebastiansosa/AndroidStudioProjects/Pizzeria/app/build.gradle.kts)
- Add `implementation(libs.androidx.lifecycle.viewmodel.compose)` to the `dependencies` block.

### Source Code

#### [MODIFY] [MainActivity.kt](file:///Users/sebastiansosa/AndroidStudioProjects/Pizzeria/app/src/main/java/com/example/pizzeria/MainActivity.kt)
- Import `androidx.lifecycle.viewmodel.compose.viewModel`.

## Verification Plan

### Automated Tests
- Run `./gradlew :app:compileDebugKotlin` to verify that the unresolved reference error is resolved.
