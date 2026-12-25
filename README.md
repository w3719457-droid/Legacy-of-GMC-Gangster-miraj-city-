# Gangstar Mirage City Android prototype

This Android app packages the `Game/index.html` prototype from the game bundle in an offline WebView. It is not the original Gangstar game. The APK does not request Accessibility, screen capture, or internet permissions.

The **Build Game APK** workflow builds a debug APK and uploads it as an artifact. To build locally, install JDK 17, Android SDK 34 and Gradle 8.7, then run `gradle :app:assembleDebug`.
