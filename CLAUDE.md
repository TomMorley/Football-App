# CLAUDE.md — Football App

This file documents the codebase structure, conventions, and development workflows for AI assistants working on this project.

---

## Project Overview

**Football App** is a cross-platform mobile application built with Flutter (Dart) that displays football competition data — specifically which team won the most matches in the last 30 days across selected leagues.

- **Framework:** Flutter (Dart)
- **Min Dart SDK:** 2.16.1 (< 3.0.0)
- **Architecture:** BLoC (Business Logic Component) + Repository pattern
- **External Data Source:** [football-data.org](https://www.football-data.org/) REST API v2
- **Platforms:** Android, iOS

---

## Directory Structure

```
Football-App/
├── android/                        # Android platform-specific code
│   └── app/build.gradle            # App ID, signing, SDK versions
├── ios/                            # iOS platform-specific code
│   ├── Runner/
│   └── Runner.xcodeproj/
├── lib/                            # All Dart/Flutter source code
│   ├── main.dart                   # App entry point; sets up theme & BLoC provider
│   ├── api/
│   │   └── football_data_api_provider.dart  # Singleton HTTP client (Dio)
│   ├── blocs/
│   │   └── home_page/
│   │       ├── home_page_bloc.dart          # BLoC: fetches and processes data
│   │       ├── home_page_event.dart         # Events: FetchHomePageData
│   │       └── home_page_state.dart         # States: Loading, Data, Error, Blank
│   ├── data/
│   │   └── data_manager.dart               # Repository layer abstracting the API
│   ├── models/
│   │   ├── data_response.dart              # Generic DataResponse<T> wrapper
│   │   ├── football_match.dart             # Match with score/winner info
│   │   ├── football_team.dart              # Team (id, name) — extends Equatable
│   │   ├── competition.dart                # Competition with current season
│   │   ├── season.dart                     # Season with start/end dates
│   │   └── competition_most_wins.dart      # Composite: competition + winning team
│   ├── ui/
│   │   ├── pages/home/
│   │   │   ├── home_page.dart              # Main stateful page widget
│   │   │   └── widgets/
│   │   │       └── competition_wins_list_item.dart  # Card list item widget
│   │   └── common/
│   │       └── loading_indicator.dart      # Circular progress indicator widget
│   └── utils/
│       ├── constants.dart                  # API token, competition IDs, MatchStatus enum
│       └── utils.dart                      # matchStatusFromString() helper
├── test/
│   └── home_page_bloc_tests.dart           # Unit + BLoC tests (bloc_test)
├── pubspec.yaml                            # Dependencies
├── pubspec.lock                            # Locked dependency versions
├── analysis_options.yaml                   # Dart analyzer / lint config
└── README.md
```

---

## Architecture & Patterns

### BLoC (Business Logic Component)

All state management is via the `flutter_bloc` package. The pattern:

```
Event → Bloc → State → UI
```

- **Events** (`home_page_event.dart`): Trigger Bloc actions (e.g., `FetchHomePageData`)
- **States** (`home_page_state.dart`): Represent UI state — `HomePageLoading`, `HomePageData`, `HomePageError`, `HomePageBlankState`
- **Bloc** (`home_page_bloc.dart`): Handles events, calls repository, emits states
- **UI** (`home_page.dart`): Uses `BlocBuilder` for state-driven rendering and `BlocListener` for side effects (snackbars)

Blocs are organized as part-files:
```dart
part 'home_page_event.dart';
part 'home_page_state.dart';
```

### Repository Pattern

`DataManager` (`lib/data/data_manager.dart`) acts as the repository layer, abstracting the API provider from the BLoC. Blocs depend on `DataManager`, not on `FootballDataApiProvider` directly. This enables mock injection for tests.

### Singleton API Provider

`FootballDataApiProvider` uses a singleton pattern:
```dart
static final FootballDataApiProvider _instance = FootballDataApiProvider._internal();
factory FootballDataApiProvider() => _instance;
```

### Generic Response Wrapper

All API responses are wrapped in `DataResponse<T>`:
```dart
DataResponse.fromData(T data)   // success
DataResponse.withError(String error, int errorCode)  // failure
```

---

## Key Files & Their Responsibilities

| File | Responsibility |
|------|---------------|
| `lib/main.dart` | App entry point; registers `HomePageBloc` with `BlocProvider` |
| `lib/utils/constants.dart` | API token, competition IDs, `MatchStatus` enum |
| `lib/api/football_data_api_provider.dart` | All HTTP calls to football-data.org v2 |
| `lib/data/data_manager.dart` | Repository: delegates to API provider |
| `lib/blocs/home_page/home_page_bloc.dart` | Core business logic: fetches data, computes most wins |
| `lib/ui/pages/home/home_page.dart` | Main screen: pull-to-refresh, BLoC state rendering |

---

## API Details

**Base URL:** `https://api.football-data.org/v2`

**Authentication:** Header `X-Auth-Token: <token>` (token stored in `lib/utils/constants.dart`)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/teams/{teamId}` | Fetch team name |
| GET | `/competitions/{competitionId}` | Fetch competition + current season |
| GET | `/competitions/{competitionId}/matches` | Fetch matches (with optional `dateFrom`/`dateTo`) |

**Business Logic in `HomePageBloc`:**
1. For each tracked competition, fetch the current season's end date
2. Compute the 30-day window (ending at `min(today, seasonEndDate)`)
3. Fetch all matches in that window
4. Aggregate wins per team; identify the top team
5. Fetch the winning team's name
6. Emit `HomePageData` with a list of `CompetitionMostWins`

---

## Code Conventions

### Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Classes | PascalCase | `HomePageBloc`, `FootballTeam` |
| Files | snake_case | `home_page_bloc.dart`, `football_match.dart` |
| Constants | UPPER_SNAKE_CASE | `API_TOKEN`, `ENGLAND_TIER_1_ID` |
| Methods/variables | camelCase | `getTeamWithMostWins()`, `competitionId` |

### Model Design

- Models use factory constructors for JSON deserialization: `factory FootballTeam.fromJson(Map<String, dynamic> json)`
- Value-equality models extend `Equatable` and override `props`
- API responses always go through `DataResponse<T>` — never throw raw exceptions to the BLoC

### Error Handling

- `FootballDataApiProvider` catches `DioError` and returns `DataResponse.withError()`
- `HomePageBloc` checks `response.error` before accessing `response.data`
- UI uses `BlocListener` to show `SnackBar` on `HomePageError` state

### Widget Conventions

- Prefer `StatelessWidget` for presentational/leaf widgets
- `StatefulWidget` only when local state is needed (e.g., `_HomePageState` manages `_refreshKey`)
- Use `BlocBuilder` for state-driven rebuilds; `BlocListener` for one-time side effects
- Material Design components; Indigo primary theme

---

## Development Workflow

### Running the App

```bash
flutter pub get          # Install dependencies
flutter run              # Run on connected device/emulator
flutter run -d android   # Target Android specifically
flutter run -d ios       # Target iOS specifically
```

### Running Tests

```bash
flutter test             # Run all tests
flutter test test/home_page_bloc_tests.dart   # Run specific file
```

### Analyzing Code

```bash
flutter analyze          # Run Dart analyzer (uses analysis_options.yaml)
```

### Adding Dependencies

Add to `pubspec.yaml` under `dependencies` or `dev_dependencies`, then:
```bash
flutter pub get
```

---

## Testing

Tests live in `test/` and use `flutter_test` + `bloc_test`.

**Current test file:** `test/home_page_bloc_tests.dart`

### Patterns Used

- **Unit tests:** Test pure functions (e.g., `getTeamWithMostWins()` logic)
- **BLoC tests:** Use `blocTest<Bloc, State>(...)` from `bloc_test` package
  - `build:` — construct the bloc with mock repository
  - `act:` — add an event
  - `expect:` — list of expected state emissions in order
- **Mocking:** `MockFootballDataRepository extends Mock implements DataManager` (via `mockito`)

### Writing New Tests

Follow the existing pattern:
```dart
blocTest<HomePageBloc, HomePageState>(
  'Description of expected behavior',
  build: () => HomePageBloc(repository: mockRepository),
  act: (bloc) => bloc.add(FetchHomePageData()),
  expect: () => [HomePageLoading(), isA<HomePageData>()],
);
```

---

## Tracked Competitions

Configured in `lib/utils/constants.dart`:

| Constant | ID | League |
|----------|-----|--------|
| `ENGLAND_TIER_1_ID` | 2021 | English Premier League |
| `FRANCE_TIER_1_ID` | 2015 | French Ligue 1 |

Commented-out constants exist for Germany (2002), Italy (2019), and Spain (2014) — enable by adding them to the `competitionIds` list in `HomePageBloc`.

---

## Known Limitations & Notes

- **API token is hardcoded** in `lib/utils/constants.dart`. In production, this should be moved to a secure environment/secret store.
- **No local persistence** — all data is fetched fresh on each app launch or pull-to-refresh.
- **No CI/CD pipeline** currently configured.
- The app targets Dart SDK `>=2.16.1 <3.0.0`; migration to Dart 3 null-safety syntax may be needed for future Flutter upgrades.
- Release builds currently use debug signing keys (`storeFile=../../android/app/debug.keystore`) — production builds require proper release signing.

---

## Android Configuration

- **Application ID:** `dev.tommorley.footballapp.football_app`
- **Min/Target/Compile SDK:** Configured via `local.properties` (not committed)
- **Gradle:** Uses Flutter's Gradle plugin

---

## Git History Summary

| Commit | Description |
|--------|-------------|
| `0b5a3af` | Removed debug banner, changed theme colour |
| `d7efd26` | Refactored HomeBloc, added test on most games won |
| `c999732` | Added HomeBloc test |
| `9d3701a` | Fetching team data, error handling as toast |
| `3a60558` | Added list item UI with image loading |
| `64f4dca` | Added getCompetition endpoint and basic home data BLoC |
| `43bc24f` | Added API call for competition matches, home data BLoC |
| `ce13f93` | Initial commit |
