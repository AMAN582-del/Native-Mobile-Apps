Tool review

Android Studio. The emulator and Logcat made testing and debugging quick. Gradle caused most delays: with AGP 9, KSP failed with a "built-in Kotlin" error until I set android.disallowKotlinSourceSets=false, and a stuck emulator process needed its lock files deleted. It is the right tool, but its errors need patience.

Jetpack Compose. Declarative UI suited this app because each screen is a function of its UiState. State hoisting kept composables easy to reason about, and Material 3 gave consistent components. A missing icons library gave unclear errors.

Room (with KSP). Room checks queries at compile time and exposes Flows, so History and Clock update automatically when a shift is saved. The cost was build configuration. I chose it over files because shifts are records that need ordering and lookup by id.

WorkManager. It reliably runs the clock-out reminder even when the app is closed. Periodic work cannot run more often than every 15 minutes, so testing was slow, but exact timing is unnecessary for a reminder.

HttpURLConnection and org.json. I downloaded the tax-rates file with built-in classes instead of Retrofit. This avoided dependencies and was easy to explain, but I wrote the timeouts, parsing and validation by hand. For many endpoints I would use Retrofit.

Git and GitHub. Regular commits recorded progress. I committed the .idea folder by mistake, which taught me to check .gitignore first. Hosting the tax-rates JSON in the repository was convenient.

Claude (AI assistant). Claude gave step-by-step instructions, explained concepts and drafted code, saving a lot of time. It also made mistakes: a wrong Modifier import, a missing icons dependency and steps given out of order (see ai-logs/). I fixed these by reading the compiler messages, so its output needs checking.