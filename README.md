# Code-Style Text Animation in Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE.md"><img src="https://img.shields.io/github/license/ardakazanci/DrawingAnimationTextAnimation?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A `println("Hello World!")` line whose text slides to another language every three seconds.

<img src="docs/preview.webp" width="400" alt="println line whose greeting changes language">

## How it works

- `AnimatedContent` slides the old text out and the new one in, with a fade.
- `slideInVertically` and `slideOutVertically` are combined with `togetherWith`.
- Only the greeting changes, so the code around it stays still.

## Use it

The Gradle wrapper and version catalog aren't in this repository, so it doesn't build as cloned. Copy the composables from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/drawinganimationtext2/MainActivity.kt) into a Compose project instead.

## License

[MIT](LICENSE.md)
