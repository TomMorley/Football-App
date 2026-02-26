# CLAUDE.md — Football App

This file provides AI assistants with an overview of the codebase, conventions, and development workflows for the Football App Flutter project.

---

## Project Overview

**Football App** is a Flutter mobile application that displays football competition data (standings, match results, most wins by team) fetched from the [football-data.org v2 API](https://www.football-data.org/). It targets both Android and iOS.

- **Language**: Dart
- **Framework**: Flutter (>=2.16.1)
- **Architecture**: Clean Architecture + BLoC pattern
- **Version**: 1.0.0+1

---

## Repository Structure

```
Football-App/
├── lib/
│   ├── api/                   # External API integration (Dio HTTP client)
│   │   └── football_data_api_provider.dart
│   ├── blocs/                 # BLoC state management
│   │   └── home_page/
│   │       ├── home_page_bloc.dart
│   │       ├── home_page_event.dart
│   │       └── home_page_state.dart
│   ├── data/                  # Repository/data manager layer
│   │   └── data_manager.dart
│   ├── models/                # Data models with fromJson() constructors
│   │   ├── competition.dart
│   │   ├── competition_most_wins.dart
│   │   ├── data_response.dart
│   │   ├── football_match.dart
│   │   ├── football_team.dart
│   │   └── season.dart
│   ├── ui/                    # Presentation layer
│   │   ├── common/
│   │   │   └── loading_indicator.dart
│   │   └── pages/
│   │       └── home/
│   │           ├── home_page.dart
│   │           └── widgets/
│   │               └── competition_wins_list_item.dart
│   ├── utils/
│   │   ├── constants.dart     # API token, competition IDs
│   │   └── utils.dart
│   └── main.dart              # App entry point
├── test/
│   └── home_page_bloc_tests.dart
├── android/                   # Android native project
├── ios/                       # iOS native project
├── pubspec.yaml               # Dependencies and Flutter config
├── analysis_options.yaml      # Dart lint rules
└── README.md
```

---

## Architecture & Data Flow

The app follows a layered Clean Architecture with BLoC for state management:

```
UI (Widgets/Pages)
    │  dispatches Events
    ▼
BLoC (home_page_bloc.dart)
    │  calls
    ▼
DataManager (data/data_manager.dart)
    │  calls
    ▼
FootballDataApiProvider (api/football_data_api_provider.dart)
    │  HTTP via Dio
    ▼
football-data.org API (v2)
```

**State flow:**
1. UI dispatches `FetchHomePageData` event to `HomePageBloc`
2. BLoC emits `HomePageLoading`
3. BLoC calls `DataManager` to fetch competition and matches data
4. On success: BLoC computes most wins and emits `HomePageData`
5. On failure: BLoC emits `HomePageError`

All API responses are wrapped in `DataResponse<T>` (a generic success/error wrapper defined in `models/data_response.dart`).

---

## Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `flutter_bloc` | ^8.0.1 | BLoC state management |
| `dio` | ^4.0.6 | HTTP client for API calls |
| `equatable` | ^2.0.3 | Value equality in models and states |
| `intl` | ^0.17.0 | Date formatting |
| `mockito` | ^5.2.0 | Mocking in tests |
| `bloc_test` | ^9.0.3 | BLoC-specific test utilities |
| `flutter_lints` | ^1.0.0 | Recommended Dart lint rules |

---

## Development Commands

```bash
# Install dependencies
flutter pub get

# Run the app on a connected device or emulator
flutter run

# Run all tests
flutter test

# Static analysis
flutter analyze

# Build release APK (Android)
flutter build apk

# Build for iOS
flutter build ios

# Clean build artifacts
flutter clean
```

---

## API Configuration

The app uses the [football-data.org v2 API](https://www.football-data.org/).

- **Base URL**: `https://api.football-data.org/v2`
- **Auth header**: `X-Auth-Token`
- **Token location**: `lib/utils/constants.dart` → `Constants.API_TOKEN`

**Configured competition IDs** (in `constants.dart`):
- `ENGLAND_TIER_1_ID = 2021` — Premier League (active)
- `FRANCE_TIER_1_ID = 2015` — Ligue 1 (active)
- Germany, Italy, Spain IDs are present but commented out

> **Security note**: The API token is currently hardcoded. For production use, move it to environment variables or a secrets manager.

**Endpoints used:**
- `GET /competitions/{id}` — Competition details
- `GET /competitions/{id}/matches` — Match list for a competition
- `GET /teams/{id}` — Team details

---

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Files | snake_case | `home_page_bloc.dart` |
| Classes | PascalCase | `HomePageBloc`, `FootballTeam` |
| Methods / variables | camelCase | `getCompetitionMatches()`, `competitionId` |
| Constants | SCREAMING_SNAKE_CASE | `API_TOKEN`, `ENGLAND_TIER_1_ID` |
| Enum values | SCREAMING_SNAKE_CASE | `MatchStatus.FINISHED` |

---

## BLoC Pattern Conventions

- **Events** are defined in `*_event.dart` files; they extend the BLoC's base `Event` class.
- **States** are defined in `*_state.dart` files; they extend the BLoC's base `State` class and use `Equatable` for comparison.
- **BLoC classes** are defined in `*_bloc.dart` and handle event-to-state mapping.
- Use `Emitter<State>` for async state emission (Flutter Bloc 8.x style).
- Standard state lifecycle: `BlankState` → `Loading` → `Data` | `Error`

---

## Model Conventions

- All models have a `factory Model.fromJson(Map<String, dynamic> json)` constructor for parsing API responses.
- Models that need value equality (used in BLoC states or comparisons) extend `Equatable` and override `props`.
- `DataResponse<T>` is used to wrap both success and error outcomes from the data layer, avoiding exception propagation across layer boundaries.

---

## Testing

Tests live in `test/` and mirror the structure of `lib/`.

**Test file**: `test/home_page_bloc_tests.dart`

**Current coverage:**
- Unit test: `getTeamWithMostWins()` — verifies correct identification of the winning team from a list of matches
- BLoC integration test: Verifies `FetchHomePageData` event emits `[HomePageLoading, HomePageData]` on success

**Testing libraries:**
- `bloc_test` — `blocTest<Bloc, State>()` helper for BLoC assertion
- `mockito` — `MockDataManager` for isolating the BLoC from network calls
- `flutter_test` — standard widget/unit test infrastructure

**Run tests:**
```bash
flutter test
```

---

## Code Style & Linting

- Lint rules are defined in `analysis_options.yaml` via `package:flutter_lints/flutter.yaml`.
- Run `flutter analyze` before committing to catch lint violations.
- No custom lint overrides are currently configured — follow the Flutter recommended lint set.

---

## Git Workflow

- The default development branch is `master`.
- Feature branches use the prefix `claude/` for AI-assisted work (e.g., `claude/add-claude-documentation-j7WmD`).
- Commit messages are short and imperative, describing what changed (e.g., `"Refactored Home Bloc, Added test on Most Games Won Function"`).

---

## Platform Notes

- **Android**: Configured in `android/` with Kotlin 1.6.10 and Gradle. Application ID: `dev.tommorley.footballapp.football_app`.
- **iOS**: Standard Flutter Xcode project in `ios/`. No custom native code beyond Flutter boilerplate.
- **No local database**: The app is stateless between sessions; all data is fetched fresh from the API.
- **No assets**: No bundled images or fonts; competition emblems are loaded from remote URLs via network image widgets.
