# Product Catalog — Android REST client

**David Sánchez (David Sanara)** · Academic Android prototype / Prototipo académico Android (DAM).

A native Android client that retrieves a product catalog from an external API and renders it with Jetpack Compose.

## Stack and architecture

- Kotlin, Jetpack Compose and Material 3.
- Retrofit, Moshi and Kotlin coroutines.
- ViewModel, repository and remote DTOs.
- Coil for remote images.

```text
UI (ProductScreen)
  → ProductViewModel / UiState
  → ProductRepository
  → ProductApi / Retrofit + Moshi
  → external product endpoint
```

The interface represents loading, success and error states and offers a retry button. Product cards display names, prices and remote images.

## Run locally

Open the repository in a compatible Android Studio installation, configure the Android SDK 36, sync Gradle and run on an API 24+ emulator or device. Internet access is required for the remote catalog.

```sh
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

These are intended build/test commands; the current build has not been independently executed during this documentation review.

## Known limitations

- The external endpoint is a third-party dependency, not an API owned by this project.
- The response model represents paginated data, but page selection is not wired to the network request.
- Existing unit and instrumented tests are Android Studio examples; functional coverage is still needed.
- This is not a production commerce or inventory application.

Future improvements: injectable ViewModel dependencies, cancellation-aware error handling, deterministic mock data, pagination, meaningful automated tests and accessibility review.

[Portfolio / Portfolio profesional](https://david-sanara.web.app/)
