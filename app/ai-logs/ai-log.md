# AI log (Claude)

## Error 1: wrong import in generated code
- AI wrote `import androidx.compose.foundation.layout.Modifier` in MainActivity.kt.
- Result: "Unresolved reference 'Modifier'" build error.
- Fix: the correct import is `androidx.compose.ui.Modifier`.

## Error 2: missing dependency
- AI used `Icons.Default.Home` for the bottom bar but did not tell me to add `material-icons-core` to build.gradle.kts.
- Result: "Unresolved reference 'Icons'" (7 errors).
- Fix: added `implementation("androidx.compose.material:material-icons-core")` and synced Gradle.

## Error 3: build setup incompatible with AGP 9
- AI's Room + KSP setup failed with "Using kotlin.sourceSets DSL ... is not allowed with built-in Kotlin".
- Fix: added `android.disallowKotlinSourceSets=false` to gradle.properties after checking the error text.

## Error 4: steps given out of order
- AI sent the navigation code before the History files existed, causing red errors in MainActivity.
- Fix: created the History files first, then synced Gradle.

## Error 5: outdated build setting name (R8)
- AI told me to search `isMinifyEnabled` in app/build.gradle.kts to check whether R8 was on, and suggested it was probably "not enabled".
- Result: the search found nothing. With AGP 9 the setting is `optimization { enable = true }`, which was already set in my release build type.
- Fix: I pasted the file; the AI re-read it and corrected the security review to say R8 is enabled for release builds.
