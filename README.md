# EVA AI - Android (Kotlin + Jetpack Compose + Gemini)

## Build (sabse aasan: GitHub Actions)
1. Is folder ko GitHub repo me push karo.
2. Actions tab > "Build APK" > Run workflow.
3. Artifacts se `EvaAI-debug-apk` download karke install karo.

## Build on Termux (best-effort, heavy hai: 4GB+ RAM chahiye)
```
pkg update && pkg install openjdk-17 gradle aapt2 unzip wget git
# Android SDK (aarch64 build-tools wala) ~/android-sdk me rakho, platforms;android-35 aur build-tools;34.0.0 chahiye
echo "sdk.dir=$HOME/android-sdk" > local.properties
# gradle.properties me aapt2 wali line uncomment karo:
#   android.aapt2FromMavenOverride=/data/data/com.termux/files/usr/bin/aapt2
gradle -v        # Gradle 8.9 se 8.x hona chahiye (AGP 8.7.3 ke liye)
gradle assembleDebug --no-daemon
```
APK: `app/build/outputs/apk/debug/app-debug.apk`

## Pehli baar
1. App kholo > Settings > Gemini API: key paste karo > Save > Test.
2. Mic permission do. Phone control ke liye Settings > Accessibility ON karo.
3. Bolo: "open YouTube", "play Arijit Singh", "go back", "scroll down", "set alarm for 7:30 am",
   "remember that mujhe chai pasand hai", "calculate 12*8", ya kuch bhi pucho (Gemini).

## Dependencies kyun
- Compose BOM/UI/Material3: UI. activity-compose: setContent/BackHandler. lifecycle-*: ViewModel + state collect.
- security-crypto: API key encrypted. okhttp: Gemini REST. kotlinx-serialization: JSON. coroutines: async.
(Room/KSP/Navigation jaan-boojh kar nahi - Termux build halka rahe.)
