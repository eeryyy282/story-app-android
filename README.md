# Story App Android

Native Android application built with Kotlin, MVVM architecture, and XML ViewBinding for browsing, capturing, and sharing photo stories backed by the [Dicoding Story API](https://story-api.dicoding.dev/v1/).

The app implements offline-cached pagination with Paging 3 and Room `RemoteMediator`, custom CameraX capture with EXIF orientation handling and image compression, optional GPS location tagging, a styled Google Maps story explorer, a Home Screen App Widget, multi-language localization, and automated unit and instrumentation tests.

## Key Features

- **Authentication & Session Persistence (`SplashScreen`, `WelcomeActivity`, `LoginActivity`, `RegisterActivity`):** Supports account registration, email/password login, and logout with Bearer token, user ID, and display name stored in Jetpack DataStore (`UserPreference`). `SplashScreen` routes authenticated users directly to `MainActivity` and unauthenticated users to `WelcomeActivity`.
- **Custom Input Views & Animations (`view/custom/`):** Includes `EditTextEmail` (regex validation and clear button), `EditTextPassword` (minimum 8-character validation and visibility toggle), `EditTextName`, and state-aware custom buttons (`ButtonLogin`, `ButtonRegister`, `ButtonAddStory`). Entry and banner screens use `ObjectAnimator` and `AnimatorSet` property animations, while `StoryAdapter` launches `DetailStoryActivity` with shared element transitions (`ActivityOptionsCompat.makeSceneTransitionAnimation`).
- **Paginated Story Feed & Offline Cache (`HomeFragment`, `StoryRemoteMediator`, `StoryDatabase`):** Streams stories using Paging 3 (`PagingConfig(pageSize = 5)`) backed by Room (`StoryDao`, `RemoteKeysDao`) and `StoryRemoteMediator` so cached stories remain readable offline. Includes a retryable `LoadingStateAdapter` footer and a detail view (`DetailStoryActivity`) that reverse-geocodes story coordinates via `Geocoder` to display the province/region name.
- **CameraX Capture, Gallery Picker & Story Upload (`AddStoryFragment`, `CameraActivity`):** Captures photos in-app via CameraX (`ProcessCameraProvider`, front/back camera switching, orientation listener) or picks images from the device gallery (`ActivityResultContracts.GetContent`). Background executors (`AppExecutors`) normalize EXIF rotation and compress images under 1 MB (`Bitmap.kt`) before uploading multipart requests, with an optional location switch using `FusedLocationProviderClient`.
- **Google Maps Story Explorer (`MapsActivity`):** Loads geotagged stories (`GET stories?location=1`), plots markers with author names and description snippets, and applies a custom JSON map style (`res/raw/map_style_story_app.json`).
- **Home Screen App Widget (`StoryWidget`, `StoryWidgetService`, `StoryWidgetAdapter`):** Provides a scrollable Android App Widget (`RemoteViewsService` + `RemoteViewsFactory`) that fetches stories through `WidgetStoryRepository` and renders story thumbnails with Glide alongside descriptions.
- **Localization & Theme Settings (`ProfileFragment`, `SettingPreference`):** Persists light/dark mode preference in DataStore and applies `AppCompatDelegate` night mode across activities. Bundles localized string resources for English (`values-en`), Indonesian (`values-in`), Japanese (`values-ja`), and Malay (`values-ms`), with a shortcut to Android system locale settings (`Settings.ACTION_LOCALE_SETTINGS`).

## Architecture & Project Structure

The project follows a single-module MVVM architecture under `com.example.storyappjuzairi`, using a manual dependency container (`di/Injection.kt`) and dedicated `ViewModelProvider.Factory` classes to wire repositories, Room, DataStore, and Retrofit services into Activities and Fragments.

```text
.
├── app/
│   ├── build.gradle.kts                          # Android app config, dependencies, Secrets plugin
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml               # Activities, FileProvider, Widget, ${MAPS_API_KEY}
│       │   ├── java/com/example/storyappjuzairi/
│       │   │   ├── data/
│       │   │   │   ├── Result.kt                 # Sealed Loading / Success / Error wrapper
│       │   │   │   ├── database/                 # StoryDatabase, StoryDao, RemoteKeys, StoryRemoteMediator
│       │   │   │   ├── paging/                   # StoryPagingSource
│       │   │   │   ├── pref/                     # UserPreference, SettingPreference (DataStore)
│       │   │   │   ├── repository/               # Story, Detail, AddNewStory, Login, Register, Location, Widget repos
│       │   │   │   ├── response/                 # Gson DTOs and Room Story entity
│       │   │   │   └── retrofit/                 # ApiConfig (OkHttp Bearer interceptor), ApiService
│       │   │   ├── di/
│       │   │   │   └── Injection.kt              # Manual repository & preference provider
│       │   │   ├── utils/                        # AppExecutors, Bitmap compression/EXIF, DateFormatter, IdlingResource, Uri helpers
│       │   │   └── view/
│       │   │       ├── custom/                   # Custom EditText and Button components
│       │   │       ├── splashscreen/             # SplashScreen, SplashViewModel
│       │   │       ├── welcome/                  # WelcomeActivity
│       │   │       ├── login/                    # LoginActivity, LoginViewModel
│       │   │       ├── register/                 # RegisterActivity, RegisterViewModel
│       │   │       ├── maps/                     # MapsActivity, MapsViewModel
│       │   │       ├── widget/                   # StoryWidget, StoryWidgetService, StoryWidgetAdapter
│       │   │       └── main/
│       │   │           ├── MainActivity.kt       # BottomNavigationView host
│       │   │           ├── adapter/              # StoryAdapter (PagingDataAdapter), LoadingStateAdapter
│       │   │           ├── home/                 # HomeFragment, HomeViewModel
│       │   │           ├── add_story/            # AddStoryFragment, AddStoryViewModel
│       │   │           ├── camera/               # CameraActivity, CameraViewModel
│       │   │           ├── detail_story/         # DetailStoryActivity, DetailStoryViewModel
│       │   │           ├── profile/              # ProfileFragment, ProfileViewModel
│       │   │           └── setting/              # SettingViewModel
│       │   └── res/
│       │       ├── raw/map_style_story_app.json  # Custom Google Maps styling
│       │       ├── values-{en,in,ja,ms}/         # Localized strings
│       │       └── xml/story_widget_info.xml     # App Widget provider metadata
│       ├── test/java/com/example/storyappjuzairi/
│       │   ├── DataDummy.kt                      # Dummy ListStoryItem generator
│       │   ├── LiveDataTestUtil.kt               # LiveData.getOrAwaitValue helper
│       │   ├── MainDispatcherRule.kt             # Coroutines UnconfinedTestDispatcher rule
│       │   └── view/main/home/HomeViewModelTest.kt
│       └── androidTest/java/com/example/storyappjuzairi/
│           └── view/
│               ├── login/LoginLogoutUITest.kt
│               └── main/add_story/AddStoryFragmentTest.kt
├── gradle/
│   ├── libs.versions.toml                        # Version catalog
│   └── wrapper/gradle-wrapper.properties         # Gradle 8.6 wrapper
├── local.defaults.properties                     # Safe fallback placeholder for Secrets Gradle Plugin
├── local.properties.example                      # Template for local MAPS_API_KEY setup
└── LICENSE                                       # MIT License
```

## Tech Stack

| Category | Configuration / Libraries |
| --- | --- |
| Android SDK | `minSdk 24`, `targetSdk 34`, `compileSdk 34` |
| Language & Toolchain | Kotlin `1.9.22`, JDK `17` (`jvmTarget = "17"`), Gradle `8.6`, AGP `8.4.1`, KSP `1.9.10-1.0.13`, `kotlin-parcelize` |
| UI & Navigation | XML Layouts, ViewBinding, Material Components `1.12.0`, ConstraintLayout `2.1.4`, AndroidX Navigation `2.7.7`, SwipeRefreshLayout `1.2.0-alpha01`, Glide `4.16.0` (`okhttp3-integration`), ExifInterface `1.3.7` |
| Architecture & Concurrency | MVVM, AndroidX Lifecycle ViewModel & LiveData `2.8.0`, Kotlin Coroutines `1.7.3`, Manual DI (`Injection`) |
| Networking | Retrofit `2.9.0`, Gson Converter `2.9.0`, OkHttp Logging Interceptor `4.11.0` |
| Local Storage & Pagination | Room `2.6.1` (`room-ktx`, KSP `room-compiler`), Room Paging `2.4.0-rc01`, Paging 3 `3.1.0` (`RemoteMediator`), DataStore Preferences `1.1.1` |
| Camera, Maps & Location | CameraX `1.3.3` (`camera-camera2`, `camera-lifecycle`, `camera-view`), Play Services Maps `18.2.0`, Play Services Location `21.3.0`, Secrets Gradle Plugin `2.0.1` |
| Testing | JUnit `4.13.2`, Mockito `4.4.0` (`mockito-core`, `mockito-inline`), Kotlinx Coroutines Test `1.6.1`, Arch Core Testing `2.1.0`, AndroidX Test JUnit `1.1.5`, Espresso `3.4.0` (`core`, `intents`, `idling-resource`), UI Automator `2.2.0` |

## Automated Testing

The repository includes local JVM unit tests and Android instrumentation tests:

- **Unit Tests (`app/src/test/`):**
  - `HomeViewModelTest`: Uses JUnit 4, Mockito, `InstantTaskExecutorRule`, `MainDispatcherRule`, `DataDummy`, `LiveDataTestUtil`, and `AsyncPagingDataDiffer` to verify that `HomeViewModel.story` emits non-null `PagingData` matching expected item counts and first-item contents, and returns zero items when the feed is empty.
- **Instrumentation Tests (`app/src/androidTest/`):**
  - `LoginLogoutUITest`: Uses Espresso with `IdlingRegistry` (`utils/IdlingResource.kt`) to test login success, logout confirmation dialog, and failed login error feedback.
  - `AddStoryFragmentTest`: Uses Espresso, Espresso Intents, and UI Automator (`UiDevice`) to verify navigating to `AddStoryFragment`, launching gallery and camera intents, handling runtime permission dialogs, entering a story description, toggling location, and triggering upload.

### Running Tests

```bash
# Run local JVM unit tests (macOS / Linux)
./gradlew testDebugUnitTest

# Run instrumentation tests on a connected device or emulator (macOS / Linux)
./gradlew connectedDebugAndroidTest
```

```powershell
# Run local JVM unit tests (Windows PowerShell / CMD)
.\gradlew.bat testDebugUnitTest

# Run instrumentation tests on a connected device or emulator (Windows PowerShell / CMD)
.\gradlew.bat connectedDebugAndroidTest
```

## Local Setup & Build Instructions

### Prerequisites

- Android Studio (Jellyfish or newer recommended for AGP `8.4.1`)
- JDK `17`
- Android SDK Platform `34`
- A Google Cloud project with **Maps SDK for Android** enabled and an API key

### Setup Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/eeryyy282/story-app-android.git
   cd story-app-android
   ```

2. Configure your Google Maps API key in `local.properties` at the repository root:

   Android Studio generates `local.properties` automatically with your `sdk.dir` path. Copy the `MAPS_API_KEY` entry from [`local.properties.example`](./local.properties.example) into `local.properties` and replace it with your own key:

   ```properties
   MAPS_API_KEY=your_google_maps_api_key_here
   ```

   The Secrets Gradle Plugin reads `local.properties` first and falls back to [`local.defaults.properties`](./local.defaults.properties) (`MAPS_API_KEY=DEFAULT_API_KEY`) so fresh clones and CI environments compile without failing manifest placeholder substitution. Never commit `local.properties`, and restrict your production key in Google Cloud Console to package name `com.example.storyappjuzairi` and your signing SHA-1 certificate fingerprint.

3. Open the project in Android Studio and sync Gradle, or build a debug APK from the command line:

   ```bash
   # macOS / Linux
   ./gradlew assembleDebug

   # Windows PowerShell / CMD
   .\gradlew.bat assembleDebug
   ```

## License

This project is licensed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.
